# AG Grid Multi-Term Quick Search & Excel ID-Paste Filter

**Project:** `menu-management` (Django 5 + Vue 3 / Quasar POS menu management)
**Layer:** Frontend — `frontend/src/components/POSMenuItems.vue`
**Category:** UX · Data-finding workflow · Full-stack range

---

## Business Problem

Finding the right records inside a 2,000+ row, 40+ column dataset was the single biggest time sink
of the old flat-file workflow — scrolling and eyeballing, or wrestling Excel filters on headerless
columns. Two distinct find-patterns had to be fast:

1. **Free-text search** across *all* columns at once (e.g. find every item whose name, button text,
   or printer text mentions "fish").
2. **Targeted ID lookup** — analysts routinely have a column of specific item IDs in a spreadsheet
   and need to see exactly those rows. Re-typing or one-by-one filtering is untenable.

## The Solution

Two complementary client-side filters layered on AG Grid: a **quick filter** that scans every
column simultaneously, and a custom **external filter** that lets a user paste a whole column of IDs
(comma / space / newline / tab delimited) straight from Excel and instantly narrows the grid to
those records. The two compose with each other and with AG Grid's per-column filters.

---

## Annotated Code

### 1. Multi-column quick search

A single bound `search_string` drives AG Grid's `quickFilterText` grid option, which matches across
every column at once. Clearing is symmetric.

```javascript
async onQuickFilterChanged() {
  console.log('search string:', this.search_string);
  this.gridApi.setGridOption("quickFilterText", this.search_string);
},

async clearSearch() {
  this.search_string = '';
  this.gridApi.setGridOption("quickFilterText", '');
},
```

### 2. The Excel ID-paste filter — parsing any delimiter

`filterByIds` accepts whatever shape the user pastes. The regex split `/[\n,\s\t]+/` handles commas,
spaces, tabs, and newlines in one pass; values are trimmed, coerced to integers, and `NaN`s dropped
— so a messy paste from a spreadsheet column becomes a clean numeric ID list. An empty box clears
the filter rather than hiding everything.

```javascript
async filterByIds() {
  if (!this.id_filter_list || this.id_filter_list.trim() === '') {
    // Clear ID filter if empty
    this.parsed_id_list = [];
    if (this.gridApi) {
      this.gridApi.onFilterChanged();
    }
    return;
  }

  // Parse IDs (handle commas, newlines, spaces, tabs)
  this.parsed_id_list = this.id_filter_list
    .split(/[\n,\s\t]+/)
    .map(id => id.trim())
    .filter(id => id !== '')
    .map(id => parseInt(id))      // Convert to numbers for comparison
    .filter(id => !isNaN(id));    // Remove any NaN values

  // Trigger the external filter
  if (this.gridApi) {
    this.gridApi.onFilterChanged();
  }
},
```

### 3. Wiring into AG Grid's external-filter contract

AG Grid calls `isExternalFilterPresent()` to learn whether a custom filter is active, then
`doesExternalFilterPass(node)` for each row. Returning `true` when the list is empty means the ID
filter is *inert* unless the user has actually pasted IDs — so it layers cleanly on top of search
and column filters instead of fighting them.

```javascript
isExternalFilterPresent() {
  return this.parsed_id_list && this.parsed_id_list.length > 0;
},

doesExternalFilterPass(node) {
  if (!this.parsed_id_list || this.parsed_id_list.length === 0) {
    return true;
  }
  return this.parsed_id_list.includes(node.data.id);
},
```

```html
<!-- template binding: the grid declares the external-filter hooks -->
<ag-grid-vue
  :isExternalFilterPresent="isExternalFilterPresent"
  :doesExternalFilterPass="doesExternalFilterPass"
  v-model:idFilterList="id_filter_list"
  @update:searchString="onQuickFilterChanged"
  @update:idFilterList="filterByIds"
/>
```

### 4. One reset for everything

`clearFilters` tears down all three filter layers at once — column filter model, quick search, and
the external ID filter — and re-triggers the grid so the view returns to its full state in a single
action.

```javascript
async clearFilters() {
  await this.gridApi.setFilterModel(null);
  this.update_filters = [{ column: '', operator: '', value: '', type: '' }];
  this.update_operators = [];
  this.search_string = '';
  this.id_filter_list = '';
  this.parsed_id_list = [];
  this.gridApi.setGridOption("quickFilterText", '');
  this.gridApi.onFilterChanged();   // Trigger external filter update
},
```

---

## How It Works (end to end)

1. **Quick search** — typing into `search_string` sets AG Grid's `quickFilterText`, which filters
   across all columns simultaneously, case-insensitively.
2. **ID paste** — pasting a spreadsheet column into `id_filter_list` runs `filterByIds`, which
   splits on any whitespace/comma delimiter, normalizes to integers, and stores `parsed_id_list`.
3. Calling `gridApi.onFilterChanged()` makes AG Grid consult the external-filter hooks;
   `doesExternalFilterPass` keeps only rows whose `id` is in the pasted list.
4. Because the external filter is **inert when empty**, all three layers (quick search, ID filter,
   per-column filters) compose — you can paste 50 IDs *and* type "fish" to intersect them.
5. `clearFilters` resets every layer in one click.

## Benefits

| Business benefit | Technical benefit |
|---|---|
| Find any item among thousands instantly — no scrolling a flat file | One bound value drives all-column search via AG Grid's `quickFilterText` |
| Paste a column of IDs from Excel and see exactly those rows | Delimiter-agnostic parse (`/[\n,\s\t]+/`) handles any spreadsheet paste shape |
| Filters compose — narrow by IDs *and* search text together | External filter is inert-when-empty, so it layers without conflicts |
| One-click reset returns to the full dataset | Clean teardown of column model + quick filter + external filter in one call |

## Source Reference

- `frontend/src/components/POSMenuItems.vue`
  - `onQuickFilterChanged` · `clearSearch`
  - `filterByIds` · `isExternalFilterPresent` · `doesExternalFilterPass`
  - `clearFilters` · template bindings (`idFilterList`, `searchString`)
