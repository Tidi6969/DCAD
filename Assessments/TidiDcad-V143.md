# V143 — bind ZIP proof, manifest and final publication set
Baseline V142 SHA-256 14942ba1aed9aa1f6433ef198ac5e1d514954292634ad93a5e71ef842842faea; CRC and 2242 digests verified. STD18/19/22 consulted. Manual source trace, not Graphifyy. Source candidate only; no production approval.

## Source findings and corrections
R025/R079/R127: V142 verified the ZIP hash but read a separately written manifest into export history without binding its bytes, and verified expected ZIPs without verifying exact ready-directory membership. V143 hashes the already verified archive read handle; writes manifest exclusively with flush and independent SHA256 proof; strict two-hash protocol rejects missing, duplicate or malformed fields. Native caller hashes exactly the bounded bytes consumed for history, independently checks the archive hash, and rejects extra/missing/changed/non-ordinary staged entries before journaling and publication. Both Tab 2/5 shared export and V1/V2 paths use the same code; adapted embedded QA. No changes to license policy, database schema, keys, Gate/SDK, Host approval or canonical security scripts. No live data accessed. 11 baseline files modified (2 substantive, 9 version/status), 2232 unchanged, no deletion. Concurrent privileged modification after final check remains outside guarantee; no cross DB/filesystem atomicity. Historical V88 release harness remains unchanged and superseded by adapted V143 harness for new internal protocol.

## QA
2804 actual portable proof/manifest/ready-set checks using OpenSSL SHA256, 3506 existing export checks and 42 adapted release regression checks per GCC and Clang; 14 primary and 8 linked suites per compiler exit 0, including 1600 SQLite model checks. 28 static/pack checks; Linux native packer built and executed: 336 exact payload files and two embedded arrays. Source diff reviewed; 100 independent full-source reviews not completed. Windows PowerShell/NTFS/MSVC/Setup/UI/CNG, real License and CAD runtime, official Host mapping and pinned Graphifyy NotVerified. Windows fixture updated, not run. 100 fixture variants not 100 independent reviews.
57 requirements: 39 SOURCE_EVIDENCE, 12 PARTIAL, 1 CONTRACT_REVIEW, 1 POLICY_OPEN, 4 QA_OPEN; no additional requirement closed, all acceptance NotVerified.

## Delivery and next
TidiDcad-System-V143.zip: 2315 files, 7303261 bytes, SHA-256 4977c45cc270e1f3605786ffa57cc0bda217f936979ca524bd77763e9ace6c85, CRC and 2314 manifest digests verified. Source ZIP via ChatGPT; GitHub metadata only; no prebuilt Setup.exe.
Stop version churn: run one isolated Windows fixture batch from extracted V143: powershell.exe -NoProfile -File .\QA-V143\RunWindowsFixtures.ps1 . Return Report.csv and relevant logs; optional read-only HostListCsv. Do not bypass execution policy. Actual signed License, CAD and Graphifyy QA remain separate. V144 only for evidenced source changes, prioritizing R094/R118 actual Host mapping, R090 native parity, R054–R057 restoration, R015/R075 issuance and remaining partial scope in one consolidated effort. No new version for QA metadata. Do not invent official vendor/year mappings or weaken trust. Preserve user data and keys. Update progress and next scope, honor STD18/19/22, 100 independent reviews and up to 100 corrective retests subject to HARD STOP.

## Windows QA attempt — 06/12/2026 22:58 UTC+7
Owner attempted `powershell.exe -NoProfile -File .\QA-V143\RunWindowsFixtures.ps1` on Windows. PowerShell rejected unsigned runner before execution (`UnauthorizedAccess`, not digitally signed). All six fixture groups remain NotVerified; no functional failure or PASS inferred. Next: inspect effective policy and available trusted code-signing certificates, use authorized signing path, no policy bypass. No source change or version increment.


## Windows fixture results — 06/12/2026
Owner reports running the isolated V143 Windows fixture runner successfully after SHA-256 of original ZIP matched the recorded digest and extraction into a separate unblocked QA folder. Five fixture groups PASS, one FAIL, four additional checks NotVerified. Results reported by owner; detailed logs not yet received or independently reviewed.

