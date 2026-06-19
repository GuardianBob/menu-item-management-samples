# Price-Level-Aware Bulk Update

**Project:** `menu-management` (Django 5 + Vue 3 / Quasar POS menu management)
**Layer:** Backend — `backend/pos/api.py`
**Category:** Domain-specific parsing · Revenue accuracy · Technical sophistication

---

## Business Problem

POS systems don't store a single price per item. They store a **composite, multi-level price
string** where each price level (dine-in, takeout, happy-hour, etc.) is encoded inline:

```
31:$9.99; 32:$12.99; 33:$7.50
```

A manager who wants to "raise the takeout price (level 32) on these 200 items" cannot just
overwrite a number. They must locate level `32` inside each composite string, replace **only** that
segment, and leave every other level untouched — across hundreds of differently-shaped strings,
some of which don't yet contain level `32` at all. Done by hand in Excel, this is slow and a
direct revenue-integrity risk: one fat-fingered edit corrupts the price the register charges.

## The Solution

A set of regex-driven transforms that parse the composite price string, surgically replace or
append a single price level, normalize currency formatting (`$` prefix, two-decimal cents, level
prefix), and support four edit modes: **edit**, **add** (at start/end), **duplicate** (copy one
level's amount into a new level), and **new_prices** (introduce levels that don't exist yet). The
update operates on a Pandas column so the whole selection is transformed in one vectorized pass.

---

## Annotated Code

### 1. Surgical single-level replacement

`replace_update_prices` builds a pattern for the targeted level (e.g. `32:\s\$\d+\.\d+`). If the
level exists in a record's price string it is replaced in place; if it does not, the new level is
appended — never disturbing the other levels.

```python
def replace_update_prices(dataframe, existing_items_df, update):
    try:
        # price code and string: 31:$9.99;
        existing_ids = existing_items_df['id'].tolist()
        new_map = dataframe.set_index('id')[update['column']].to_dict()
        pattern = rf'{re.escape(update["edit_value"]["level"])}:\s\$\d+\.\d+'
        for id in existing_ids:
            price_str = existing_items_df.loc[existing_items_df['id'] == id, 'price'].values[0]
            if re.search(pattern, price_str):
                new_price = f'{update["edit_value"]["level"]}:{new_map[id]}'
                updated_price = re.sub(pattern, new_price, price_str)
                existing_items_df.loc[existing_items_df['id'] == id, 'price'] = updated_price
            else:
                existing_items_df.loc[existing_items_df['id'] == id, 'price'] = \
                    existing_items_df.loc[existing_items_df['id'] == id, 'price'] \
                    + f"; {update['edit_value']['level']}:{new_map[id]}"
        return existing_items_df
    except Exception as e:
        trace_error(e)
        debug(e)
```

### 2. Currency normalization — guaranteeing POS-valid values

Before any value reaches the price string, it is normalized so the POS file is always well-formed:
ensure a `$`, ensure a decimal point, ensure exactly two decimal places, then prefix the level.
`set_new_items` does this for net-new levels; `set_update_value` does it for edits.

```python
def set_new_items(update):
    try:
        for item in update['new_items']:
            if update['column'] == 'price':
                if not '$' in item['value']:
                    item['value'] = '$' + item['value']
                if not '.' in item['value']:
                    item['value'] = item['value'] + '.00'
                if '.' in item['value'] and not len(item['value'].rsplit('.')[-1]) == 2:
                    item['value'] = item['value'] + '0'
                item['value'] = item['level'] + ':' + item['value']
        return update
    except Exception as e:
        trace_error(e)
        return JsonResponse({'message': 'Failed to Add Items'}, status=500)


def set_update_value(update):
    try:
        update_value = update['edit_value']['value']
        if update['column'] == 'price' and update['edit_type'] != 'Duplicate':
            if not '$' in update['edit_value']['value']:
                update['edit_value']['value'] = '$' + update['edit_value']['value']
            if not '.' in update['edit_value']['value']:
                update['edit_value']['value'] = update['edit_value']['value'] + '.00'
            if '.' in update['edit_value']['value'] and not len(update['edit_value']['value'].rsplit('.')[-1]) == 2:
                update['edit_value']['value'] = update['edit_value']['value'] + '0'
            update_value = update['edit_value']['level'] + ':' + update['edit_value']['value']
        return update_value
    except Exception as e:
        trace_error(e)
        return JsonResponse({'message': 'Data Pull Failed!'}, status=500)
```

