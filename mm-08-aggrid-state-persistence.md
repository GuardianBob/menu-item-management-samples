# AG Grid State Persistence (Columns, Order & Filters)

**Project:** `menu-management` (Django 5 + Vue 3 / Quasar POS menu management)
**Layer:** Frontend — `frontend/src/components/POSMenuItems.vue` + `frontend/src/stores/gridStore.js`
**Category:** UX continuity · State management · Full-stack range

---

## Business Problem

Power users spend real effort tailoring the grid to their task: hiding the 30 columns they don't
care about, reordering and resizing the rest, and setting up filters. If that arrangement evaporates
on every page reload or navigation, the tool feels hostile — users re-do the same setup dozens of
times a day. The grid's **column visibility, order, width, sort, and active filters** needed to
persist across sessions, per table (Menu Items vs. Modifiers keep independent layouts), and restore
automatically once data is ready — without saving so aggressively that it thrashes.

## The Solution

A capture/restore cycle that serializes AG Grid's column state and filter model into a Pinia store
backed by `localStorage`, keyed per table. State is restored exactly once after the grid signals
data is loaded, and re-saved on subsequent state-change events — with a comparison helper to detect
meaningful differences and the toggle-column UI kept in sync with the restored visibility.

---

## Annotated Code

### 1. Capturing state — column layout + filters together

`saveState` pulls AG Grid's full column state and filter model and hands them to the store under the
current table key, while also caching them locally for comparison.

```javascript
const saveState = () => {
  const colState = gridApi.value.getColumnState();
  const filterState = gridApi.value.getFilterModel();
  gridStore.setGridState({
    table: grid_table.value,
    data: {
      columnState: colState,
      filterState: filterState,
    }
  });
  savedState.columnState = colState;
  savedState.filterState = filterState;
};
```

### 2. Restoring state — and re-syncing the toggle UI

`restoreState` re-applies column state with `applyOrder: true` (so order *and* width *and*
visibility return), re-applies the saved filter model, and — critically — walks the restored columns
to update the `toggle_columns` / `available_columns` checkboxes so the show/hide UI reflects reality.

```javascript
const restoreState = () => {
  const gridSavedState = gridStore.getGridTableData(grid_table.value);
  if (!gridSavedState) {
    console.log("no columns state to restore by, you must save state first");
    return;
  }
  if (gridSavedState.columnState?.length > 0) {
    gridApi.value.applyColumnState({
      state: gridSavedState.columnState,
      applyOrder: true,
    });
    savedState.columnState = gridSavedState.columnState;

    for (const col of gridSavedState.columnState) {
      const t_column = toggle_columns.value.find(c => c.field === col.colId);
      if (t_column) {
        t_column.show = !col.hide;
      }
      const a_column = available_columns.value.find(c => c.field === col.colId);
      if (a_column) {
        a_column.show = !col.hide;
      }
    }
    if (gridSavedState.filterState) {
      gridApi.value.setFilterModel(gridSavedState.filterState);
      savedState.filterState = gridSavedState.filterState;
    }
  }
};
```

### 3. Restore-once, then auto-save — the lifecycle guard

`onStateUpdated` fires on every AG Grid state change. The guards make it restore **exactly once**
(when `data_loaded` is true but `state_loaded` is still false) and only auto-save thereafter — and
if the grid reports an empty column state, it triggers a data reload instead of persisting garbage.

```javascript
const onStateUpdated = (params) => {
  if (!savedState) {
    saveState();
  } else {
    const columnState = params.api.getColumnState();
    if (columnState && columnState.length === 0) {
      reload_data();
    }
    if (data_loaded.value === true && state_loaded.value === false) {
      restoreState();
      state_loaded.value = true;
    }
    if (state_loaded.value === true) {
      saveState();
    }
  }
};

const onGridReady = (params) => {
  gridApi.value = params.api;
  data_loaded.value = true;
};
```

### 4. Detecting meaningful change

`compare_state` returns `true` when column identity, count, or visibility actually differs —
avoiding redundant work when nothing material changed.

```javascript
const compare_state = (state1, state2) => {
  if (state1.length !== state2.length) {
    return true;
  }
  for (let i = 0; i < state1.length; i++) {
    if (state1[i].colId !== state2[i].colId || state1[i].hide !== state2[i].hide) {
      return true;
    }
  }
  return false;
};
```

### 5. The persistence backend — Pinia + localStorage, keyed per table

The Pinia store keeps a per-table map in `localStorage` via VueUse's `useLocalStorage`, with
`persist: true`. Menu Items and Modifiers therefore retain independent layouts that survive reloads.

```javascript
// frontend/src/stores/gridStore.js
import { defineStore } from 'pinia';
import { useLocalStorage } from "@vueuse/core";

export const useGridStore = defineStore('gridStore', {
  state: () => {
    let gridData = useLocalStorage('gridData', {});
    if (!gridData.value) {
      gridData.value = {};
    }
    return { gridData };
  },
  getters: {
    getGridState: (state) => state.gridData,
  },
  actions: {
    setGridState(data) {
      const table = data.table;
      if (!this.gridData[table]) {
        this.gridData[table] = {};
      }
      this.gridData[table] = data.data;   // store this table's layout independently
    },
    getGridTableData(table) {
      if (!this.gridData[table]) {
        this.gridData[table] = {};
      }
      return this.gridData[table];
    },
  },
  persist: true,
});
```

---

## How It Works (end to end)

1. `onGridReady` marks `data_loaded`. AG Grid then emits state-updated events into `onStateUpdated`.
2. The first time data is loaded but state hasn't been restored, `restoreState()` runs once: it
   re-applies column order/width/visibility and the saved filter model, and syncs the show/hide UI.
3. After that one-time restore, every subsequent state change calls `saveState()`, which serializes
   column + filter state into the Pinia store.
4. The store (`useGridStore`) persists a **per-table** map to `localStorage`, so Menu Items and
   Modifiers keep separate layouts that survive reloads and re-navigation.
5. `compare_state` provides cheap change detection; an empty column-state reading triggers a data
   reload rather than persisting an invalid layout.

## Benefits

| Business benefit | Technical benefit |
|---|---|
| Users' column/filter setup survives reloads and navigation — no re-doing it | Restore-once / save-after guard prevents flicker and save thrashing |
| Menu Items and Modifiers remember independent, task-specific layouts | Per-table keying in a `localStorage`-backed Pinia store (`persist: true`) |
| Hidden/reordered columns and active filters all come back together | `applyColumnState({ applyOrder: true })` restores order, width, and visibility |
| The show/hide UI never drifts out of sync with the actual grid | Restore loop re-syncs `toggle_columns` / `available_columns` to column state |

## Source Reference

- `frontend/src/components/POSMenuItems.vue`
  - `onGridReady` · `saveState` · `restoreState` · `onStateUpdated` · `compare_state`
- `frontend/src/stores/gridStore.js`
  - `useGridStore` (`setGridState` / `getGridTableData`, `persist: true`, `useLocalStorage`)