| Check | Result |
|---|---|
| R055-legacy | PASS (fixture only) |
| R066-archive | PASS (fixture only) |
| R054-R057-catalog | FAIL (fixture failed or completion marker missing; root cause unknown) |
| R055-R057-recovery | PASS (fixture only) |
| R094-PE | PASS (fixture only) |
| R127-zip | PASS (fixture only) |
| R118-host-evidence | NotVerified (no HostListCsv) |
| R118-mapping | NotVerified |
| R117-MSVC-CAD-runtime | NotVerified |
| R130-Graphifyy | NotVerified |

Next: obtain full evidence folder ZIP/Report.csv and catalog fixture log, investigate the failure before source modification, rerun affected gates after correction. No production approval, no new requirement closure, no version increment. Mandatory failing fixture blocks release; do not infer real-world backup, Host trust or CAD acceptance from synthetic fixtures.


## Review of uploaded Windows evidence — catalog cleanup failure
Reviewed all eight uploaded logs/Report.csv against the actual V143 ZIP (SHA-256 4977c45cc270e1f3605786ffa57cc0bda217f936979ca524bd77763e9ace6c85). Report confirms 5 PASS / 1 FAIL / 4 NotVerified. Legacy restore, interrupted rollback, archive helper, 400 synthetic PE checks and 10 dummy ZIP checks corroborated by logs. Catalog preparation succeeded; signed Gate and Add-in backups and initial restores reported PASS. Two retained committed-cleanup folders observed during dynamic identity setup. Their full journal.json paths are 261 and 268 characters excluding terminator, beyond traditional Windows MAX_PATH handling. Final exception is DirectoryNotFoundException in QA-V137/TestCatalogBundleWindows.ps1:64 finally Remove-Item -Recurse -Force; PortableSecurity.ps1:169–183 renames journal with a GUID suffix and attempts recursive cleanup. Long-path behavior is a strong hypothesis, not confirmed root cause; finally can obscure a prior assertion error. The byte-for-byte check, idempotent retry and subsequent negative cases/completion marker are absent. Keep catalog group FAIL; do not mark restore fully accepted. Next: repeat isolated V143 fixture runner with TEMP/TMP set only in a child CMD to D:\000\Data\Q143 (short path), capture new logs; compare results, then address production cleanup/path bounds and fixture error preservation if justified. No source change/version increment; no real key/data access. Do not remove retained transaction directories blindly. Four NotVerified gates remain.


## Short TEMP/TMP retest
Owner reran the same V143 Windows fixture runner with child-process TEMP/TMP set to D:\000\Data\Q143. Reported outcome remains 5 PASS / 1 FAIL / 4 NotVerified. R054-R057-catalog still FAIL. Shorter TEMP/TMP alone did not resolve the failure; exact reason and whether the original cleanup exception remains are unknown until the new catalog log is received. Request only new R054-R057-catalog.log; do not repeat passing tests during diagnosis. Preserve mandatory FAIL and prior evidence, no source modification/version increment or production approval.


## Short-path failure diagnosis — QA helper alias collision
Owner supplied the second catalog log: fresh catalog, signed backups and initial Gate/Add-in restores report PASS; subsequent failure is ParameterBindingException for parameter Id (Int64) with restored PFX file path. Actual V143 ZIP inspected, SHA-256 matches recorded baseline. QA-V137/TestCatalogBundleWindows.ps1:19 declares function H; lines 36,38,58,61 invoke H to hash file contents. Windows PowerShell default alias h -> Get-History has precedence over functions, explaining the Id conversion failure (Microsoft Learn about_Command_Precedence and about_History). No alias definitions found in sourced PortableSecurity.ps1. Short paths removed the observed cleanup exception, exposing this separate test harness defect. Catalog group remains FAIL; byte-for-byte restoration and subsequent assertions not yet verified. Proposed targeted diagnostic rerun: new disposable Python catalog, short TEMP/TMP, remove only alias h in the fresh PowerShell test session, invoke original fixture directly, capture complete output. No source edits or version increment, no permanent execution policy change, no production data/keys. Permanent follow-up: descriptive unique fixture hash helper, preserve original error if cleanup fails, investigate production long-path cleanup separately. No acceptance closure before successful rerun; previous five passing groups retained.


