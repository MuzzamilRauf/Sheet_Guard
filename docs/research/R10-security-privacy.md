# R10: Security and privacy

**Owner:** Muhammad Muzzamil Rauf · **Date:** 2026-12-30 · **Status:** Done

## Question
What can go wrong when strangers upload Excel files to SheetGuard, and how do we protect the server, the users and their data? This note covers four areas:
- **upload risks:** zip bombs, XML bombs, macros, very large files, external links
- **what leaves our servers:** what is sent to Groq and Langfuse
- **data retention:** how long we keep files, and how a user deletes their data
- **login basics:** password hashing and token lifetime

## Why it matters
Users upload financial models: often confidential company numbers. One bad file must not crash the server or read another user's data. Users must also know exactly what we keep and what we send to outside services. The free host has only 512 MB and 0.1 CPU (R9), so even a small "bomb" file could take the whole service down.

## Findings

### 1. What the services do with data (documentation)
| Service | What it keeps | What it means for us |
|---|---|---|
| **Groq** | By default it does not keep prompts, **except logs for up to 30 days** for troubleshooting and abuse checks (stored in Google Cloud, US). **Zero Data Retention (ZDR)** can be turned on in the console under Data Controls; it disables batch and fine-tuning, which we don't use. | Turn ZDR on. Send only the snippets each finding needs (R7 context packing), never the whole file. |
| **Langfuse (Hobby)** | The UI shows the last 30 days, but **traces are not deleted automatically**. Masking (`mask`) runs in the SDK, before data leaves our server. | Send only metadata: node timings, token counts, model, finding counts. No formulas, values or labels. |
| **openpyxl** | Not protected against XML bombs unless **`defusedxml`** is installed (then used automatically). Zip bombs are not checked. | Install `defusedxml`, and check the zip before opening it. |
| **OWASP: passwords** | Argon2id, at least **19 MiB memory, 2 iterations, 1 thread** (or 46 MiB, 1, 1). bcrypt only for old systems. | Use Argon2id with the 19 MiB setting. |
| **OWASP: tokens** | Do not keep tokens in `localStorage`/`sessionStorage`. Use **HttpOnly, Secure** cookies, short-lived access tokens and rotating refresh tokens. OWASP gives no fixed lifetime. | HttpOnly cookies; lifetimes are our choice (see Decision). |
| **OWASP: CSV / formula injection** | Text that starts with `=`, `+`, `-`, `@`, tab or CR can run as a formula when opened in Excel. | Write all text into our reports as text. |

### 2. Test: what happens when each attack file is opened?
Script: `scratch/r10/upload_test.py` (git-ignored). It builds 17 small attack files, then opens each one with openpyxl 3.1.5 on Python 3.14.4, **with and without `defusedxml`**. Each open runs in a separate process with a **2 GB memory cap and a 120 s timeout**.

| Attack file | File size | Without defusedxml | With defusedxml |
|---|---|---|---|
| XML bomb, "billion laughs" (3 GB if expanded) | 2 KB | Refused: Python 3.14's XML parser stops it | Refused |
| XML bomb, quadratic blowup (5 GB if expanded) | 2 KB | Refused (same protection) | Refused |
| **Cell bomb** (4 million cells) | 9 MB | **Opened: 1,489 MB memory, 31 s** | Same |
| **Whitespace bomb** (1 GB of spaces in a sheet) | 1 MB | **Opened: 1,087 MB memory, 7 s** | Same |
| Zip header lies about the size | 1 MB | Refused (CRC check) | Refused |
| Hidden 1 GB part that nothing reads | 1 MB | Opened, no harm (46 MB) | Same |
| Macros (`.xlsm`, and disguised as `.xlsx`) | 6 KB | Opened; macros are **never run** | Same |
| Text file or old `.xls` renamed to `.xlsx` | < 5 KB | Refused (not a zip) | Refused |
| Zip-slip name `../../etc/evil.txt`, 20,000 parts | – | Opened, no harm (we never unzip to disk) | Same |

- **Python 3.14 already blocks XML bombs**, even without `defusedxml`. We still install `defusedxml` as a second layer, in case of an older Python or a different parser.
- **The real danger is size:** small files that unpack into huge sheets. A 9 MB upload used 1.5 GB of memory, three times Render's 512 MB.

### 3. Test: does anything read the file an external link points to?
A workbook can link to another file (`=[1]Sheet1!A1`). We created a "secret" file on the test machine and uploaded workbooks that link to it, by absolute path and by relative path.

| Library | Result |
|---|---|
| openpyxl | Reads only the link's address and its saved value. Opens no other file. |
| **`formulas`** | **Opens the linked file from the server's disk and uses its values.** The relative link read the secret (777 × 2 = **1,554**). The absolute link also tried to open the file, and failed only because the path was garbled. |

