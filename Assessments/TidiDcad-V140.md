# TidiDcad V140 — Feature allocation and cross-platform issue policy

Date: 2026-12-06. Baseline V139 SHA-256 fb8f605deb5e428d04857e3cb5ef16cbb836f9f50e6819737f06a9d8f9a0d553. V140 source package: TidiDcad-System-V140.zip, 6,865,516 bytes, 2147 members, SHA-256 644ffd8189ece2958756d97f16c96b7fe082664a1efe17896a531b086daab24b. ZIP CRC and 2146 manifest digests verified. Package delivered in conversation; GitHub records metadata/evidence summary, not private source. No production acceptance.

## Implementation
- R015: persistent per-tool Feature high-water mark, insert/identity protection, physical purge retains allocation history. Existing V4 database backup before additive migration; conservative legacy sequence-based reservation, with possible early exhaustion. Cannot reconstruct lost historical IDs or guarantee against restored older database snapshots. No live data migration performed.
- R075: embedded Tab 5 checks active Tool/Feature rights against at least one independently verified active release before generation and before seal, reusing existing V1/V2 verifiers and operation lock; selected CAD independently verified during export. License remains platform-independent. Existing signed licenses, keys, MachinePolicy and standalone issuer behavior unchanged. Native signature/issuance validation still pending.
- R094: added executable PE x64 structural checks to enrollment/publication/history restore while preserving Authenticode and trust requirements. Partial only.
- R118: exact vendor/product/year mappings still need authenticated actual CAD EXEs and specification evidence; no invented mapping.
- R090: source comparison and nine mock SDK cases per compiler; native equivalence remains contract review. No trust bypass or SDK/Gate contract change.

19 baseline files modified, 2097 unchanged, none deleted; 31 additional files including QA evidence. No prebuilt Setup.exe. 57-item index: 39 SOURCE_EVIDENCE (R015/R075 added), 12 PARTIAL, 1 CONTRACT_REVIEW, 1 POLICY_OPEN, 4 QA_OPEN. All current acceptance NotVerified. Source evidence is not accepted completion; 53/57 source goal and 57/57 acceptance goal not achieved.

## Verification
- Baseline CRC and 2115 manifest digests verified.
- GCC and Clang: 6562 actual Catalog/SQLite migration checks each (100 disposable DB datasets plus historical purge fixture); 1200 actual portable eligibility helper checks each using simulated verifiers.
- Relevant regressions each compiler: 131 integration, 27 target evidence, 102 registry, 63 V2 export contract, 9 mock diagnostics. Catalog boundary/persistence fixture passed after correcting the disposable test path rejected by its guard.
- 25 static/package checks; native packer 336 payload entries and both embedded arrays match byte-for-byte; five embedded scripts exact. Final ZIP CRC and 2146 member digests verified.
- Full 14-suite regression not rerun. 100 independent source logic reviews not completed (100 datasets are not equivalent). Graphifyy, MSVC/Windows, PowerShell/CNG, Setup/UI and actual CAD build/load/runtime NotVerified. Windows PE fixture included, not executed. Manual dependency diagram only, not Graphifyy output. No live keys or customer data touched.

## Next consolidated scope
First run isolated Windows acceptance on V140: actual migrated database and Feature purge/boundaries; real V1/V2 signed release eligibility, issuance and selected-CAD export; pinned Graphifyy baseline/final, full regression and remaining 57-item acceptance. If changes are evidenced, next version V141 consolidates R094/R118 authenticated host mappings, R090 native SDK/Gate equivalence without bypass, and remaining linked partial scope R004/R034/R043/R046/R054/R055/R056/R057/R062/R066/R094/R095. Do not increment version solely for QA metadata. Preserve prior data and trust; observe STD18/19/22 and owner review/retest requirements, HARD STOP on missing evidence. Report next version scope and update GitHub after changes.
