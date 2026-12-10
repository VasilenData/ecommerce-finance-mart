# E-commerce finance mart

![Finance Mart: trace a number and reproduce the close. Historical retail and synthetic subscriptions.](project-cover.svg)

**A finance mart that turns messy public retail transactions into reconciled sales and customer analysis, an Excel workbook, and a self-serve explorer.**

[Explore sales](https://vasilendata.github.io/ecommerce-finance-mart/explorer/) · [Tableau Public dashboard](https://public.tableau.com/app/profile/vasilen.kanchev/viz/E-CommerceFinanceMartSalesDashboard/E-CommerceFinanceMartsalesdashboard) · [Reconcile local invoices](https://vasilendata.github.io/ecommerce-finance-mart/import/) · [Full evidence](docs/DETAILS.md)

## Result

- **1,067,371 invoice lines** from a public UK wholesaler are normalized. Rejected rows keep reasons; kept and quarantined amounts reconcile to raw data.
- **Return analysis:** a same-customer, product, quantity and price match within 60 minutes flags 989 lines worth GBP 312,458 (44% of credit-note value). Excluding them lowers the reported return rate from 3.65% to 2.09%.
- **Sales trend:** January to November net product revenue rose 2.3% from 2010 to 2011; orders fell 3.7% while average order rose 7%.
- **Verified 11 November 2026 full-source build:** 77 Python tests, 6 Node tests, 14 blocking checks and 124 workbook/SQL comparisons passed.

```mermaid
erDiagram
    fact_lines }o--|| dim_product : stock_code
    fact_lines }o--o| dim_customer : customer_id
    fact_lines }o--|| dim_date : invoice_date
    fact_lines }o--|| fact_invoice : invoice_no
    fact_lines ||--o{ quarantine_lines : "same raw file, split by reason"
```

## Run it

Install dependencies, download the public data, build the marts, then run the tests. Node.js 22 is required for the explorer regression command.

```bash
pip install -r requirements-dev.txt
python -m mart.cli data
python -m mart.cli all
python -m pytest -q
node --test tests_js/*.test.mjs
```

## Decisions

1. **Quarantine exact duplicates rather than drop them.** This treats them as double-posted but keeps the assumption reversible; their net amount is not counted as added gross product sales.
2. **Use the 60-minute reversal rule as a flag, not a verdict.** It requires the same customer, product, quantity and unit price. Later returns remain in the fact table because timestamps cannot prove why an order was reversed.
3. **Build SQL layers and blocking checks in one DuckDB transaction.** A failed rebuild preserves the previous database instead of exposing partial results.

## Limits

- The core analysis uses the public UCI Online Retail II dataset (CC BY 4.0) as practice data, not employer data. It is in GBP and ends on 9 December 2011, so December is partial.
- The invoice workbench uses a synthetic sample and calculates in the browser from local files, with no upload, telemetry or account. Credits, refunds and prepayments are outside its CSV contract.
- Meterwork, subscription and order-stream extensions use synthetic inputs. Their checks show correctness, not measured business impact. Billing examples are not real revenue or customer adoption. Customer-value work is historical research, not measured retention impact or lifetime profit, and its rankings do not show intervention uplift.
- The single controlled CDC restart is not an uptime or recovery SLA. Bookings and recognized revenue are excluded from subscription analysis because the required source contracts are absent.
- The BigQuery experiment loads an already-built monthly mart, not the full pipeline. The Databricks port has not been rerun after later fixes. No managed cloud deployment or stakeholder adoption is established; human review remains pending.

More: [full evidence](docs/DETAILS.md) · [data quality](docs/data_quality.md) · [local invoice contract](docs/LOCAL_IMPORT.md) · [customer-value method](docs/customer_value.md)

**Stack:** Python, SQL, DuckDB, pandas, openpyxl, Excel, pytest, ruff, Node.js, Spark SQL, Databricks.
