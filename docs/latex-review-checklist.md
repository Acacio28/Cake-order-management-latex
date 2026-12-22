# LaTeX Report Review Checklist

File reviewed: `Relatoriu_CakeOrder_Format.tex`
App repo cross-checked: `/home/noro18/AndroidStudioProjects/OrderManagementCake`
Last updated: 2026-12-22
Baseline: `main` at `f7c7630` (all merged PRs #1–#6 present)

Use `- [x]` when done, `- [ ]` when still pending.

> Note: line numbers refer to `main` at `f7c7630` and may shift as lines are added/removed.

## Repo / Workflow Setup (done)

- [x] `origin` = own fork (`Noro18/Cake-order-management-latex`), `upstream` = friend's repo (`Acacio28/Cake-order-management-latex`)
- [x] `remote.pushDefault = origin`
- [x] `AGENTS.md` added: do not commit unless the user explicitly says so
- [x] PR #1 (`fix/student-id`) opened and merged
- [x] PR #2 (`fix/pdf-author-and-unused-macros`) opened and merged
- [x] PR #3 (`fix/background-section`) opened and merged
- [x] PR #4 (`fix/abstract-framing`) opened and merged
- [x] PR #5 (`fix/table-2-1-focus`) opened and merged
- [x] PR #6 (`fix/environment-placeholders`) opened and merged
- [x] `main` pulled to `f7c7630` and PDF recompiled (37 pages, correct author metadata)

## Solved

- [x] Student ID `202230204065` → `20230204065` (PR #1)
- [x] Real author names in `pdfauthor` metadata; unused `\naranHakerek` / `\nreHakerek` removed (PR #2)
- [x] Background, Project Benefits, Scope and Limitations rewritten with single-user/internal-tool framing; interview source changed to `na'in ba padaria (utilizadór aplikasaun)` (PR #3)
- [x] Abstract first paragraph reframed as internal bakery tool, removed `pedidu antesipadu` (PR #4)
- [x] Table 2.1 rows 1 and 3 "Foku prinsipál" cells clarified (PR #5)
- [x] Environment placeholders filled: storage `500 MB to'o 1 GB` (L393), OS `Linux (Manjaro no Debian)` (L617), Android Studio `Otter 2 Feature Drop (2025.2.2)` (L618), test device `Oppo Reno Pro 5G` (L632, L782) (PR #6)

## A. Placeholders in the PDF

- [x] Cover title `RELATORIO PROJETU` → `RELATÓRIU PROJETU` (L158)
- [x] Abstract result placeholder removed + future tense changed to past; points to Chapter 5 results (L185)
- [x] Literature review instruction note removed; Table 2.1 rows done (Febri \& Sunoto, 2026; Sugianto, 2026; bibliography added); row 3 removed
- [x] Unit test results: OrderDraftTest Pass (3/3), OrderStatusTest Pass (2/2), PricingLogicTest Pass (1/1) (L787–789)
- [x] Table 5.1 results: T-01, T-03…T-10 Pass; T-02 Fail (client saved with empty name) (L797–806)
- [x] Hardware testing results: 5 Pass; Restart device Fail (BootReceiver rescheduling still TODO/known limitation) (L811–817)
- [x] Software testing results: all 5 Pass (unit test 7/7; database integrity, price table, theme, Android compatibility) (L822–827)
- [x] Table 5.2 performance placeholders filled: lookup ~20 s vs <1 s; recording 0.95 vs 1.28 min; price calc ~30 s vs <1 s; errors 0% vs 0% (L835–839)
- [x] Instruction text removed: L772 note deleted; L841/L843 replaced with real analysis and methodology
- [x] Bibliography instruction + template entries removed; real references remain
- [x] Appendix instruction text replaced with descriptive text (Figures 4.1–4.4 and test results summary)

## B. Missing Content

- [x] Real related studies in Literature Review (Febri \& Sunoto, 2026; Sugianto, 2026)
- [ ] In-text citations (`\cite{}` currently unused anywhere)
- [ ] Real academic bibliography (currently only 5 web docs/GitHub links + templates)
- [ ] Real Chapter 5 results: pass/fail counts, failure causes/fixes, performance measurements, analysis
- [ ] Appendix artifacts: screenshots for New Order Form, Clients list, Settings, notification; `./gradlew test` output; UAT results
- [ ] Functional test case for FR-11 (Settings) missing from T-01…T-10
- [ ] Framing leftovers still saying `na'i-bolu`: L780 (UAT line), L843

## C. Inconsistencies with the Actual App

- [ ] `PricingLogicTest.kt` will not compile, so `./gradlew test` claim is currently false:
  - [ ] Mockito (`org.mockito.Mockito`) used but no Mockito `testImplementation` in `app/build.gradle.kts`
  - [ ] `NewOrderViewModel` now takes 8 params including `alarmScheduler`, test passes 7
  - [ ] `getPriceFor()` is `suspend` and returns `Double?`; test treats it as plain `Double`
  - [ ] Test mocks `getPrice()` to return 45.0 instead of verifying seeded `price_table` row (Circle/8in = 45.0)
- [ ] Table 2.1 row 2 (L310) claims app reschedules alarms after restart — false, `BootReceiver` is TODO
- [ ] Settings (L453) says privacy policy is managed; `Privacy Policy`, `Backup & Restore`, `Language` items are all commented out in `SettingsScreen.kt`. Limitations (L878) mentions only backup/restore and language; L287/L657/L871 also need checking
- [ ] Optional: directory tree omits `notifications/NotificationHelper.kt` and `ui/setting_options/`
- [ ] Optional: `OrderItemEntity.kt`, `OrderItemDao.kt`, `OrderWithItems.kt` exist in repo but are not registered in `OrderDatabase` (7 tables is still accurate)

## D. Figures, Tables, and LaTeX Structure

- [ ] Figure 3.2 (Use Case, L442) printed before Figure 3.1 (Architecture, L484)
- [ ] State diagram (L496–506) is unnumbered and missing from List of Figures
- [ ] 10 tables have no caption/number and are missing from List of Tables: L275, L328, L352, L409, L446, L458, L762, L785, L811, L822
- [ ] LOF/LOT are hard-coded and titles differ from captions (e.g. "Interface Dashboard" vs "Dashboard", "Página Detallu Kliente" vs "Detallu Kliente")
- [ ] Captions use manual `\figcap`/`\tabcap` instead of `\caption`, causing warning `Unused \captionsetup[table]` (L51)
- [ ] `\scriptcaption` + `los` list defined (L87–93) but never used; code excerpts in 4.4 are unnumbered
- [ ] LaTeX warnings: hyperref anchor warning at L891; overfull hbox in Table 2.1 (L311, ~13pt) and LOF/LOT tables (~3.5pt)
- [ ] Minor: "Página Detallu Kliente" spelling on L209 ("Pájina"); duplicate comment L152–153

## Next Priorities (suggested order)

1. **Mechanical batch (no external info needed):**
   - Cover title accent `RELATORIO` → `RELATÓRIU` (L158)
   - Table 2.1 row 2 (L310) restart claim → match `BootReceiver` limitation
   - Settings privacy-policy overclaim (L453, plus L287/L657/L871) → align with `SettingsScreen.kt`
   - Framing leftovers `na'i-bolu` (L780, L843)
2. **User-supplied environment/test data:** test results, Table 5.2 measurements, UAT, screenshots
3. **Literature review + bibliography:** real studies and `\cite{}`
4. **Fix `PricingLogicTest.kt` / run `./gradlew test`** so test claims are credible
5. **Structural LaTeX cleanup:** figure/table ordering, captions, LOF/LOT, warnings