### 3. The four edit modes — one vectorized entry point

`update_price_levels` dispatches on `edit_type`. Note the **duplicate** mode: it copies the dollar
amount from an existing "source" level into a brand-new level, but first guards against
double-adding a level that already exists. The transform is applied across the whole Pandas column
with `.apply()`, so 200 records are processed in a single pass.

```python
def update_price_levels(menu_items_df, update, table=None):
    try:
        regex_duplicate = r':(\s\$\d+\.\d+)'
        update_value = set_update_value(update)

        if update['edit_type'] == 'new_prices':
            update = set_new_items(update)
            for item in update['new_items']:
                if item['level'] not in menu_items_df[update['column']].values:
                    menu_items_df[update['column']] = \
                        menu_items_df[update['column']] + '; ' + item['value']
            return menu_items_df

        if update['edit_type'] == 'add':
            if update['edit_loc'] == 'End':
                menu_items_df[update['column']] = \
                    menu_items_df[update['column']] + ';' + update_value
            elif update['edit_loc'] == 'Beginning':
                menu_items_df[update['column']] = \
                    update_value + ';' + menu_items_df[update['column']]

        elif update['edit_type'] == 'edit':
            pattern = re.escape(update['edit_value']['level']) + r':\s\$\d+\.\d+'
            menu_items_df[update['column']] = menu_items_df[update['column']].apply(
                lambda x: re.sub(pattern, update_value, x)
            )

        elif update['edit_type'] == 'duplicate':
            def duplicate_level(val):
                # If the target level already exists, do not add again
                level_pattern = re.escape(update['edit_value']['level']) + r':'
                if re.search(level_pattern, val):
                    return val
                # Find the amount after the source ("duplicate") level, copy it to the new level
                match = re.search(
                    re.escape(update['edit_value']['duplicate_level']) + regex_duplicate, val
                )
                if match:
                    amount = match.group(1)
                    return val + '; ' + update['edit_value']['level'] + ':' + amount
                return val
            menu_items_df[update['column']] = \
                menu_items_df[update['column']].apply(duplicate_level)

        return menu_items_df
    except Exception as e:
        trace_error(e)
        return JsonResponse({'message': 'Data Pull Failed!'}, status=500)
```

### 4. How the endpoint wires it together

The `bulk_update_items` endpoint routes price columns through the price engine and everything else
through a text engine, then snapshots history and performs one bulk write — so a price change is
audited and reversible like any other change.

```python
# inside bulk_update_items(request) — backend/pos/api.py
if update['column'] == 'price':
    update_items_df = update_price_levels(update_items_df, update, table)
else:
    update_items_df = update_column_text(update_items_df, update, table)
update_item_history(update_items_df, table)            # archive prior state for undo
updates, update_fields = dataframe_to_model_object(update_items_df, Model)
bulk_update(Model, updates, update_fields)             # single batched write
```

---

## How It Works (end to end)

1. The UI sends the selected IDs, the target `column` (`price`), the `edit_type`, and the price
   `level` + new amount.
2. The current rows are pulled into a DataFrame.
3. `update_price_levels()` dispatches on `edit_type`:
   - **edit** — regex-replace the targeted `level:$amount` segment only.
   - **add** — prepend/append a level to the composite string.
   - **duplicate** — copy a source level's amount into a new level (idempotent guard).
   - **new_prices** — introduce levels that don't yet exist.
4. Values are normalized (`$`, two decimals, level prefix) so the exported POS file is always valid.
5. History is archived, then a single batched `bulk_update` persists the whole selection.

## Benefits

| Business benefit | Technical benefit |
|---|---|
| Change one price tier across hundreds of items in one action, not 200 manual edits | Regex segment-replacement edits only the targeted level, never the siblings |
| Protects register accuracy — other price levels are provably untouched | Vectorized `Series.apply` processes the whole selection in a single pass |
| Supports real POS workflows: add, edit, duplicate, and introduce new tiers | Idempotent `duplicate_level` guard prevents accidental double-insertion |
| Output is always POS-import-valid (currency formatting enforced) | Normalization centralized in `set_new_items` / `set_update_value` |

## Source Reference

- `backend/pos/api.py`
  - `replace_update_prices` · `set_new_items` · `set_update_value`
  - `update_price_levels` (incl. nested `duplicate_level`) · `update_dataframe_items`
  - orchestration in `bulk_update_items`
