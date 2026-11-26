# Yaskawa MOTOMAN DX200 manuals — text index

Text taken from the PDFs in the user's Google Drive folder
https://drive.google.com/drive/folders/1Gx20iSD4fll2513ny4RcMn4WV6GUm-Vw (added 2026-11-26).
Search with `grep -n -i "<term>" manuals/*`.

| File | Manual no. | Content | Coverage |
|---|---|---|---|
| `Dx200_option_instruction.txt` | RE-CKI-A464 | DX200 Options – INFORM language (job instructions: MOVJ/MOVL, IF/JUMP/CALL, variables, system vars $B/$I/$D…) | Full (372 pages) |
| `Dx_200Controller.txt` | HW1482743 | DX200 Instructions supplement – controller specification list (Japan/Asia) | Full (48 pages) |
| `HW1482326_7.txt` | HW1482326 | MOTOMAN-MH180 Instructions (manipulator specs, installation, wiring, maintenance/inspection, grease) | Full (93 pages) |
| `HW1483745_2.txt` | HW1483745 | Supplement: grease filling & applying seal (MS165, MH180, MS210 etc.); grease amounts per axis | Full |
| `HW1484036_0.txt` | HW1484036 | DX100/DX200 hazardous substances table (China RoHS) | Full |
| `Instruction.txt` | HW1482015 | DX200 Options – CC-Link communications (Mitsubishi Q80BD-J61BT11N) | Full (49 pages) |
| `Note_for_safe_operation.txt` (+ `.drive-text.md` with Japanese) | R-AN-A307 | DX200 Notes for safe operation | Full |
| `Maintenance.PARTIAL.md` | RE-CHO-A113 | DX200 Maintenance Manual Vol. 1 | **Partial: ch. 1–5 only** (config, security, inspections, replacing parts). Ch. 6–13 (post-replacement ops, system diagnosis, alarms, errors, job restore, LEDs, program upload, troubleshooting) NOT captured — PDF is over the 10 MB connector limit. |
| `RE-CKI-A465_6.PARTIAL.md` | RE-CKI-A465 | DX200 Options – Concurrent I/O (ladder, I/O signals) | **Partial: ch. 1–4 only** (concurrent I/O, signal classification/config, specific I/O signals). Ch. 5–15 NOT captured — PDF over 10 MB. |

To complete the two partial manuals: split each PDF into parts under 10 MB (or upload them
into the repo directly) and re-run text extraction with `pdftotext -layout`.
