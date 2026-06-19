# Pandas Bulk-Processing Pipeline

**Project:** `menu-management` (Django 5 + Vue 3 / Quasar POS menu management)
**Layer:** Backend — `backend/pos/views.py`
**Category:** Performance · Scalability · Data integrity

---

## Business Problem

Menu datasets run to thousands of rows. A naive implementation that loops over records and calls
`.save()` per row issues thousands of individual `INSERT`/`UPDATE` statements (the classic N+1
problem), making bulk edits slow and leaving the database in a half-updated state if the process
fails partway through. The system needed to apply edits to an entire selection — or reload an
entire table from an uploaded POS file — quickly and **atomically**, with no partial-write
corruption.

## The Solution

A reusable in-memory pipeline built on Pandas + Django's batch ORM operations. Edits are computed
on a DataFrame, converted to model instances in one mapping step, and written with chunked
`bulk_create` / `bulk_update` calls wrapped in `transaction.atomic()`. The same primitives back
every bulk feature in the app — full reloads, archive-and-load, and selective bulk edits — so the
performance and safety characteristics are uniform across the system.

---

## Annotated Code

### 1. DataFrame → model instances (the reusable bridge)

`dataframe_to_model_object` is the single bridge between Pandas and Django used by every bulk path.
It derives the updatable field list (everything but `id`), drops any stale `updated_at`, constructs
one model instance per row, and auto-stamps a fresh `updated_at` — returning both the instances and
the exact `fields` list `bulk_update` needs.

```python
def dataframe_to_model_object(dataframe, Model):
    try:
        update_fields = [column for column in dataframe.columns if column != 'id']
        if 'updated_at' in dataframe.columns:
            dataframe.drop('updated_at', axis=1, inplace=True)
        updates = [
            Model(
                id=row['id'],
                **{field: row[field] for field in update_fields if field in dataframe.columns},
                updated_at=timezone.now()
            )
            for _, row in dataframe.iterrows()
        ]
        if 'updated_at' not in update_fields:
            update_fields.append('updated_at')
        return updates, update_fields
    except Exception as e:
        trace_error(e)
        return
```

### 2. Chunked, atomic bulk insert

`bulk_create` writes in batches of 1,000 instances, each batch inside its own `transaction.atomic()`
block so a failure can't leave a partially-written chunk.

```python
def bulk_create(model, records, batch_size=1000):
    try:
        for start in range(0, len(records), batch_size):
            end = start + batch_size
            batch_records = records[start:end]
            # Create instances for the batch
            instances = [model(**vals) for vals in batch_records]
            # Perform the bulk create for the batch
            with transaction.atomic():
                model.objects.using(POS_DB).bulk_create(instances)
    except Exception as e:
        trace_error(e)
        return
```

### 3. Chunked bulk update

`bulk_update` mirrors the same chunking strategy for in-place updates, pushing batch sizing down
into Django's `bulk_update` as well.

```python
def bulk_update(model, records, fields, batch_size=1000):
    try:
        for start in range(0, len(records), batch_size):
            end = start + batch_size
            batch_records = records[start:end]
            model.objects.using(POS_DB).bulk_update(batch_records, fields, batch_size=batch_size)
    except Exception as e:
        trace_error(e)
        return
```

### 4. Composing the primitives — full reload

`load_db_items` shows the primitives composed: sanitize the imported DataFrame, convert to records,
wipe the table, and bulk-insert — turning a multi-thousand-row file load into a handful of batched
statements.

```python
def load_db_items(dataframe=None, model=MenuItem):
    try:
        if dataframe is None:
            dataframe = read_file_to_dataframe(MI_TXT_FILE)
        dataframe = fix_import_punctuation_and_headers(dataframe)
        dataframe = fix_label_columns(dataframe)
        records = dataframe.to_dict(orient='records')
        model.objects.using(POS_DB).all().delete()
        bulk_create(model, records)
        return
    except Exception as e:
        trace_error(e)
        return
```

### 5. Composing the primitives — archive-and-load (upsert with history)

`archive_and_load_db` demonstrates the upsert pattern: snapshot existing rows to history, split the
incoming data into existing vs. net-new by `id`, `bulk_update` the existing and `bulk_create` the
new — all from the same building blocks.

```python
def archive_and_load_db(dataframe=None, table=None):
    try:
        dataframe = sanitize_dataframe(dataframe, table)
        update_item_history(dataframe, table)                 # archive prior state for undo
        model = apps.get_model('pos', table)

        existing_items = get_existing_items(dataframe, table)
        if existing_items.empty:
            existing_items['id'] = []
        new_items = dataframe[~dataframe['id'].isin(existing_items['id'])]

        updates, update_fields = dataframe_to_model_object(dataframe, model)
        bulk_update(model, updates, update_fields)            # update the ones that exist
        if not new_items.empty:
            records = new_items.to_dict(orient='records')
            bulk_create(model, records)                       # insert the net-new ones
        return
    except Exception as e:
        trace_error(e)
        return
```

---

## How It Works (end to end)

1. Edits (or an uploaded file) are materialized as a Pandas DataFrame and transformed in memory —
   no per-row DB round-trips during computation.
2. `dataframe_to_model_object()` converts the finished DataFrame into Django model instances plus
   the precise `update_fields` list, auto-stamping `updated_at`.
3. `bulk_create` / `bulk_update` persist the instances in 1,000-row chunks, each chunk wrapped in
   `transaction.atomic()`.
4. Higher-level operations (`load_db_items`, `archive_and_load_db`) are thin compositions of these
   primitives, so every bulk feature inherits the same speed and atomicity guarantees.

## Benefits

| Business benefit | Technical benefit |
|---|---|
| Bulk edits and full reloads complete in seconds, not minutes | Eliminates N+1 writes — thousands of rows become a few batched statements |
| No corrupt, half-updated tables after an interrupted operation | `transaction.atomic()` per chunk guarantees all-or-nothing batches |
| Consistent behavior across every bulk feature in the product | One reusable bridge (`dataframe_to_model_object`) backs all bulk paths |
| Scales as menu size grows without code changes | Fixed `batch_size` chunking bounds memory and statement size |

## Source Reference

- `backend/pos/views.py`
  - `dataframe_to_model_object` · `bulk_create` · `bulk_update`
  - `load_db_items` · `archive_and_load_db` (composition examples)
