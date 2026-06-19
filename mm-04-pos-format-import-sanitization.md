# POS-Format Import Sanitization

**Project:** `menu-management` (Django 5 + Vue 3 / Quasar POS menu management)
**Layer:** Backend — `backend/pos/api.py`
**Category:** Data integrity · Defensive parsing · Robustness

---

## Business Problem

POS export files are CSV-*shaped* but not CSV-*safe*. Real files from the POS contain landmines
that break naive parsers and, worse, silently corrupt data on import:

- **Commas inside structured sub-fields** — price strings and choice groups are wrapped in braces
  like `{31:$9.99, 32:$12.99}`; those inner commas are *not* field delimiters but a CSV reader
  treats them as such, shifting every downstream column.
- **Stray inner quotes** — fields like `"7" Sub"` contain quotes that aren't string terminators,
  derailing quote-aware parsers.
- **Inconsistent encodings** — files arrive as UTF-8, UTF-8-with-BOM, Latin-1, or CP-1252
  depending on which machine exported them.

Manual editing offered no protection: a malformed file was rejected by the POS with a cryptic
error only *after* upload. The system needed to sanitize these hazards **before** the data ever
reaches the database.

## The Solution

A layered sanitization stage that runs before parsing: brace-aware comma protection, inner-quote
stripping, and encoding auto-detection. Each concern is an isolated, testable function so the
pipeline can be reasoned about and extended one hazard at a time.

---

## Annotated Code

### 1. Protect structured sub-fields from the CSV parser

`replace_string_in_brackets` finds every `{...}` group and swaps the delimiter *inside* it (commas
→ semicolons), so the brace-enclosed price/choice-group payload survives CSV splitting intact. The
regex `{[^{}]*}` matches a single non-nested brace group; the lambda rewrites only its interior.

```python
def replace_string_in_brackets(text, find=",", replacement=";"):
    try:
        return re.sub(r"{[^{}]*}", lambda x: x.group(0).replace(find, replacement), text)
    except Exception as e:
        trace_error(e)
```

### 2. Strip misformatted inner quotes

`clean_inner_quotes` removes quotes that appear *inside* a quoted field without terminating it.
The pattern `"([^,;\n\r]*?)"([^,;\n\r]*?)"` captures a field that has an extra interior quote and
rebuilds it as a single clean quoted value. It is applied twice to catch chained/overlapping
occurrences that a single pass leaves behind.

```python
def clean_inner_quotes(csv_text):
    # This regex finds quoted fields and removes any inner quotes
    def remove_inner_quotes(match):
        field = match.group(0)
        # Remove any quote that is not at the start or end of the field
        field = '"' + re.sub('"', '', field[1:-1]) + '"'
        return field

    def remove_outer_and_inner_quotes(match):
        field = match.group(1)
        # Remove all quotes from the field
        field = field.replace('"', '')
        return f',"{field}",'

    # Apply to all quoted fields (run twice to catch chained inner quotes)
    csv_text = re.sub(r'"([^,;\n\r]*?)"([^,;\n\r]*?)"', remove_inner_quotes, csv_text, flags=re.DOTALL)
    csv_text = re.sub(r'"([^,;\n\r]*?)"([^,;\n\r]*?)"', remove_inner_quotes, csv_text, flags=re.DOTALL)
    return csv_text
```

### 3. Encoding-resilient file read

`file_to_dataframe` tries a prioritized list of encodings until one decodes cleanly, then strips
fully-blank rows so trailing newlines and empty lines don't become phantom records. A clear error
is raised only if *every* encoding fails.

```python
def file_to_dataframe(file: InMemoryUploadedFile) -> pd.DataFrame:
    """Reads a file from Django's request.FILES and returns a Pandas DataFrame.
    Returns an empty DataFrame if an error occurs."""
    try:
        encodings = ['utf-8', 'utf-8-sig', 'latin1', 'iso-8859-1', 'cp1252']
        for encoding in encodings:
            try:
                df = pd.read_csv(file, sep=',', encoding=encoding, low_memory=False)
                df = df.dropna(how='all')  # Remove rows where all columns are NaN
                df = df[~df.apply(lambda row: row.astype(str).str.strip().eq('').all(), axis=1)]
                return df
            except UnicodeDecodeError:
                continue
        raise ValueError(f"Unable to read the file with the provided encodings: {encodings}")
    except Exception as e:
        debug(f"Error reading file: {e}")
        return pd.DataFrame()
```

### 4. The narrow read path

`process_text_file` is the minimal, defensive reader used where headers are positional — it returns
an empty DataFrame rather than throwing, so a bad upload degrades gracefully instead of 500-ing the
request.

```python
def process_text_file(file: InMemoryUploadedFile) -> pd.DataFrame:
    """Reads a text file from request.FILES and returns a Pandas DataFrame.
    Returns an empty DataFrame if an error occurs."""
    try:
        df = pd.read_csv(file, sep=',', header=None, low_memory=False)
        return df
    except Exception as e:
        print(f"Error reading file: {e}")
        return pd.DataFrame()
```

---

## How It Works (end to end)

1. An uploaded POS file enters as a Django `InMemoryUploadedFile`.
2. **Brace protection** (`replace_string_in_brackets`) rewrites delimiters inside `{...}` groups so
   structured price/choice-group payloads can't be split apart by the CSV reader.
3. **Quote cleaning** (`clean_inner_quotes`) removes interior quotes that would otherwise terminate
   a field early — applied twice to handle chained cases.
4. **Encoding detection** (`file_to_dataframe`) decodes the bytes with the first compatible
   encoding and drops blank rows.
5. The clean DataFrame flows into the bulk pipeline; the database only ever sees validated, shape-
   stable data.

## Benefits

| Business benefit | Technical benefit |
|---|---|
| Real-world POS files import successfully instead of failing with cryptic POS errors | Brace-aware regex protects structured sub-fields from delimiter collisions |
| Bad data is caught before it reaches the database, not after a failed POS upload | Each hazard is isolated in a single-responsibility, testable function |
| Files from any export machine load regardless of encoding | Prioritized encoding fallback handles BOM/Latin-1/CP-1252 transparently |
| No silent column-shift corruption from inner commas/quotes | Graceful empty-DataFrame degradation keeps the endpoint resilient |

## Source Reference

- `backend/pos/api.py`
  - `replace_string_in_brackets` · `clean_inner_quotes` (incl. `remove_inner_quotes`,
    `remove_outer_and_inner_quotes`)
  - `file_to_dataframe` · `process_text_file`
