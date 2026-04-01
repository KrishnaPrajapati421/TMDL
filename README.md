# TMDL Measure Generator — DAX Functions

A pair of DAX calculation group functions that **auto-generate TMDL (Tabular Model Definition Language) scripts** for creating aggregation measures in bulk. Instead of hand-writing repetitive `SUM`, `AVERAGE`, `COUNT`, etc. measures one by one, these functions produce ready-to-paste TMDL output in seconds.

---

## Functions Overview

| Function | File | Purpose |
|---|---|---|
| `XU.TMDL.Aggregation.MeasureCreate` | `SingleAggregation.pq` | One aggregation function × many columns |
| `XU.TMDL.Agg.MeasureCreate` | `MultiAggfunctMeasureCreate.pq` | Many aggregation functions × many columns (cross join) |

---

## `XU.TMDL.Aggregation.MeasureCreate` — Single Aggregation

### Description

Takes a list of columns and **one** aggregation function, then generates a TMDL script that creates one measure per column.

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `ColumnNames` | `STRING` | Comma-separated list of fully qualified column references, e.g. `Sales[Amount], Sales[Quantity]` |
| `AggFunction` | `STRING` | A single DAX aggregation function name, e.g. `SUM`, `AVERAGE`, `COUNT` |
| `MeasureTableName` | `STRING` | The name of the table where the measures will be created |

### Output

A TMDL script string ready to paste into a `.tmdl` file or the TMDL editor in Power BI / Analysis Services.

### Example

**Input:**
```dax
XU.TMDL.Aggregation.MeasureCreate(
    "Sales[Amount], Sales[Quantity], Sales[Discount]",
    "SUM",
    "Measures"
)
```

**Output:**
```tmdl
createOrReplace

    ref table Measures

       measure 'Sales[Amount]' = SUM(Sales[Amount])

       measure 'Sales[Quantity]' = SUM(Sales[Quantity])

       measure 'Sales[Discount]' = SUM(Sales[Discount])
```

### Measure Naming

The measure name is derived automatically from the column reference by stripping the `[` and `]` characters. For example, `Sales[Amount]` becomes measure name `Sales Amount`.

---

## `XU.TMDL.Agg.MeasureCreate` — Multi-Aggregation (Cross Join)

### Description

Takes a list of columns and a **list of aggregation functions**, then generates a TMDL script for **every combination** (cross join) of aggregation function and column — one measure per pair.

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `ColumnNames` | `STRING` | Comma-separated list of fully qualified column references, e.g. `Sales[Amount], Sales[Quantity]` |
| `AggFunctions` | `STRING` | Comma-separated list of DAX aggregation function names, e.g. `SUM, AVERAGE, MAX` |
| `MeasureTableName` | `STRING` | The name of the table where the measures will be created |

### Output

A TMDL script string covering all `AggFunctions × Columns` combinations, sorted by aggregation function first, then column order.

### Example

**Input:**
```dax
XU.TMDL.Agg.MeasureCreate(
    "Sales[Amount], Sales[Quantity]",
    "SUM, AVERAGE",
    "Measures"
)
```

**Output:**
```tmdl
createOrReplace

    ref table Measures

       measure 'Sales_Amount_SUM' = SUM(Sales[Amount])

       measure 'Sales_Quantity_SUM' = SUM(Sales[Quantity])

       measure 'Sales_Amount_AVERAGE' = AVERAGE(Sales[Amount])

       measure 'Sales_Quantity_AVERAGE' = AVERAGE(Sales[Quantity])
```

### Measure Naming

For multi-aggregation, the measure name is constructed as:

```
TableName_ColumnName_AGGFUNC
```

Spaces in table names and column names are replaced with underscores. For example, `Order Details[Unit Price]` with `MAX` becomes `Order_Details_Unit_Price_MAX`.

---

## Choosing the Right Function

```
Only one aggregation needed?
    └─► XU.TMDL.Aggregation.MeasureCreate  (SingleAggregation.pq)

Multiple aggregation functions needed?
    └─► XU.TMDL.Agg.MeasureCreate          (MultiAggfunctMeasureCreate.pq)
```

---

## Extended Examples

### Example 1 — Build a standard finance measure table (Single)

```dax
XU.TMDL.Aggregation.MeasureCreate(
    "Financials[Revenue], Financials[Cost], Financials[Profit], Financials[Tax]",
    "SUM",
    "_Measures"
)
```

Produces 4 SUM measures targeting the `_Measures` table.

---

### Example 2 — Statistical profiling of a column set (Multi)

```dax
XU.TMDL.Agg.MeasureCreate(
    "Sales[UnitPrice], Sales[Quantity], Sales[Discount]",
    "SUM, AVERAGE, MIN, MAX",
    "Stats"
)
```

Produces **12 measures** (4 functions × 3 columns): `Sales_UnitPrice_SUM`, `Sales_UnitPrice_AVERAGE`, ... `Sales_Discount_MAX`.

---

### Example 3 — Count-based audit measures (Single)

```dax
XU.TMDL.Aggregation.MeasureCreate(
    "Orders[OrderID], Orders[CustomerID], Returns[ReturnID]",
    "COUNT",
    "Audit Measures"
)
```

Produces 3 COUNT measures, one per column.

---

## How to Use the Generated Script

1. Call the function inside a DAX query or calculation item in Power BI Desktop / Tabular Editor.
2. Copy the text output.
3. Paste it into:
   - **Tabular Editor 3** → TMDL editor
   - A `.tmdl` file in your model's source folder (for git-based deployments)
   - The **Power BI Desktop** external tools TMDL endpoint

---

## Supported Aggregation Functions

Any valid DAX aggregation that takes a single column expression works:

| Function | Description |
|---|---|
| `SUM` | Sum of all values |
| `AVERAGE` | Arithmetic mean |
| `MIN` | Minimum value |
| `MAX` | Maximum value |
| `COUNT` | Count of numeric values |
| `COUNTA` | Count of non-blank values |
| `COUNTBLANK` | Count of blank values |
| `STDEV.P` / `STDEV.S` | Standard deviation |
| `VAR.P` / `VAR.S` | Variance |

---

## Notes & Limitations

- Column references must be **fully qualified**: `TableName[ColumnName]`. Bare `[ColumnName]` references are not supported.
- The `AggFunctions` parameter in the multi-function version is **case-insensitive** — `sum`, `Sum`, and `SUM` all work.
- Both functions coerce `NULL` / blank inputs for `ColumnNames` and aggregation parameters to an empty string via `COALESCE`, so they fail gracefully without errors.
- Measure names are auto-generated and may need manual renaming if you have columns with identical names across different tables.
- The output is a **plain text string**. No measures are created until the TMDL is applied to a model.
