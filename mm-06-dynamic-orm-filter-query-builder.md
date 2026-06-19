# Dynamic ORM Filter & Exclusion Query Builder

**Project:** `menu-management` (Django 5 + Vue 3 / Quasar POS menu management)
**Layer:** Backend — `backend/pos/api.py`
**Category:** Generic query construction · Extensibility · Technical sophistication

> Ranked in a tie for the #5 slot (technical-sophistication side of the tie). Its counterpart is
> *POS-Format-Aware Export* (business-impact side).

---

## Business Problem

The AG Grid front end lets users build arbitrary filters: per-column operators (contains, equals,
starts-with, blank, between…), AND/OR combinations within a column, and exclusion rules. The
back end has to translate that open-ended, client-defined filter description into a safe Django ORM
query — for *any* registered model and *any* column — without hand-writing an endpoint per filter
shape and without string-concatenating SQL (which would be both brittle and injection-prone).

## The Solution

A small set of builders that translate the grid's serialized filter model into Django `Q` objects.
A flat builder handles the common case; a grouping builder composes multiple conditions per column
with the correct AND/OR semantics via `functools.reduce`; and a dedicated exclusions builder handles
negative filters. Because they emit `Q` objects against field names, they work generically across
every model the API serves.

---

## Annotated Code

### 1. Flat builder — one pass, operator-mapped `Q` objects

`build_filter_query` walks the filter list and maps each operator to the matching Django lookup
(`__gt`, `__lt`, `__isnull`, or a direct field match). `between` expands into a pair of bounds.
Every value is bound through the `Q(**{...})` kwargs mechanism — never interpolated into a string.

```python
def build_filter_query(filters, operators=None):
    try:
        queries = []
        for filter in filters:
            column = filter['column']
            join_operator = [o for o in operators if o.get('column') == column]
            if join_operator:
                debug(f"Column: {column}, Operator: {join_operator}")
            operator = filter['operator']
            value = filter['value']
            if operator == 'notnull':
                queries.append(Q(**{f"{column}__isnull": False}))
            elif operator == 'eq':
                queries.append(Q(**{f"{column}": value}))
            elif operator == 'btwn':
                queries.append(Q(**{f"{column}__gt": value['start']}))
                queries.append(Q(**{f"{column}__lt": value['end']}))
            elif operator != 'exclude' or operator != 'not_equal':
                queries.append(Q(**{f"{column}__{operator}": value}))
        return queries
    except Exception as e:
        trace_error(e)
        return None
```

### 2. Grouping builder — per-column AND/OR via `reduce`

`build_filter_query_2` is the sophisticated variant. It groups conditions by column, builds a `Q`
per condition, then folds each group together with `or_` or `and_` according to the user's chosen
join operator — finally combining all column-groups with AND. This produces correct boolean
precedence for compound filters like *"name contains 'fish' OR name contains 'chip'" AND
"price between 5 and 10"*.

```python
def build_filter_query_2(filters, operators=None):
    try:
        from functools import reduce
        from operator import or_, and_
        queries = []
        # Group filters by column
        filter_groups = {}
        for f in filters:
            filter_groups.setdefault(f['column'], []).append(f)
        # Map column to join operator
        operator_map = {o['column']: o['operator'].upper() for o in (operators or [])}
        for column, group in filter_groups.items():
            q_list = []
            for f in group:
                op = f['operator']
                val = f['value']
                if op == 'notnull':
                    q_list.append(Q(**{f"{column}__isnull": False}))
                elif op == 'eq':
                    q_list.append(Q(**{f"{column}": val}))
                elif op == 'btwn':
                    q_list.append(Q(**{f"{column}__gt": val['start']}))
                    q_list.append(Q(**{f"{column}__lt": val['end']}))
                else:
                    q_list.append(Q(**{f"{column}__{op}": val}))
            # Combine Qs in group by operator
            join_op = operator_map.get(column, 'AND')
            if join_op == 'OR':
                combined = reduce(or_, q_list)
            else:
                combined = reduce(and_, q_list)
            queries.append(combined)
        # Combine all column groups with AND
        if queries:
            final_query = reduce(and_, queries)
            return [final_query]
        return []
    except Exception as e:
        trace_error(e)
        return None
```

### 3. Exclusions builder — negative filters

Negative rules are handled separately so they can be applied via Django's `.exclude()` rather than
`.filter()`, keeping the positive/negative halves of a query cleanly composable.

```python
def build_exclusions(filters):
    try:
        exclude = []
        for filter in filters:
            column = filter['column']
            operator = filter['operator']
            value = filter['value']
            if operator == 'exclude':
                exclude.append(Q(**{f"{column}__{operator}": value}))
            elif operator == 'not_equal':
                exclude.append(Q(**{f"{column}": value}))
        return exclude
    except Exception as e:
        trace_error(e)
        return None
```

### 4. The front-end contract these builders consume

The grid serializes its filter model into the exact `{column, operator, value, type}` shape the
builders expect, mapping AG Grid operator names to ORM lookups via `operators_ref`:

```javascript
// POSMenuItems.vue — onFilterChanged maps AG Grid's model to the backend contract
const operators_ref = {
  'equals': 'eq', 'notEqual': 'ne',
  'greaterThan': 'gt', 'greaterThanOrEqual': 'gte',
  'lessThan': 'lt', 'lessThanOrEqual': 'lte',
  'contains': 'icontains', 'startsWith': 'istartswith', 'endsWith': 'iendswith',
  'blank': 'isnull', 'notBlank': 'notnull',
  'inRange': 'btwn',
};
// inRange → {start, end}; multi-condition columns push two filters + a join operator
filters.push({ column: key, operator: operators_ref[filter.type], value: filter.filter,
               type: filter.filterType });
```

These builders' output is consumed by endpoints such as `export_delete_items` as
`Model.objects.using(DATABASE).filter(*filters)` — the same builder serves any model.

---

## How It Works (end to end)

1. The grid serializes its active filters into a list of `{column, operator, value}` plus per-column
   AND/OR join operators.
2. A builder translates each entry into a Django `Q` object, mapping the operator to the matching
   ORM lookup and expanding `between` into bounded pairs.
3. `build_filter_query_2` groups by column and folds conditions with `reduce(or_/and_, …)` for
   correct boolean precedence; `build_exclusions` collects negative rules separately.
4. The endpoint applies the result generically: `Model.objects.filter(*queries).exclude(*exclude)`
   — no per-filter endpoints, no raw SQL.

## Benefits

| Business benefit | Technical benefit |
|---|---|
| Users build arbitrary filters in the grid; the back end "just works" | `Q(**{...})` kwargs binding is injection-safe by construction |
| Same export/query features apply to any model added later | Builders are model-agnostic — they emit `Q` objects against field names |
| Compound AND/OR filters return correct, expected result sets | `functools.reduce` composes per-column boolean logic with correct precedence |
| No bespoke endpoint per filter shape to build or maintain | Positive/negative split keeps `.filter()` and `.exclude()` cleanly separated |

## Source Reference

- `backend/pos/api.py`
  - `build_filter_query` · `build_filter_query_2` · `build_exclusions`
- `frontend/src/components/POSMenuItems.vue`
  - `operators_ref` map · `onFilterChanged` (the serialization contract)
