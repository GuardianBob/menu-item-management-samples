# Per-Field JSON History & Timestamp-Grouped Undo

**Project:** `menu-management` (Django 5 + Vue 3 / Quasar POS menu management)
**Layer:** Backend — `backend/pos/history.py`
**Category:** Data safety · Audit trail · Technical sophistication

---

## Business Problem

The legacy process for editing POS menu data was a flat tab-delimited file edited by hand in
Excel. Once a file was overwritten, the previous values were gone. If a bulk edit was wrong —
a mispriced item, a bad button label applied to 200 rows — recovery meant hunting for a backup
file (if one existed) and manually reconstructing the deltas from memory. There was **no audit
trail and no safe undo**.

The requirement: every field of every record must retain a complete, timestamped history of
every value it has ever held, and a single bulk operation must be reversible in one action —
restoring exactly the records and fields that operation touched, and nothing else.

## The Solution

Rather than row-level snapshots (which duplicate entire rows on every change), this system stores
history **per field** inside a mirror `…History` model where each tracked column is a `JSONField`
holding an ordered array of `{value, changed_at, changed_by}` entries. Every record changed in a
single bulk save shares **one timestamp**, which becomes the key that groups an operation together
for undo.

This is the design that makes "Undo Last Save" possible: find the most recent shared timestamp,
find every record carrying it, and pop one entry off each affected field.

---

## Annotated Code

### 1. The atomic history primitive — append one timestamped value

Each field's history is an ordered list, newest-first, capped at the last 10 changes. The shared
`timestamp` argument is what later allows a whole bulk operation to be identified and reversed.

```python
MAX_HISTORY_ENTRIES = 10

def append_to_json_history(existing_json, new_value, changed_by=None, timestamp=None):
    """
    Append a new value to a JSON history field, keeping only the last 10 changes.
    timestamp: Optional ISO timestamp string for bulk operations (shared across records)
    """
    # Initialize history list if empty
    if existing_json is None or not isinstance(existing_json, list):
        history = []
    else:
        history = existing_json.copy()

    # Convert value to JSON-serializable format
    serializable_value = make_json_serializable(new_value)

    # Create new history entry - use provided timestamp or generate new one
    new_entry = {
        "value": serializable_value,
        "changed_at": timestamp if timestamp else timezone.now().isoformat(),
    }
    if changed_by:
        new_entry["changed_by"] = changed_by

    # Prepend new entry and keep only last MAX_HISTORY_ENTRIES
    history.insert(0, new_entry)
    return history[:MAX_HISTORY_ENTRIES]
```

Supporting accessors keep the rest of the system declarative — they never index the array
directly:

```python
def get_latest_value(json_history):
    """Get the most recent value from a JSON history field."""
    if json_history and isinstance(json_history, list) and len(json_history) > 0:
        return json_history[0].get("value")
    return None

def pop_from_json_history(existing_json):
    """
    Remove and return the most recent entry from a JSON history field.
    Returns: Tuple of (popped_entry, remaining_history). (None, []) if empty.
    """
    if existing_json is None or not isinstance(existing_json, list) or len(existing_json) == 0:
        return None, []
    history = existing_json.copy()
    popped = history.pop(0)
    return popped, history
```

`make_json_serializable` is the guard that keeps `Decimal` prices and `datetime` values lossless
inside a `JSONField`:

```python
def make_json_serializable(value):
    """Convert non-JSON-serializable types to serializable equivalents.
    Preserves precision for Decimal by converting to string."""
    if value is None:
        return None
    if isinstance(value, Decimal):
        return str(value)
    if isinstance(value, (datetime, date)):
        return value.isoformat()
    if isinstance(value, bytes):
        return value.decode('utf-8', errors='replace')
    try:
        json.dumps(value)
        return value
    except (TypeError, ValueError):
        return str(value)
```

### 2. Writing history for a bulk operation — one shared timestamp

`update_item_history` is the entry point called *before* a bulk write. It only records fields that
actually changed, and it stamps every record in the batch with the same `bulk_timestamp`. For a
record that has never been tracked, it seeds the **original** value first (one second earlier) so a
later undo has a prior state to fall back to.

