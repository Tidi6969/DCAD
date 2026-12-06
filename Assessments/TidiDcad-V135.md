# V135 — Integrated source candidate (06/12/2026)

Baseline V134 (SHA-256 f66ca11a566865912a4693510d450b22a9ccd67362912ee08db9d2ea76a9e7be), 1866/1866 manifest digests and CRC verified. [Integrated plan](TidiDcad-V135-Integrated-Plan.md). Source candidate only, not production. No real keys/catalog/license/artifacts modified.

## Actual changes and checkpoint by group
- A/B/C: R004/R095/R043/R046/R054/R055/R056/R057. Preserve 27 legacy identity keys. New x64 administrative identities use Catalog-<SHA256> of canonical family/version/architecture/native extension, separate from local Target-ID artifact-store path. Read-only catalog recheck under SEC06 lock. Shared inventory for Gate/Add-in identity, backup, restore, uniqueness and recovery; guard orphan dynamic identities. Runtime known-target approval remains unchanged. Full catalog/profile backup and blank-catalog restore not implemented. Matching registered tuple required; individual PFX password checks still needed; older binaries reject unknown dynamic labels. Windows CNG/certificate subject and transaction behavior unverified.
- R034: differentiate absent/incomplete/present/pending identity files; no assertion of fingerprint/trust from file presence.
- D: R062 adds explicit V2 unsigned-directory scan, canonical Integration checks, ordinary-file guard, skipped-file notice and maximum 20 eligible items, preserves approval and existing manual selection. R066 records archive intent before rename and receipt after hash check, retains bytes for manual recovery; automatic interrupted-archive recovery still open.
- R075 unchanged: cross-platform suspended Feature aggregation policy unresolved. R090 and R015/R094/R118 unchanged. No new requirement closed. All 12 remain PARTIAL; 11 touched, 1 not modified. 37 SOURCE_EVIDENCE, 12 PARTIAL, 1 CONTRACT_REVIEW, 3 POLICY_OPEN, 4 QA_OPEN = 57. Historical 37 are not full independently re-reviewed. 
- 13 baseline files modified, 1 new source header, no deletions; embedded five-script source and V135 build context synchronized.

## QA actual
- New C++ administrative binding: 1254/1254 each GCC and Clang, 100 distinct dynamic tuples and 27 legacy targets.
- Regression: 2761 per compiler including actual SQLite/catalog registry; compile-time root assertions 1600 per compiler; root rendering/static model 2964 (100 roots); history SQLite 24; source/static/pack/query checks 17/17.
- Native packer: 336 exact payload files, CRC and both embedded arrays match. ZIP 1921 files, all manifest digests verified. Registry harness initially omitted disposable-root argument; reran successfully. No unresolved failure in executed checks.
- Graphifyy unavailable (manual source dependency graph only), full MSVC/Windows PowerShell/CNG, Setup, UI, CAD Build/Load/Runtime and 100 independent full-source logic reviews NotVerified. 100 test datasets do not equal 100 independent reviews. No production approval. STD-18/19/22 + STD-16/17/20 remain mandatory.

## Delivery
TidiDcad-System-V135.zip, 6084849 bytes, SHA-256 ce6cd4b02aaefc0aff85264f8623c5013320c28419d38839ff5a31d3335e18f0. Source ZIP delivered in ChatGPT; GitHub records metadata, not private source/keys. QA-V135 contains logs, source diff, manifest, manual graph, updated 57-item index.

## Next step
Complete the V135 integrated work and acceptance, not mark 53/57 achieved. Resolve R075 and R015/R094/R118/R090 contract questions, verify dynamic enrollment and backup/restore incl matching/missing catalog, batch and interrupted archive on isolated Windows, Graphifyy baseline/final, then close gaps and full regression. Create next code version only if code changes necessary, keep V135 candidate immutable. Preserve Gate/License trust and existing data. No release until evidence and policies cleared.
