# TidiDcad V144 — consolidated Windows QA correction

Source candidate, not production. Baseline V143 SHA256 `4977c45cc270e1f3605786ffa57cc0bda217f936979ca524bd77763e9ace6c85`; verified CRC and 2314 manifest entries. V144 ZIP SHA256 `b800e7bc2e72560a6a731cbd02b3d2072dcad36be561a84862b94de56400eaf5`, 7,509,217 bytes, 2390 members, CRC and 2389 manifest hashes verified. 13 modified baseline files, 2302 unchanged, none deleted. Source ZIP delivered in chat; no source/private keys uploaded here.

## Scope
- V143 owner native Gate compile PASS but installed VERIFY FAIL missing Origin: shared local receipt producer and strict typed reader, valid old local receipts supported, explicit wrong origin and external artifacts rejected, external RSA signature verification preserved.
- V143 catalog fixture alias H fixed in new V144 fixture; cleanup failure does not obscure assertion, PASS marker follows cleanup. Shorter disposable transaction archive names for commit/rollback; previous archives preserved. Arbitrary long path/access failures and retained historical cleanup folders are not automatically repaired.
- Clarify V1 Setup key vs V2 per-platform Add-in in UI and Setup instructions. Existing authorization and routing unchanged.
- Review identified stale V135 context in source Open/Export; align Setup, launcher, export V144. Embedded canonical scripts synchronized.
- Preserve database/schema, keys, Gate/License policy, Host approval, SDK and live data. No official publication approval. Local receipts are not independent signed attestations of execution.

## QA
14 primary + 8 linked portable suites per GCC/Clang exit 0; ZIP proof 2804, export 3506, release regression 42 each compiler; SQLite 1600 model cases; 26 static checks; native Linux packer exact 336 entries and both embedded arrays. Final review script corrections followed by SQLite/static/pack recheck; C++ test scope unchanged. New Windows receipt, cleanup and corrected catalog fixtures supplied but not executed here. MSVC/Windows Setup/UI/CAD/real License/Graphifyy/100 independent review NotVerified. 39 SOURCE_EVIDENCE, 12 PARTIAL, 1 CONTRACT_REVIEW, 1 POLICY_OPEN, 4 QA_OPEN; no acceptance closure. STD18/19/22 read; manual graph only.

## Next
Isolated verified extraction, run QA-V144/RunWindowsFixtures.ps1 (approved session-local RemoteSigned, short TEMP if needed); eight fixture groups expected PASS. Build Setup V144, update/repair backed-up QA installation (preserve keys), verify context and Build Gate chung -> PASS INSTALLED SHARED BUILD. Check source Open/Export and labels. Continue Gate signing and Host evidence, Add-in, real License/ZIP/CAD QA. R118 vendor/year mapping, R090 native parity, R129 UI, R130 Graphifyy pending. No new version merely for evidence.