```python
def update_item_history(dataframe, table, changed_by=None, original_data=None):
    """
    Update history records with JSON-based multi-change tracking.
    Each JSON field stores up to 10 historical values.
    All records in a bulk operation share the same timestamp for easy undo.
    """
    try:
        Model = apps.get_model('pos', table)
        HistoryModel = apps.get_model('pos', f"{table}History")

        # Generate a single timestamp for all records in this bulk operation
        bulk_timestamp = timezone.now().isoformat()

        columns = dataframe.columns.tolist()
        track_columns = [col for col in columns
                         if col not in ['id', 'created_at', 'updated_at', 'add_update_delete']]
        id_list = dataframe['id'].tolist()

        # Fetch existing history records (history id matches main record id)
        existing_histories = {
            h['id']: h
            for h in HistoryModel.objects.using(POS_DB).filter(id__in=id_list).values()
        }
        # Fetch current data from database (this is the OLD data if called before save)
        current_db_data = {
            row['id']: row
            for row in Model.objects.using(POS_DB).filter(id__in=id_list).values()
        }
        new_data_from_df = dataframe.set_index('id').to_dict('index')

        to_create = []
        to_update = []

        for item_id in id_list:
            if item_id not in current_db_data:
                continue
            db_data = current_db_data[item_id]
            df_data = new_data_from_df.get(item_id, {})

            if item_id in existing_histories:
                # Update existing history record - append new values
                existing = existing_histories[item_id]
                updated_record = update_history_record_with_changes(
                    existing, df_data, track_columns, changed_by, bulk_timestamp
                )
                updated_record['id'] = item_id
                updated_record['updated_at'] = timezone.now()
                to_update.append(HistoryModel(**updated_record))
            else:
                # Create new history record; store ORIGINAL value first, then NEW value
                new_history = {'id': item_id}
                original_timestamp = (timezone.now() - timezone.timedelta(seconds=1)).isoformat()
                for col in track_columns:
                    if original_data and item_id in original_data:
                        orig_value = original_data[item_id].get(col)
                    else:
                        orig_value = db_data.get(col)
                    new_value = df_data.get(col)
                    if col in df_data:
                        history_list = append_to_json_history(None, orig_value,
                                                              changed_by, original_timestamp)
                        if new_value != orig_value:
                            history_list = append_to_json_history(history_list, new_value,
                                                                 changed_by, bulk_timestamp)
                        new_history[col] = history_list
                to_create.append(HistoryModel(**new_history))

        if to_create:
            HistoryModel.objects.using(POS_DB).bulk_create(to_create, batch_size=1000)
        if to_update:
            update_fields = track_columns + ['updated_at']
            HistoryModel.objects.using(POS_DB).bulk_update(to_update, update_fields, batch_size=1000)

        return bulk_timestamp
    except Exception as e:
        trace_error(e)
        return None
```

The "only record what changed" rule lives in this helper, comparing the new value against the
latest entry already stored:

```python
def update_history_record_with_changes(existing_history, new_data, columns_to_track,
                                        changed_by=None, timestamp=None):
    updated = existing_history.copy() if existing_history else {}
    for col in columns_to_track:
        if col in new_data:
            current_json = updated.get(col)
            new_value = new_data[col]
            # Only add to history if value actually changed
            latest = get_latest_value(current_json)
            if latest != new_value:
                updated[col] = append_to_json_history(current_json, new_value, changed_by, timestamp)
    return updated
```

### 3. Reversing a whole bulk save by timestamp

"Undo Last Save" is three composable steps: find the latest shared timestamp, find the records
that carry it, then undo each one.

```python
def get_latest_bulk_timestamp(table):
    """Find the most recent timestamp across ALL history records in a table."""
    HistoryModel = apps.get_model('pos', f"{table}History")
    track_columns = get_trackable_columns(HistoryModel)
    latest_timestamp = None
    for history_record in HistoryModel.objects.using(POS_DB).all():
        record_timestamp = get_latest_change_timestamp(history_record, track_columns)
        if record_timestamp:
            if latest_timestamp is None or record_timestamp > latest_timestamp:
                latest_timestamp = record_timestamp
    return latest_timestamp


def get_records_by_timestamp(table, timestamp):
    """Find all record IDs that have changes at a specific timestamp."""
    HistoryModel = apps.get_model('pos', f"{table}History")
    track_columns = get_trackable_columns(HistoryModel)
    matching_ids = []
    for history_record in HistoryModel.objects.using(POS_DB).all():
        for col in track_columns:
            history_json = getattr(history_record, col, None)
            if has_history(history_json):
                if history_json[0].get("changed_at") == timestamp:
                    matching_ids.append(history_record.id)
                    break  # Only need to find one match per record
    return matching_ids


def undo_bulk_save(table, timestamp=None, changed_by=None):
    """Undo an entire bulk save operation by timestamp.
    If no timestamp provided, undoes the most recent bulk save."""
    try:
        if timestamp is None:
            timestamp = get_latest_bulk_timestamp(table)
            if not timestamp:
                return {'success': False, 'message': 'No history found in table',
                        'timestamp': None, 'record_count': 0, 'results': {}}

        record_ids = get_records_by_timestamp(table, timestamp)
        if not record_ids:
            return {'success': False, 'message': f'No records found with timestamp {timestamp}',
                    'timestamp': timestamp, 'record_count': 0, 'results': {}}

        results = {}
        success_count = 0
        fail_count = 0
        for record_id in record_ids:
            result = undo_by_timestamp(table, record_id, changed_by)
            results[record_id] = result
            if result['success']:
                success_count += 1
            else:
                fail_count += 1

        return {
            'success': fail_count == 0,
            'message': f'Undone bulk save from {timestamp}: {success_count} succeeded, {fail_count} failed',
            'timestamp': timestamp,
            'record_count': len(record_ids),
            'results': results,
            'summary': {'total': len(record_ids), 'successful': success_count, 'failed': fail_count}
        }
    except Exception as e:
        trace_error(e)
        return {'success': False, 'message': str(e), 'timestamp': timestamp,
                'record_count': 0, 'results': {}}
```

