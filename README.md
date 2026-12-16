# Enforcing Data Contracts on Databricks: A Practical Checklist

A data contract (for example, in the Open Data Contract Standard, ODCS) records what a dataset promises. It does not enforce anything. This checklist covers how to turn an approved contract into Lakeflow Spark Declarative Pipeline expectations, and how to check the promises a row-level expectation cannot see.

## 1. Before enforcement
- [ ] The contract is approved (status: active). Never drive a pipeline from a draft.
- [ ] Every quality rule has an action: warn, drop or fail.
- [ ] Rules are tagged row-level or dataset-level. Uniqueness and row counts are dataset-level.
- [ ] Discovery, contract and pipeline all point at the same fully qualified Unity Catalog table.

## 2. Map actions to expectations
| Contract action | Lakeflow decorator | Failing row |
|---|---|---|
| warn | `dp.expect_all` | Kept, violation recorded |
| drop | `dp.expect_all_or_drop` | Removed (write it to a quarantine table) |
| fail | `dp.expect_all_or_fail` | Update stops; no metrics recorded |

## 3. Handle NULLs on purpose
A SQL condition that evaluates to NULL is skipped by `WHERE NOT (...)` but may behave differently as an expectation. Wrap conditions so NULL counts as a violation:

```python
{name: f"COALESCE({expr}, FALSE)" for name, expr in rules.items()}
```

Keep the contract query and the pipeline condition in step if you add rules by hand.

## 4. Keep rejected rows
- [ ] Write dropped rows to a quarantine table with the rule name and severity.
- [ ] Keep per-rule hit counts so owners can see which rules fire most.

## 5. Check what no single row can show
Uniqueness:

```sql
SELECT COUNT(*) FROM (
  SELECT transaction_id FROM main.aml.aml_transactions
  WHERE transaction_id IS NOT NULL
  GROUP BY transaction_id HAVING COUNT(*) > 1
);   -- must be 0
```

Reconciliation:

```sql
-- input rows must equal target rows + quarantined rows
SELECT (SELECT COUNT(*) FROM raw)
     - (SELECT COUNT(*) FROM clean)
     - (SELECT COUNT(*) FROM quarantine) AS difference;   -- must be 0
```

## 6. Choose fail behaviour per environment
- [ ] Dev/demo: quarantine fail rows so one run shows every outcome.
- [ ] Production: abort where a violation must stop the load.

## Generating the rules
The rules themselves can be written by hand or discovered from the data. The DataBuck SDK (`pip install databuck-sdk`) discovers rules from a Spark table and exports them grouped into warn, drop and fail, plus dataset checks. It is a commercial product from FirstEigen.

## Further reading
- Full tutorial with results: [Data Contracts on Databricks: From Automated Data Quality Rules to Lakeflow Expectations](https://firsteigen.com/blog/data-contracts-on-databricks-from-automated-data-quality-rules-to-lakeflow-expectations/)
- Reference implementation: [databuck-gx-bridge/lakeflow_declarative_pipeline](https://github.com/angsumandutta/databuck-gx-bridge/tree/main/lakeflow_declarative_pipeline)
- [Open Data Contract Standard](https://bitol.io/odcs/)
- [Databricks: Manage data quality with pipeline expectations](https://docs.databricks.com/aws/en/ldp/expectations)