- **This is a real security hole.** Without a fix, a user could read another user's workbook on the server, or any `.xlsx` file the process can reach. It also gives **wrong numbers**, because Excel itself uses the saved values unless the user updates the links.
- It also affects normal users: **10 of our 174 real workbooks** have external links (Enron and EUSES files), with paths like `../../../C:/WINNT/Profiles/...`.

### 4. Test: the fixes
**Fix A: neutralise external links before recalculation.** Copy the upload into its own empty folder. Build a small stand-in workbook from the values Excel saved for each link, and point every link at it.

| | Before the fix | After the fix |
|---|---|---|
| Attack samples (absolute and relative link) | Read the secret / tried to | **A1 = 2** (Excel's saved value × 2); **no file opened outside the folder** |
| 4 real linked workbooks that `formulas` can load: formula cells matching Excel | **1,164 / 1,777** (the rest became `#REF!`) | **1,775 / 1,777** |

- The 2 cells left are not caused by links:
  - `03.xlsx`: 0 vs 0.0000000028, a floating-point difference that R4's tolerance (1e-6) counts as equal
  - `23.xlsx`: `CELL("filename")`, which R4 already excludes because it changes on every run
- Some saved sheet names contain characters a real sheet cannot have (`*`). These were replaced with `_`, so links to those sheets stay unresolved (20 sheets in `03.xlsx`, 2 in each fiscal file). It didn't change the match in `03.xlsx`.
- Limit of this test: the file-open log watched only `.xlsx`/`.xlsm` files, so it can't show whether the engine tried to open the old `.xls` targets before the fix.

**Fix B: a cheap upload check (`check_upload`)** that reads only the zip headers and the first 4 KB of each XML part, before any parser runs.

| Check | Limit tested | Real workbooks (174) |
|---|---|---|
| Extension | `.xlsx` or `.xlsm` | all pass |
| File type | starts with the zip signature; old `.xls` and password-protected files (OLE format) refused with a clear message | all pass |
| Upload size | 25 MB | largest 393 KB |
| Parts in the zip | 2,000 | largest 146 |
| Total unpacked size | 30 MB (first run: 250 MB) | largest **3.1 MB**, median 0.2 MB |
| Compression ratio per part over 1 MB | 150 : 1 | largest 36 : 1 |
| Part names | no `..`, absolute paths, `:` or duplicates | all pass |
| XML parts | no `<!DOCTYPE` / `<!ENTITY` | all pass |
| Macros | `.xlsx` with macro parts refused; `.xlsm` accepted and noted | 0 with macros |
| External links | listed for the report | 10 have links |

- Result: **every attack was rejected, and all 174 real workbooks were accepted**. Each check took 0.1–2 ms (130 ms for the 20,000-part file).
- With the 250 MB limit, the cell bomb got through. The 30 MB limit stops it.
- **30 MB is still too much for recalculation.** The largest file it allows (a 900k-cell sheet) loaded in openpyxl in 9 s with 370 MB, but **`formulas` ran past 300 s and was killed**. R4 already found the real LBO needs about 320 MB and about 6 minutes to load on Render.

### 5. Test: other results
- **`formulas` can't load 6 of the 10 linked workbooks at all**, before or after the fix. This is unrelated to links. It can't parse:
  - a range that ends with a name: `=Deals!$C$2:EndofDPoint` (1 file)
  - 3D references across sheets: `=SUM('1003:1856'!D6)` (5 files)

  This adds to R4: some real workbooks can't be recalculated. Detection (R3) uses openpyxl, not `formulas`, so it still works on them.
- **Macros:** after openpyxl opens and saves an `.xlsm`, the macro part and the macro content type are gone.
- **Formula injection in our reports:** writing the text `=HYPERLINK(...)` or `=1+1` with openpyxl creates a **formula**. Forcing the cell type to text (`data_type = "s"`) or adding a leading `'` keeps it as text. Text starting with `+`, `-` or `@` stays text in openpyxl, but would run in a CSV file.
- **Argon2id speed** (laptop, 4 CPUs, one hash at a time):

  | Setting | Hash | Verify |
  |---|---|---|
  | OWASP 19 MiB, t=2, p=1 | 38.5 ms | 37.2 ms |
  | OWASP 46 MiB, t=1, p=1 | 84.3 ms | 84.9 ms |
  | argon2-cffi default, 64 MiB, t=3, p=4 | 106.6 ms | 104.7 ms |

  On Render's 0.1 CPU, the 19 MiB setting should take roughly 0.4 s per login. That is acceptable, and it uses the least memory.

## Decision

1. **Upload rules (checked in the API before any parser runs):**

   | Rule | Value |
   |---|---|
   | File types | `.xlsx` and `.xlsm` only, checked by content as well as by name |
   | Refused, with a clear message | old `.xls`, password-protected files, `.xlsx` that hides macros, anything that isn't a valid workbook |
   | Upload size | **25 MB**. The API stops reading at the limit, so it never stores a larger body. |
   | Unpacked size | **10 MB** (3× the largest real file, 3.1 MB). We can raise it later if real users need more. |
   | Parts / compression ratio | **2,000 parts; 150 : 1** per part over 1 MB |
   | XML | no DTD or entities; `defusedxml` installed |
   | Part names | refused if they contain `..`, an absolute path, `:` or a duplicate; **we never unzip to disk** |
   | File name | used only for display, and escaped. Files are stored under a random ID (`file_key`), never under the user's file name. |

2. **External links:** before recalculation, **neutralise every link** as in Fix A: the upload's own empty folder, stand-in workbooks built from Excel's saved values, no paths from the file. The report lists each link and says "values as saved in the file, not refreshed".
3. **Isolation for heavy work:** parsing and recalculation run in a **separate worker process** with a memory cap and a time limit. If the process runs out of time or memory, or `formulas` can't load the file (3D references, names inside ranges), the audit continues:
   - **every finding is still reported**, with impact **"not measured"** and the reason (as in R5)
   - detection, the LLM judge and fixes still run

   No finding is ever dropped. The exact caps are set in Phase 2 from R4's timings: about 450 MB, and about 2× the LBO's Render load time. On the free tier, **one audit runs at a time** (queue the rest), because one LBO already uses about 320 MB.
4. **Macros:** never executed (no library we use can run them). A `.xlsm` is accepted, and the report says "macros were not checked". The corrected workbook keeps the user's file as it was, macros included; our own writer changes only the fixed cells (R4 decision 5).
5. **Reports:** every piece of text we write into an Excel or CSV report (cell labels, LLM explanations) is written **as text**: forced text type in Excel, and a leading `'` in CSV for `= + - @ tab CR`. On the web, React's default escaping; never `dangerouslySetInnerHTML` with workbook or LLM text.
6. **What leaves our servers:**
   - **Groq:** turn on **Zero Data Retention** before launch. Send only the per-finding snippets from R7 (the cell, its formula, neighbour formulas, labels, a few values), never the whole workbook.
   - **Langfuse:** metadata only (timings, token counts, model, number of findings, errors). Workbook content is masked in the SDK before sending. Langfuse Hobby never deletes automatically, so no confidential data goes there.
7. **Retention and deletion:**

   | Data | Kept for |
   |---|---|
   | Uploaded file and corrected file (R2) | **7 days** after the audit, by an R2 lifecycle rule; the user can delete them earlier |
   | LangGraph checkpoints (Neon) | deleted as soon as the report is ready (R8) |
   | Findings and report | until the user deletes the audit or their account |
   | Langfuse traces | metadata only, so nothing confidential |
   | Groq | nothing kept (ZDR) |

   **"Delete my data"** removes the user's files from R2 and their audits, findings and checkpoints from Postgres in one action. Neon keeps a short restore history, so we check its length in Phase 2 and state it in the privacy note.
8. **Login:**
   - passwords hashed with **Argon2id, 19 MiB, t=2, p=1** (argon2-cffi)
   - **access token 15 minutes**; **refresh token 7 days**, rotated on every use and revocable
   - tokens kept only in **HttpOnly, Secure, SameSite=Lax cookies**, never in browser storage
   - rate-limit login attempts
   - These lifetimes are our choice; OWASP gives no fixed number. The auth library is chosen in Phase 2.
9. **Privacy note for users** (shown at upload, and on a Privacy page):
   > Your workbook is stored privately and deleted automatically 7 days after your audit; you can delete it at any time. SheetGuard never runs macros and never opens files your workbook links to. To explain findings, small parts of your workbook (a few cells, their formulas and labels) are sent to our AI provider, Groq, which does not keep them. We do not use your data to train AI models, and we do not share it. Your audit results stay in your account until you delete them.

10. **Open items:**
    - Before launch, check Groq's training terms (we found no clear statement) and confirm ZDR in the console.
    - In Phase 2, check how long Neon's restore history keeps deleted rows.
    - In Phase 2, set the worker's memory and time caps on a Render-like setup (R4's `run_render_sim.sh`).
    - Add to R4: `formulas` can't load 3D references or names inside ranges (6 of the 10 linked files).
    - In Phase 3, move `check_upload` and the link neutraliser into the backend, with the attack files as tests.

## Sources
- [Groq: Your data (retention and Zero Data Retention)](https://console.groq.com/docs/your-data)
- [openpyxl documentation: security note on defusedxml](https://openpyxl.readthedocs.io/en/stable/)
- [Python documentation: XML vulnerabilities](https://docs.python.org/3/library/xml.html#xml-vulnerabilities)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [OWASP JSON Web Token Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [OWASP CSV Injection](https://owasp.org/www-community/attacks/CSV_Injection)
- [Langfuse: data retention](https://langfuse.com/docs/administration/data-retention) and [masking](https://langfuse.com/docs/observability/features/masking)
- R4 (engine, Render timings), R5 (impact "not measured"), R7 (context packing), R8 (checkpoints), R9 (free tiers): [research notes](README.md)
