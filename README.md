# RecallScopeWitness

`RecallScopeWitness` is a GenLayer intelligent contract that compares a product and lot/batch query with the text of one user-supplied public HTTPS notice. It records a cautious, evidence-based classification and the extracted scope fields.

**This is not a product-safety checker.** A result applies only to the specific page and query submitted; it does not establish safety, prove that no other recall applies, or guarantee that all notices were found.

## Deployment

- Contract: `RecallScopeWitness`
- Address: [`0x01FeF2890A7f03265a9B49Bde526692b64A86688`](https://explorer-studio.genlayer.com/address/0x01FeF2890A7f03265a9B49Bde526692b64A86688)
- Deployment receipt: [`0x84ec9b0480eb856eb3b3fe1be31492fe0515b8f9aea7b1ab8dfc00cea75e1a81`](https://explorer-studio.genlayer.com/tx/0x84ec9b0480eb856eb3b3fe1be31492fe0515b8f9aea7b1ab8dfc00cea75e1a81) — Explorer status `FINALIZED`, consensus `Accepted`
- Contract source: [`contracts/recall_scope_witness.py`](contracts/recall_scope_witness.py)

## How it works

1. A caller submits a notice URL, product description, and lot/batch identifier to `witness_recall`.
2. The contract renders the supplied page as text and asks GenLayer's non-deterministic execution to classify only what the page explicitly says.
3. The normalized extraction is checked with the equivalence principle; the contract stores the report and updates counters and history.

The URL validator accepts public HTTPS DNS hostnames, but does **not** authenticate the publisher or restrict URLs to government domains. Verify the source yourself before relying on a report.

## Result statuses

- `MATCHES_RECALL` — the supplied notice was classified as a recall and the product plus queried lot explicitly matched, or the notice explicitly covered all lots.
- `NOT_EXPLICITLY_LISTED` — the notice was classified as having a closed scope and the query was classified outside it. This does **not** mean the product is safe.
- `INSUFFICIENT_EVIDENCE` — the recall, product, lot, or scope could not be established clearly.
- `SOURCE_UNAVAILABLE` — the page could not be retrieved or its evidence could not be extracted.

## Contract interface

Write method:

```text
witness_recall(notice_url, product_query, lot_query)
```

View methods:

```text
get_state()
get_last_report()
get_history_entry(index)
```

Example inputs used in the recorded tests:

```text
notice_url    = https://www.fda.gov/safety/recalls-market-withdrawals-safety-alerts/vitruvias-therapeutics-inc-issues-nationwide-recall-one-lot-thyroid-tablets-usp-30-mg-due-potential
product_query = Thyroid Tablets USP 30 mg
lot_query     = 504950
```

The [FDA-hosted page](https://www.fda.gov/safety/recalls-market-withdrawals-safety-alerts/vitruvias-therapeutics-inc-issues-nationwide-recall-one-lot-thyroid-tablets-usp-30-mg-due-potential) identifies lot `504950` in a company recall announcement. FDA notes that it posts the company's announcement as a public service and does not endorse the product or company.

## Recorded tests

- Lot `504950` → `MATCHES_RECALL`: [Explorer receipt](https://explorer-studio.genlayer.com/tx/0x90159e72f97e0f902c84a89cbe921043f9d79468fe8a1c95257a3993cc703a55)
- Lot `999999` → `NOT_EXPLICITLY_LISTED`: [Explorer receipt](https://explorer-studio.genlayer.com/tx/0x811701df2d856d8c9932fc31e9b7150c9d750e3ebe43a1788c17a0efc69e6313)

Both receipts show `FINALIZED`, consensus `Accepted`, and execution `SUCCESS`. See [`VERIFICATION.md`](VERIFICATION.md) for the extracted evidence, transaction details, limitations, and an Explorer timestamp discrepancy.

## Limitations

The contract reads and interprets the particular webpage supplied by the caller. It does not independently verify that a page is an official notice, that its content is complete or current, or that another recall does not exist. Classifications can be incomplete or incorrect. Do not use this contract to make medical, safety, or purchasing decisions; consult the relevant regulator, manufacturer, or healthcare professional as appropriate.

## License

This project is licensed under the MIT License. See [`LICENSE`](LICENSE).
