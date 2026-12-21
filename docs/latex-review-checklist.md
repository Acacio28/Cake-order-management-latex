# LaTeX Report Review Checklist

File reviewed: `Relatoriu_CakeOrder_Format.tex`
App repo cross-checked: `/home/noro18/AndroidStudioProjects/OrderManagementCake`
Last updated: 2026-12-21

Use `- [x]` when done, `- [ ]` when still pending.

> Note: line numbers refer to the original file at commit `0d9a76c` and may shift as lines are added/removed.

## Repo / Workflow Setup (done)

- [x] Branch `fix/student-id` created with student ID typo fix (commit `3e377a4`)
- [x] `AGENTS.md` added: do not commit unless the user explicitly says so
- [x] `origin` = own fork (`Noro18/Cake-order-management-latex`), `upstream` = friend's repo (`Acacio28/Cake-order-management-latex`)
- [x] `remote.pushDefault = origin`
- [ ] Open PR from `Noro18:fix/student-id` to `Acacio28:main` (not created yet)
- [ ] Merge `fix/student-id` into `main` once PR is accepted

## Solved

- [x] Student ID `202230204065` (12 digits) corrected to `20230204065` (line 171, on branch `fix/student-id`)
- [x] Real author names set in `pdfauthor` metadata and unused `\naranHakerek` / `\nreHakerek` placeholder macros removed (branch `fix/pdf-author-and-unused-macros`)

## A. Placeholders in the PDF

- [x] `[NARAN KOMPLETU]`, `[NRE]` in unused macros (L56–57) and `[Naran kompletu]` in `pdfauthor` (L131) — fixed, not rendered in body, metadata now has real authors
- [ ] Cover title `RELATORIO PROJETU` → `RELATÓRIU` (L160; inconsistent with L55)
- [ ] Abstract result placeholder `[hatama rezultadu reál: kazu teste hira pasa husi total, tempu média]` (L187)
- [ ] Literature review instruction note (L305) + `[Estudu 1–3 -- autor, tinan]` (L310–312)
- [ ] Storage `[__ MB]` (L394)
- [ ] OS `[Windows/Linux -- hatama]` and Android Studio `[versaun -- hatama]` (L618–619)
- [ ] Device model/version `[modelu/versaun -- hatama]` (L633) and `[modelu/versaun]` (L783)
- [ ] Unit test results `[Pass/Fail]` ×3 (L788–790)
- [ ] Table 5.1 results `[Pass/Fail]` ×10, T-01…T-10 (L798–807)
- [ ] Hardware testing blank results `[ ]` ×6 (L814–819)
- [ ] Software testing blank results `[ ]` ×5 (L825–829)
- [ ] Table 5.2 performance placeholders `[__ minutu]`, `[__ segundu]`, `[__ %]`, `[__]` (L837–840)
- [ ] Instruction text still in body: L773, L842 (`hafoin kompleta tabela…`), L844 (`sujere:`)
- [ ] Bibliography template entries + instruction `[Apelidu, Inisial.]` (L898–901)
- [ ] Appendix instruction text `Hatama screenshot…` / `Hatama tabela teste kompletu…` (L916, L919)

## B. Missing Content

- [ ] Real related studies in Literature Review; currently only placeholder rows
- [ ] In-text citations (`\cite{}` currently unused anywhere)
- [ ] Real academic bibliography (currently only 4–5 docs/GitHub links + templates)
- [ ] Real Chapter 5 results: pass/fail counts, failure causes/fixes, performance measurements, analysis
- [ ] Appendix artifacts: screenshots for New Order Form, Clients list, Settings, notification; `./gradlew test` output; UAT results
- [ ] Functional test case for FR-11 (Settings) missing from T-01…T-10
- [ ] Real environment/device details (OS, Android Studio version, phone model/version)

## C. Inconsistencies with the Actual App

- [ ] `PricingLogicTest.kt` will not compile, so `./gradlew test` claim is currently false:
  - [ ] Mockito (`org.mockito.Mockito`) used but no Mockito `testImplementation` in `app/build.gradle.kts`
  - [ ] `NewOrderViewModel` now takes 8 params including `alarmScheduler`, test passes 7
  - [ ] `getPriceFor()` is `suspend` and returns `Double?`; test treats it as plain `Double`
  - [ ] Test mocks `getPrice()` to return 45.0 instead of verifying seeded `price_table` row (Circle/8in = 45.0)
- [ ] Table 2.1 row 2 (L311) claims app reschedules alarms after restart — false, `BootReceiver` is TODO
- [ ] Settings (L454) says privacy policy is managed; `Privacy Policy`, `Backup & Restore`, `Language` items are all commented out in `SettingsScreen.kt`. Limitations mention only backup/restore and language
- [ ] Optional: directory tree omits `notifications/NotificationHelper.kt` and `ui/setting_options/`
- [ ] Optional: `OrderItemEntity.kt`, `OrderItemDao.kt`, `OrderWithItems.kt` exist in repo but are not registered in `OrderDatabase` (7 tables is still accurate)

## D. Figures, Tables, and LaTeX Structure

- [ ] Figure 3.2 (Use Case, L443) printed before Figure 3.1 (Architecture, L485)
- [ ] State diagram (L496–508) is unnumbered and missing from List of Figures
- [ ] 10 tables have no caption/number and are missing from List of Tables: L277, L329, L353, L410, L447, L459, L763, L786, L812, L823
- [ ] LOF/LOT are hard-coded and titles differ from captions (e.g. "Interface Dashboard" vs "Dashboard", "Página Detallu Kliente" vs "Detallu Kliente")
- [ ] Captions use manual `\figcap`/`\tabcap` instead of `\caption`, causing warning `Unused \captionsetup[table]` (L51)
- [ ] `\scriptcaption` + `los` list defined (L87–93) but never used; code excerpts in 4.4 are unnumbered
- [ ] LaTeX warnings: hyperref anchor warning at L891; overfull hbox in Table 2.1 (L313, ~13pt) and LOF/LOT tables (~3.5pt)
- [ ] Minor: "Página Detallu Kliente" spelling on L211 ("Pájina"); duplicate comment L154–155
