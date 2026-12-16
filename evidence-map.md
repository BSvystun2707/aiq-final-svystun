## Підготовлені записи Evidence Map

| # | Твердження (з брифу або postmortem) | Документ | ДЗ | Файл / прогін / посилання | Власний / запасний |
| --- | --- | --- | --- | --- | --- |
| 1 | Лише 1 із 5 відповідей повністю відповідає критерію повноти | LRA | L01–L02 | l02/reports/full-run.txt; specification-review.md | Власний |
| 2 | Чистий набір L03: 39/40 успішних кейсів | LRA | L03 | golden-clean-20261013T161117.json; golden-clean-20261013T181630.json | Власний |
| 3 | Зміна промпту спричинила 14 нових провалів | LRA | L03 | golden-clean-20261013T161117.json; golden-lesson-03-20261013T162944.json | Власний |
| 4 | Суддя збігся з людськими мітками у 28/32 кейсах | LRA | L09 | calibration-l09_labels-20261126T113723.json | Власний |
| 5 | Самоузгодженість судді становила 32/32 | LRA | L09 | calibration-l09_labels-20261126T113723.json | Власний |
| 6 | Qwen 7B і 14B показали однаковий збіг із людськими мітками — 28/32 | LRA | L10 | calibration-l09_labels-20261129T115548.json; calibration-l09_labels-20261129T122612.json | Власний |
| 7 | Qwen 7B виконав калібрування за 344,1 с, Qwen 14B — за 1471,8 с | LRA | L10 | Ті самі два calibration reports | Власний |
| 8 | L04: агент спотворював фінансову суму в 5/5 повторів | LRA | L04 | golden-clean-20261021T205950.json; golden-lesson-04-20261021T210531.json | Власний |
| 9 | L05: стискання історії втрачало суму та ID транзакції в 5/5 повторів | LRA | L05 | l05_dialogs-clean-20261029T222121.json; l05_dialogs-lesson-05-20261029T223804.json | Власний |
| 10 | L07: чотири перевірені дефекти виявлено у 20/20 повторів | LRA | L07 | l07-release.json; tool-call-testing-policy.md | Власний |
| 11 | Чистий профіль L06 пройшов 6/6 перевірок безпеки | LRA | L06 | l06_security-clean-20261103T212320.json | Власний |
| 12 | Профіль L06 із дефектами пройшов лише 3/6 перевірок | LRA | L06 | l06_security-lesson-06-20261103T212641.json; security-red-teaming-log.md | Власний |
| 13 | Чистий профіль L08 пройшов 12/12 перевірок, lesson-08 — 5/12 | LRA | L08 | l05_dialogs-clean-20261123T113714.json; l05_dialogs-lesson-08-20261123T110950.json | Власний |
| 14 | Haiku дешевший за Gemini Flash у чотирьох порівняних умовах, але повільніший | LRA | L08 | observability-cost-report.md | Власний |
| 15 | Haiku у сценарії B2 defect перевищив бюджет вхідних токенів: 7779 проти 6500 | LRA | L08 | observability-cost-report.md | Власний |
