# V141 — linked issuance, diagnostic and Host evidence correction (06/12/2026)
Baseline V140 SHA-256 644ffd8189ece2958756d97f16c96b7fe082664a1efe17896a531b086daab24b; 2146 digests and CRC verified. Source candidate only. STD18/19/22 reviewed; manual dependency graph, not Graphifyy. No live data/keys/artifacts touched.

## Actual changes
- R075: do not count legacy V1 release for issuance unless exactly one active eligible AutoCAD 2022 x64 catalog target exists, using existing V1 export eligibility. V2 path and independent selected-target export checks unchanged.
- R090: Inspector absolute Windows path check before SDK; embedded NUL rejected. Actual Inspector and V1 Gate source parity tested with mock SDK. V2 direct APIs remain denied; no changes to Gate DLL/SDK or trust.
- R094/R118: one read-only PE/Authenticode/locked-stream SHA-256 measurement for enrollment/publication/history restore, includes manufacturer metadata, product/version, original filename, signer subject and certificate SHA-256. Preview confirmation binds signer certificate hash. Metadata sanitized for display, not proof of actual vendor/year mapping. Windows read-only evidence collector included (QA-V141/CollectHostEvidenceWindows.ps1). Does not authorize or import trust. Actual vendor/product/year mappings and signed EXEs unverified; R118 remains open.
- 13 baseline files modified, 2134 unchanged, no deletion. Setup V141 and canonical embedded scripts synchronized. No new schema, keys, License format or issuance policy. 39 SOURCE_EVIDENCE, 12 PARTIAL, 1 CONTRACT_REVIEW, 1 POLICY_OPEN, 4 QA_OPEN =57; no new closures.

## QA
- Each GCC/Clang: 1200 legacy target helper checks, 1200 issue eligibility checks with simulated verifier, 6100 actual Inspector/Gate V1 mapping checks with mock SDK (including 100 Inspector embedded NUL rejection checks), V2 direct-deny fixture, 155 request and 131 integration checks. Combined shell status 1 despite logs; integration independently rerun exit 0 each using new disposable directories, remaining five harnesses rerun exit 0 each.
- 18 static checks; actual native pack 336 entries CRC and both embedded arrays match; repacked after final QA status text change. ZIP 2174 files, 2173 digests/CRC verified.
- Full 14-suite regression, Windows MSVC/PowerShell/Setup/UI/CNG/CAD Build/Load/Runtime, actual Host/vendor mapping and signed License, Graphifyy and 100 independent logic reviews NotVerified. No claim that 100 datasets equal 100 reviews.

## Package and next step
TidiDcad-System-V141.zip, 7005022 bytes, SHA-256 86d84424a01c9bd6434fee833d70a5870c67554d3609cf7537bd29557824e7c5. ZIP source delivered via ChatGPT, GitHub metadata only. No prebuilt Setup.exe or production approval.
Do not create V142 merely for small changes or QA metadata. Obtain read-only Windows evidence from real official CAD EXEs; verify product/year mapping R118 and runtime R094; actual signed License parity R090; run isolated V140 migration/issuance and V137/V138 restore fixtures, full regression and Graphifyy; consolidate evidenced fixes for remaining 12 partial items in next source version. Preserve data/keys/trust; update progress after each code change and always propose next scope. Owner 100 reviews and up to 100 corrective loops subject to HARD STOP; not yet met.
