# POS-Format-Aware Export

**Project:** `menu-management` (Django 5 + Vue 3 / Quasar POS menu management)
**Layer:** Backend — `backend/pos/api.py`
**Category:** Output fidelity · Business workflow · Format engineering

> Ranked in a tie for the #5 slot (business-impact side of the tie). Its counterpart is
> *Dynamic ORM Filter & Exclusion Query Builder* (technical-sophistication side).

---

## Business Problem

Getting data *in* is only half the job — the system must hand the POS a file it will accept
**without modification**. The POS import format is unforgiving and full of inverse rules to the
import sanitization step: braces must be restored around price strings, the inner delimiter flips
back from `:` to `;` (and differs between Menu Items and Modifiers), text fields must be quoted,
booleans must become `0`/`1` integers, blank action flags must default to `"U"` (update), empty
sentinels must be emitted as `""`, and columns must appear in the **exact canonical order** the POS
expects. Manually verifying all of this in Excel took 15–30 minutes per export and a single wrong
quote or column shift caused the whole import to fail.

Additionally, the export must respect what the user is actually looking at: if they've hidden
columns in the grid, the download should reflect that visible-column state.

## The Solution

`prep_dataframe_export` reverses every sanitization rule, applies table-specific formatting
(Menu Items vs. Modifiers diverge), enforces canonical column order from a single source of truth,
and builds the output **row-by-row** rather than relying on a CSV writer — eliminating escaping
artifacts entirely. A companion `quote_text_columns` applies POS quoting rules only to visible text
fields.

---

## Annotated Code

### 1. The export transform — reversing import, table-aware

Each block undoes one import rule. Note the Menu Item vs. Modifiers divergence in price-delimiter
handling, the boolean→int coercion, and the brace/quote sentinel juggling for the POS's `null_*`
columns.

```python
def prep_dataframe_export(dataframe, table, visible_columns=None):
    try:
        # Fix 1: blank add_update_delete → "U"
        if 'add_update_delete' in dataframe.columns:
            dataframe['add_update_delete'] = dataframe['add_update_delete'].fillna('')
            mask = dataframe['add_update_delete'].astype(str).str.strip().isin(
                ['', 'nan', 'None', 'null'])
            dataframe.loc[mask, 'add_update_delete'] = '"U"'

        if 'price' in dataframe.columns:
            # Only apply price transforms if price column is visible
            if visible_columns is None or 'price' in visible_columns:
                dataframe['price'] = '{' + dataframe['price'].astype(str) + '}'
                if table == 'MenuItem':
                    dataframe['price'] = dataframe['price'].str.replace(':', ';')
                if table == 'Modifiers':
                    dataframe['price'] = dataframe['price'].str.replace(': $', '|')
                    dataframe['price'] = dataframe['price'].str.replace(':$', '|')
                dataframe['price'] = dataframe['price'].str.replace('; ', ',').str.replace(';', ',')

        if table == 'MenuItem':
            dataframe = quote_text_columns(dataframe, visible_columns)

        dataframe = dataframe.replace(['"nan"', '"None"', 'nan', 'None', 'None'], '')
        bool_cols = dataframe.select_dtypes(include='bool').columns.tolist()
        if bool_cols:
            dataframe[bool_cols] = dataframe[bool_cols].astype(int).astype(str)

        if table == 'Modifiers':
            dataframe = dataframe.replace(r'"', '', regex=True)
            dataframe = dataframe.replace(r'{', '"{', regex=True)
            dataframe = dataframe.replace(r'}', '}"', regex=True)

        if table == 'MenuItem':
            if 'null_2' in dataframe.columns:
                if visible_columns is None or 'null_2' in visible_columns:
                    dataframe['null_2'] = dataframe['null_2'].replace('', '""')
            if 'null_4' in dataframe.columns:
                if visible_columns is None or 'null_4' in visible_columns:
                    dataframe['null_4'] = dataframe['null_4'].replace('', '""')
            dataframe = dataframe.replace(r'"{', '{', regex=True)
            dataframe = dataframe.replace(r'}"', '}', regex=True)

        # Reorder columns to canonical UD import order; columns not present are skipped
        column_order = UD_MOD_COL_ORDER if table == 'Modifiers' else UD_COLUMN_ORDER
        ordered_cols = [c for c in column_order if c in dataframe.columns]
        dataframe = dataframe[ordered_cols]

        # Fix 2: build output row-by-row — no escaping artifacts
        lines = []
        for _, row in dataframe.iterrows():
            fields = []
            for val in row:
                s = '' if (val is None or (isinstance(val, float) and pd.isna(val))) else str(val)
                fields.append(s)
            lines.append(','.join(fields))
        csv_data = '\r\n'.join(lines) + '\r\n'
        return csv_data
    except Exception as e:
        trace_error(e)
        return JsonResponse({'message': 'Data Preparation Failed!'}, status=500)
```

### 2. Visible-column-aware quoting

`quote_text_columns` wraps POS text fields in quotes — but skips fields the user has hidden, and
skips values that are *already* quoted (the `^\s*['"].*['"]\s*$` match), so re-export never
double-quotes a field.

```python
def quote_text_columns(dataframe, visible_columns=None):
    try:
        for column in TEXT_FIELDS:
            if column not in dataframe.columns:
                continue
            # Skip quoting if the column is hidden (masked to empty strings)
            if visible_columns is not None and column not in visible_columns:
                continue
            mask = ~dataframe[column].astype(str).str.match(r'^\s*[\'"].*[\'"]\s*$', na=False)
            dataframe.loc[mask, column] = '"' + dataframe.loc[mask, column].astype(str) + '"'
        return dataframe
    except Exception as e:
        trace_error(e)
        return dataframe
```

---

## How It Works (end to end)

1. The grid sends the records to export plus the current `visible_columns` set.
2. `prep_dataframe_export()` reverses each import rule in order: restore braces around prices, flip
   the delimiter back (table-specific), quote text fields, coerce booleans to `0/1`, and emit the
   POS's empty-string sentinels.
3. Columns are reordered to the canonical `UD_COLUMN_ORDER` / `UD_MOD_COL_ORDER`, so the POS sees
   fields in exactly the position it expects.
4. The file is assembled **row-by-row** with explicit `\r\n` line endings — bypassing a CSV writer
   so no library-injected escaping can break the POS parser.
5. The result is a byte-for-byte POS-import-ready `.txt`.

## Benefits

| Business benefit | Technical benefit |
|---|---|
| One-click POS-ready file (< 10s) vs. 15–30 min of manual format verification | Single source of truth for column order guarantees positional correctness |
| Imports succeed first time — no rejected-file round trips | Manual row-by-row assembly eliminates CSV-writer escaping artifacts |
| Download reflects exactly the columns the user can see | Visible-column awareness threads through price, quoting, and sentinel logic |
| Correctly serves two divergent POS formats (Items vs. Modifiers) | Table-specific branches keep both formats in one maintainable function |

## Source Reference

- `backend/pos/api.py`
  - `prep_dataframe_export` · `quote_text_columns`
  - canonical orders: `UD_COLUMN_ORDER` / `UD_MOD_COL_ORDER`; quoting set: `TEXT_FIELDS`