## Targeted catalog fixture retest — PASS
Owner reports targeted rerun output `PASS registered metadata retained and existing file untouched` followed by `[PASS] V137 Windows fixture; no live data used.` after the diagnostic short TEMP/TMP and session-local alias h removal. Record six of six fixture groups as PASS across separate runs (five original and catalog targeted retest). Original unmodified consolidated runner still has the known alias collision; full retest log not supplied. Not production acceptance. V144 should permanently rename the fixture hash helper, preserve assertion errors during cleanup, and address observed long-path cleanup behavior with regression evidence. R118 real Host evidence/mapping, R117 MSVC/UI/CAD/License, R130 pinned Graphifyy remain NotVerified. No source change or requirement closure. Proceed to isolated native build/UI QA.


## Installed Shared Gate build — marker missing
Owner screenshot shows SHARED_BUILD_MARKER_MISSING, log path under D:\000\TidiDcad, not proposed isolated QA143 root. V143 source ZIP SHA-256 reverified. ReleaseSecurity.cpp RunInstalledSharedBuild checks DData/BuildCache/Setup-V66/SharedGateBuild.current (ordinary file, <=512 bytes) before child build. Setup.ps1 Save-SharedGateBuildContext writes marker only after successful Build_All and PASS RELEASE. Initial Add-in identity wait returns earlier. Exact installation completion and executable/root in use are not known. Request read-only directory checks of both roots and Setup/Build_All logs if needed. Do not repair production root or manufacture/copy marker; marker binds executable, launcher and context hashes. Native Shared Gate build blocked before invocation; QA remains NotVerified beyond this observed failure. No source changes/version increment.


## Native Setup packaging and installed marker checks
Owner supplied native x64 Setup build console ending [PASS] Setup.exe created at D:\000\Data\TidiDcad-System-V143-QA\Setup.exe. Record native Setup packaging PASS (owner evidence), not native installed application or Gate build acceptance. Setup.exe invocation alone does not establish successful installation. Directory checks: D:\000\TidiDcad\DData\BuildCache\Setup-V66 exists but SharedGateBuild.current is absent; proposed D:\000\TidiDcad-QA143 marker path does not exist. Actual installation completion/root remains unverified. Next: read newest Setup and Build_All logs, identify failure or early return before Save-SharedGateBuildContext; no repair/overwrite or artificial marker, preserve keys and data. No source change/version increment.


## Setup logs — V1 Add-in bootstrap wait confirmed
Reviewed owner uploads Setup(2).log, Build_All(20261206-162459).log and Setup-build-stdout(10).log against V143 source. Setup 23:16:43 stops at Add-in identity setup/restore. Build_All final line and stdout final line: [WAIT ADDIN IDENTITY] SETUP_ADDIN_IDENTITY_REQUIRED. StreamBuild.ps1 lines 132–150 intentionally publishes only admin group and exits 75 when neither V1 Add-in identity state nor installed License suite exists. Setup.ps1 lines 329–338 handles this wait before Save-SharedGateBuildContext. Native admin compile and QA, DCAD_ID build/isolated tests and Add-in identity isolated tests reported PASS; no DCAD_ID or License suite publication. This explains missing marker, not a compiler failure. V1 standalone AddinMode button in Tab 3 for AutoCAD2022 opens OpenAddinManagement; distinct from CadIdentities per-platform V2. Next: use correct V1 identity setup only on genuinely clean system or restore authorized original identity; close admin, resume Setup update/repair at matching root, back up existing data before mutation. Verify PASS RELEASE and marker; no fabricated marker, no replacement keys for existing system. No source change/version increment. Native runtime and production acceptance remain pending.


## Setup completion — owner PASS
Owner supplied Setup completion lines at 23:30:40: `Da luu vung Build Gate chung tu Setup thanh cong.` and `Cài đặt bộ hiện hành hoàn tất. Gate đa nền tảng V2 vẫn chờ nghiệm thu.` Record native Setup installation and saved Shared Gate build context PASS based on owner-reported output; full new logs and marker contents have not been independently inspected. Previous bootstrap wait resolved. Next: invoke installed Build Gate chung in Tab 3, capture output before signing. V2 Gate signing, Host mapping, CAD runtime and production acceptance remain pending; no version increment or source change.
