# Verification Record

This record summarizes the deployed contract and two observed calls. It is not an independent security audit, and the results do not establish product safety.

## Contract deployment

- Contract: `RecallScopeWitness`
- Contract address: [`0x01FeF2890A7f03265a9B49Bde526692b64A86688`](https://explorer-studio.genlayer.com/address/0x01FeF2890A7f03265a9B49Bde526692b64A86688)
- Deployment transaction: [`0x84ec9b0480eb856eb3b3fe1be31492fe0515b8f9aea7b1ab8dfc00cea75e1a81`](https://explorer-studio.genlayer.com/tx/0x84ec9b0480eb856eb3b3fe1be31492fe0515b8f9aea7b1ab8dfc00cea75e1a81)
- Explorer status: `FINALIZED`; consensus: `Accepted`
- Source file: [`contracts/recall_scope_witness.py`](contracts/recall_scope_witness.py)

## Evidence source

The tests used the [FDA-hosted notice for Vitruvias Therapeutics' recall of Thyroid Tablets, USP 30 mg](https://www.fda.gov/safety/recalls-market-withdrawals-safety-alerts/vitruvias-therapeutics-inc-issues-nationwide-recall-one-lot-thyroid-tablets-usp-30-mg-due-potential). The page identifies lot `504950`. FDA notes that it posts the company's announcement as a public service and does not endorse the product or company.

## Test 1 — explicitly listed lot

- Product query: `Thyroid Tablets USP 30 mg`
- Lot query: `504950`
- Transaction: [`0x90159e72f97e0f902c84a89cbe921043f9d79468fe8a1c95257a3993cc703a55`](https://explorer-studio.genlayer.com/tx/0x90159e72f97e0f902c84a89cbe921043f9d79468fe8a1c95257a3993cc703a55)
- Explorer status: `FINALIZED`; consensus: `Accepted`; execution: `SUCCESS`
- Result: `MATCHES_RECALL`
- Extracted evidence: `notice_kind=RECALL`, `product_scope=EXACT_MATCH`, `lot_scope=EXACT_MATCH`, `scope_is_closed=YES`
- Explorer fee: `0.000095 GEN` paid; `0.000015 GEN` refunded

## Test 2 — lot outside the notice's stated scope

- Product query: `Thyroid Tablets USP 30 mg`
- Lot query: `999999`
- Transaction: [`0x811701df2d856d8c9932fc31e9b7150c9d750e3ebe43a1788c17a0efc69e6313`](https://explorer-studio.genlayer.com/tx/0x811701df2d856d8c9932fc31e9b7150c9d750e3ebe43a1788c17a0efc69e6313)
- Explorer status: `FINALIZED`; consensus: `Accepted`; execution: `SUCCESS`
- Result: `NOT_EXPLICITLY_LISTED`
- Extracted evidence: `notice_kind=RECALL`, `product_scope=EXACT_MATCH`, `lot_scope=EXPLICIT_NON_MATCH`, `scope_is_closed=YES`
- Explorer fee: `0.000095 GEN` paid; `0.000015 GEN` refunded

## Interpretation limits

`NOT_EXPLICITLY_LISTED` means only that the query was classified as outside the explicit, closed scope of this particular notice. It does **not** establish that a product is safe, that no other recall applies, or that the source page is exhaustive. The classifications depend on retrieving and interpreting the supplied webpage; two successful example calls do not demonstrate broad accuracy or reliability.

## Explorer timestamp note

The Explorer pages currently show `Dec 19, 2026` for these transactions, later than the date this record was prepared (`2026-10-29`). This record therefore does not rely on those displayed timestamps; they should be independently clarified before using them as chronological evidence.