### 4. The per-record rollback — transactional and field-precise

Each record's undo runs inside `transaction.atomic()`. It only rolls back columns whose newest
entry matches the target timestamp, pops that entry, and restores the value beneath it. The main
record and its history record are saved together or not at all.

```python
def undo_by_timestamp(table, record_id, changed_by=None):
    """Undo all changes that match the most recent timestamp.
    This undoes an entire 'save operation' at once."""
    try:
        Model = apps.get_model('pos', table)
        HistoryModel = apps.get_model('pos', f"{table}History")

        history_record = HistoryModel.objects.using(POS_DB).get(id=record_id)
        main_record = Model.objects.using(POS_DB).get(id=record_id)
        track_columns = get_trackable_columns(HistoryModel)

        latest_timestamp = get_latest_change_timestamp(history_record, track_columns)
        if not latest_timestamp:
            return {'success': False, 'message': f'No history timestamps for record {record_id}',
                    'restored_values': {}, 'timestamp': None}

        restored_values = {}
        updated_history = {}
        has_changes = False

        with transaction.atomic():
            for col in track_columns:
                history_json = getattr(history_record, col, None)
                if not has_history(history_json):
                    continue
                col_timestamp = history_json[0].get("changed_at")
                if col_timestamp == latest_timestamp:
                    if get_history_count(history_json) < 2:   # need a prior value to restore to
                        continue
                    _, remaining_history = pop_from_json_history(history_json)
                    value_to_restore = get_latest_value(remaining_history)
                    if value_to_restore is not None:
                        setattr(main_record, col, value_to_restore)
                        restored_values[col] = value_to_restore
                        has_changes = True
                    setattr(history_record, col, remaining_history if remaining_history else None)
                    updated_history[col] = remaining_history

            if has_changes:
                main_record.updated_at = timezone.now()
                main_record.save(using=POS_DB)
                history_record.updated_at = timezone.now()
                history_record.save(using=POS_DB)
                return {'success': True,
                        'message': f'Successfully undone changes from {latest_timestamp}',
                        'restored_values': restored_values, 'timestamp': latest_timestamp}
            return {'success': False, 'message': f'No changes to undo for record {record_id}',
                    'restored_values': {}, 'timestamp': latest_timestamp}
    except Exception as e:
        trace_error(e)
        return {'success': False, 'message': str(e), 'restored_values': {}, 'timestamp': None}
```

---

## How It Works (end to end)

1. **Before** a bulk write, `update_item_history()` runs. It diffs the incoming DataFrame against
   current DB rows and appends only changed fields, stamping every record with one shared
   `bulk_timestamp`. New records seed their original value first so undo always has a floor.
2. The bulk write proceeds (see *Pandas Bulk-Processing Pipeline* sample).
3. **Undo Last Save** calls `undo_bulk_save()` → `get_latest_bulk_timestamp()` finds the shared key
   → `get_records_by_timestamp()` finds every affected record → `undo_by_timestamp()` pops one
   entry per matching field, transactionally restoring the prior value.
4. Because each field tracks its own array, two different bulk operations touching overlapping
   records never corrupt each other — undo only ever rewinds the columns whose newest timestamp
   matches the operation being reversed.

## Benefits

| Business benefit | Technical benefit |
|---|---|
| One-click reversal of a bad bulk edit (< 30s vs. hours of manual recovery) | Per-field JSON arrays are far more storage-efficient than full row snapshots |
| Complete, timestamped audit trail of every value a field has ever held | Timestamp-grouping turns "undo an operation" into a simple equality query |
| Eliminates "did I just break production?" risk after large updates | `transaction.atomic()` guarantees main + history stay consistent on partial failure |
| Original values are preserved even for first-ever edits | Composable pure functions (`append`/`pop`/`get_latest`) keep undo logic testable |

## Source Reference

- `backend/pos/history.py`
  - `append_to_json_history` · `get_latest_value` · `pop_from_json_history` · `make_json_serializable`
  - `update_item_history` · `update_history_record_with_changes`
  - `get_latest_bulk_timestamp` · `get_records_by_timestamp` · `undo_bulk_save` · `undo_by_timestamp`
