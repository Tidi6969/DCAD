# TidiDcad V148 — cross-tab workflow and shared identity correction

Actual V147 baseline SHA256 `594a2a292dba8f9b9346d5fc8338ff131fcbccc845f4ada05952a6756ef98f0a`, CRC and 2621 manifest entries checked. V148 ZIP SHA256 `5befd07a512e8e0255553ab0409934e7dd97c585986d2a07dac252463da4be05`, 8,167,809 bytes, 2703 entries, CRC and 2702 manifest digests checked. 16 original files modified, 2606 unchanged, none deleted. Source supplied in chat, no keys or ZIP uploaded to this metadata repository.

## Source changes
- CustomerRow name is an immutable history_key, not display_name; keep historical License references. Stable CustomerId/DeviceId/machine selection, return committed customer ID, compare-and-set customer retirement, exact registration checks.
- Preserve dirty issuer draft across passive refresh or missing/retired/re-enrolled devices, require matching machine and current issuance before signing. Explicit discard; no automatic transfer of rights. Refresh catalog/history at tab entry, no cross-process background synchronization.
- Tab5 lacked direct ZIP action in V147. Add ZIP/history buttons sharing Tab2 engine, scoped to selected machine; common export history queries. Use authorized target resolver in Runtime preparation, export and repeated prepublication checks. Preserve legacy storage and unknown-target denial; no policy relaxation.
- Schema verified unchanged byte-for-byte in ensureCustomers, no keys, License format or trust policy changes. Native synthetic customer workflow fixture revised, not executed.

## Evidence
2544 new portable device/draft/path checks per GCC and Clang; 1000 exact-source SQL checks (disposable SQLite, synthetic issuances table); 62 inherited static assertions; primary 14 and linked 8 portable suites per compiler exit 0; release regression exit 0 (2804 proof, 3506 export, 42 regression per compiler); 1600 catalog-profile SQL cases; native Linux packer exact 337 files and two arrays. Workflow-Links.csv traces 11 current workflow anchors. 53 of 57 historical anchors matched uniquely, 4 unresolved; historical classifications unchanged 39 SOURCE_EVIDENCE, 12 PARTIAL, 1 CONTRACT_REVIEW, 1 POLICY_OPEN, 4 QA_OPEN. No acceptance closure. Manual source graph only, no pinned Graphifyy execution. MSVC, Windows UI/CNG, CAD, real License and 100 independent reviews NotVerified.

## Limits and remaining work
V148 is an incomplete source candidate, not production and not complete 57/57. Native five-tab workflow, broader legacy/runtime path migration, clean-machine restoration, V2 version management, actual Host mapping, Graphifyy and native SDK parity remain. No new intermediate manual test requested. STD18/19/22 reviewed from official repository; no claim of full compliance.
