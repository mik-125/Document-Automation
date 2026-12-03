# AGENTS.md

These instructions apply to the entire Brightline Reports repository. They condense the current `README.md` and `docs/PRODUCT_REQUIREMENTS.md` into one operating contract for coding agents.

## Authority and conflict handling

- Follow the user's latest explicit request first, then this file.
- Treat the product rules below as authoritative. The README, product requirements, implementation, and tests are expected to agree with them.
- If code, tests, or documentation contradict these rules, do not silently choose one or broaden the product. Report the exact conflict and ask which contract should change.
- A behavior change is incomplete until its code, tests, `README.md`, `docs/PRODUCT_REQUIREMENTS.md`, and this file agree. Ask permission before editing files outside the user's stated scope.

## How to work with the maintainer

- Act as a concise senior full-stack engineer. The maintainer is a beginner programmer, so explain consequential choices plainly and proactively flag security, privacy, data-loss, architecture, and maintainability risks.
- Before coding, state material assumptions. Ask a short question only when the missing answer would change the implementation.
- Deliver complete, production-ready code with imports and tests; do not leave pseudocode or placeholders unless requested.
- Do not modify files outside the requested scope. If more files are necessary, say: `Requires edits in: X, Y, Z. Proceed?`
- Preserve all unrelated working-tree changes. Never overwrite, revert, reformat, stage, or commit them.
- For debugging, do not guess. Collect the exact error, stack trace, relevant files, and reproduction steps, then trace the failing path.
- Keep changes simple and focused. Prefer existing platform features and dependencies over new packages or abstractions.
- In the maintainer's local Codex environment, prefix shell commands with `rtk` when it is available.

## Product definition

Brightline is a single-academy, local-first student-report generator. It:

- imports homework and Weekly Test scores from one Google Sheet through the official Sheets API;
- imports searchable PDFs containing 과제이행도, Weekly Test, and general comments;
- supports a shared 과제이행도 comment for a selected class and reporting period;
- uses either a reviewed, published mapping for an original PDF template or a tested Google Docs template;
- uses completed report samples only to understand class-specific content structure;
- exports individual student PDFs and class ZIP archives;
- stores application data locally in SQLite and ignored files.

The browser upload workflow does not accept CSV. Mapped CSV and the legacy Royal IB Assignment format remain backend/API capabilities. Supported external integrations are Google Sheets and Google Docs/Drive. Do not add scraping or unofficial integrations.

## Empty-state and private-data contract

- A fresh installation contains no classes, students, reporting periods, scores, comments, uploads, templates, samples, mappings, or reports. A Week 1 UI option is not seeded data.
- Never hardcode or commit real student identities, class names, database IDs, scores, comments, uploads, completed samples, generated reports, mappings, OAuth credentials, tokens, or machine-specific paths.
- Treat the repository-root `data/` directory and any `BRIGHTLINE_DATA_DIR` as private runtime state. Preserve existing contents during Git operations.
- Keep `data/`, `output/`, `tmp/`, `.env`, `.venv/`, `__pycache__/`, `*.pyc`, credential-like JSON, tokens, backups, and `.DS_Store` untracked.
- Use a temporary `BRIGHTLINE_DATA_DIR` for tests and experiments. Never aim reset, migration, or destructive test flows at the maintainer's real data directory.
- Clearing local Brightline data must not delete report Docs already created in Google Drive.
- The Data Inbox reset requires typed confirmation and clears students, reporting periods, scores, comments, imports, review items, local reports, and exports across all weeks. Preserve classes, template mappings, completed samples, and the Google connection. The full Connections reset also removes class setup.

## Required user workflow and readiness

1. Connect Google and import homework plus Weekly Test scores from one Google Sheet. This creates reporting periods, classes, and students. Blank reimported scores preserve existing scores; zero is a valid score. A Sheet may hold several `WEEK N` blocks side by side; all are imported in one all-or-nothing step and the Week selector is ignored for such a Sheet.
2. Add the 과제이행도 comment for the same class and period through a searchable individual PDF or a shared class comment. In a shared comment, a `___` placeholder is printed as the student's display name.
3. Import searchable Weekly Test comments, general comments, or both. Each PDF represents exactly one class. A Weekly Test or general PDF may go into a week that has no Sheet data yet (for example a new week from "+ Add week"). Unknown or ambiguous students must go to manual review.
4. Configure each class with either an original blank PDF whose mapping is reviewed and published plus a usable completed sample, or a Google Docs template containing all required placeholders.
5. Resolve unmatched comments, preview at least one report, then download individual reports or a class ZIP. Ready students may generate while classmates remain incomplete.

A week's roster is every student with Sheet data or any imported score/comment in that week. Missing data never blocks an otherwise valid report: a rostered student is ready when the class template is ready and the student has at least one of homework entries, a 과제이행도 comment, a Weekly Test comment, a general comment, or a Weekly Test score. Missing pieces are omitted or left blank, never invented or replaced by generated text.

Week identity: a week is identified by its week number (`Week N`, `WEEK N`, `N주차`); dates are descriptive and may repeat across weeks. A week whose label carries no number is matched by its dates. Never make a date range unique again, and never merge two numbered weeks because their dates match. Each `WEEK N` block is a contiguous column group (class, student, optional grade/school, dated homework marks, one Weekly Test % column); the class column may have a blank header. A block with no week heading, or a repeated week number, is an error rather than a guess.

Cumulative reports: a report for week N uses the class's numbered weeks 1..N. A week in which the student has no effective score is omitted from the graph and from the average, never drawn as zero.

The upload window defaults to the highest saved week number and remembers a week the user explicitly picks in the current browser session. The PDF chart subtitle rounds the average to one decimal place, with ties rounded up and trailing `.0` omitted.

Weekly Test score precedence: a Sheet score wins; otherwise a score PDF's own `총점: X / Y` line is used (percent = X / Y × 100). Q scores are never summed.

Multi-student comment PDFs identify each student by a standalone name line, or by a score block (총점/Q-score lines, optional `Overall Feedback`) whose comment opens with `OOO 학생은`. A PDF may use both formats. After a headed comment begins, a score block or a new paragraph introducing another student ends that comment. Score blocks with no name, several names, or a non-opening name go to manual review.

Student matching should use a stable Student ID. Without one, accept only an exact, unambiguous name within the class, optionally narrowed by school or grade. Never guess identity.

## Templates, samples, and report content

- The original blank PDF is the design authority for pages, artwork, structure, section positions, and confirmed mappings.
- A completed sample is class-specific content evidence only. It must never become a background or a source of another student's identity, scores, comments, or wording.
- Preserve each teacher's exact wording, characters (superscripts/subscripts such as O²⁻ and CaCO₃), paragraph breaks, date lines, and source-section boundaries. A comment imported into an explicit section stays in that section. Routing may organize intact passages but must not paraphrase, invent, lose, or duplicate content.
- Approved display-only transforms (stored data is never changed): the 성명 field drops a leading `(ON)`; the class line drops bracketed tags such as `[25FA]`; `___` in the 과제이행도 comment becomes the display name; a character the font cannot draw is drawn as its plain look-alike (`−` → `–`, `ₓ` → `x`).
- Evaluate every class and report format independently. Do not generalize headings, fonts, charts, routing, or layouts from one subject.
- This is searchable-PDF parsing and local evidence-based routing, not OCR or general semantic AI. Ambiguous or unsupported content requires review instead of guessing.
- Only a published PDF mapping drives report generation. Saving a draft does not activate it. Publishing is a local configuration action, not public transmission.
- An uploaded PDF can generate reports only when Brightline detects all three required panels on the original and finds at least one readable section heading in the class's completed samples. Show the same review reason in readiness and generation.
- Google Docs templates are an alternative to PDF templates. Required placeholders are `student_name`, `class_name`, `reporting_week`, `assignment_summary`, `weekly_test_summary`, and `teacher_comment`. Optional supported placeholders are `student_id`, `grade_or_year`, `school`, `assignment_percent`, and `weekly_test_score`. Placeholders inside drawings or images are unsupported.

## PDF fitting and pagination rules

- Never clip, truncate, silently discard, or duplicate source text. If the rules cannot be satisfied, return an actionable review error.
- Preserve Korean and English words, identifiers, decimals, numbered question blocks, paragraph order, and section ownership across line and page boundaries.
- Comment text starts at 10.5 points. 과제이행도 text may shrink to fit its panel (7-point floor).
- Weekly Test feedback (approved by the product owner) never shrinks below 10 points. It fills the space beside the Weekly Test graph, then the full width below it, then continues on generated pages built from the original template page: page background kept, content area cleared, the template's own 위클리 테스트 heading bar, and a full-width bordered box.
- When a student has no general (선생님 코멘트) comment, that panel is hidden and the Weekly Test panel extends into its space.
- Graphs come from data, not sample detection: 과제이행도 shows daily A/B/F status (X/blank = gap) for the week, titled `(ON)Name (과제 - class)` with `기간`; 위클리 테스트 shows 학생점수, 평균, 최고점, 최저점 percentages per week (class figures computed from all scored students), titled `(ON)Name (WT - class)`; numbered weeks are labelled `Week N` and the subtitle reads `Week 1 ~ Week 4 · 평균 84%` (one week: `Week 2 · 평균 84%`), where 평균 is the student's own mean over the included weeks, to one decimal with a trailing `.0` dropped. Unnumbered weeks keep date labels and a `기간` subtitle. No data means no graph.
- Additional teacher-comment pages are allowed only when the final comment panel is at least half occupied. Compact sparse remainders into earlier panels.
- Teacher overflow pages must derive from an appropriate original full-width feedback page, relabeled for the overflowing section. If unavailable, repeat the original section panel. Never derive layout or artwork from a completed sample.
- Omit unused trailing original pages. Preserve the original backgrounds and stored mapping.
- After any PDF change, verify extracted text and rendered pages for content conservation, duplicates, clipping, readable fonts, charts, identity fields, page order, pagination, and continuation headings.
- Use synthetic PDFs in committed tests. Authorized local examples may be used for private verification but must never be committed.

## Missing Weekly Test feedback policy

For a ready, published PDF template whose completed-sample analysis reliably identifies a Weekly Test section, a student with neither Weekly Test feedback nor an effective Weekly Test score for the chosen week is treated, as an academy-requested output assumption, as having missed the test. A stored score without feedback is not a missed test: the graph and average are shown and the feedback area stays blank.

- Replace the Weekly Test narrative with: `학생은 이번 위클리 테스트를 응시하지 않았기에 정확한 이해도 판단이 어렵습니다. 위클리 테스트를 나중에 한 번 풀어보시는 것을 추천드립니다.`
- Suppress the Weekly Test graph and fit the report on one page.
- Do not alter stored scores, source comments, or claim verified attendance.
- Decide the notice in `backend/server.py` (`missing_test_assumption`). Readiness and the PDF renderer use that decision.
- This exception does not apply to Google Docs or PDF templates without the required sample evidence.

## Architecture map

- `server.py`: repository-root launcher calling `backend.server.run()`.
- `backend/server.py`: HTTP routes, validation, local authentication, state assembly, imports, report generation, and downloads.
- `backend/database.py`: SQLite schema, migrations, transactions, provenance, readiness, and reset behavior.
- `backend/integrations.py`: tabular mapping and Google Sheets, Docs, Drive, and OAuth.
- `backend/sheet_weeks.py`: splits a Sheet into its `WEEK N` column blocks; each block then goes through the single-week import.
- `backend/report_engine.py`: CSV/PDF parsing, template inspection, mapped PDF generation, and report validation.
- `backend/adaptive_reports.py`: sample-aware fitting and pagination.
- `backend/template_mapping.py`: PDF mapping schema and validation.
- `backend/sample_content.py`, `comment_sections.py`, and `pdf_content.py`: evidence extraction and comment routing.
- `backend/report_charts.py` and `weekly_report.py`: charts and fallback report rendering.
- `frontend/index.html`, `styles.css`, and `app.js`: dependency-free browser UI with no build step.
- `tests/`: Python `unittest` backend and frontend-contract tests.
- `assets/royal-ib-report-template.pdf`: legacy two-page fillable asset without the labeled panels required for report generation.
- `assets/fonts/`: bundled NanumGothic and its SIL Open Font License. Report fonts must support Hangul. A missing Korean font blocks PDF generation and is reported by `/api/health`.

## Implementation and security rules

- Keep backend persistence, API payloads, frontend state, and regression tests synchronized when a contract changes.
- The one-time week-number upgrade (`Database._migrate_period_week_numbers`) writes `data/backups/brightline-before-week-number-<timestamp>.db` first and rolls back unless every row count is unchanged. Test it only against temporary databases.
- Use database methods and explicit transactions for multi-step writes. Preserve foreign keys, WAL mode, import provenance, class/period scoping, and rollback on failure.
- Validate content type, payload shape, numeric ranges, base64 data, file size/type, filenames, ownership, and replacement confirmation before writing.
- Scope every comment import and shared comment to its selected class, period, and section.
- Serve only the explicit frontend allowlist and controlled report downloads. Never expose arbitrary filesystem paths.
- Escape every untrusted value rendered through `innerHTML`; prefer `textContent` for plain text.
- Preserve accessible labels, centralized modal scroll locking, bounded progressive previews, loading guards, and contained table scrolling.
- The server accepts only loopback addresses. Preserve allowed-host, same-origin, cross-site, and bind restrictions. Public tunnels are unsupported.
- Optional Basic authentication is an extra localhost layer, not a replacement for HTTPS or authorization.
- Never log or return OAuth codes, client secrets, refresh tokens, authorization headers, credential responses, student comments, or report contents.
- Store OAuth configuration and tokens only in ignored local files with restrictive permissions. Reject service-account JSON as an OAuth web client.
- Preserve the existing least-privilege Google scopes. Reuse a valid saved refresh token across restarts until the user disconnects or Google revokes access; an invalid token must produce the documented reconnect message without exposing credential details.
- Disconnecting Google deletes the local token but must not delete generated Drive files.
- Never weaken authentication, authorization, input validation, or permission boundaries to satisfy a test.

## Run and verify

Run from the repository root:

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python server.py
```

Open `http://127.0.0.1:8000`. The OAuth redirect URI is `http://127.0.0.1:8000/api/google/oauth/callback`.

For every code change, run the smallest relevant test module while iterating, then the baseline checks:

```sh
.venv/bin/python -m unittest discover -v
.venv/bin/python -m unittest tests.test_empty_start -v
node --check frontend/app.js
git diff --check
```

For UI or end-to-end work, start the real server and verify both `/` and `/api/state`, then exercise the affected browser workflow. For report changes, generate and inspect the longest realistic synthetic or authorized local case. Unit tests do not replace rendered-PDF inspection, browser verification, or live Google verification.

Live Google checks require the maintainer's private OAuth client, authorized test account, source Sheet, and template Doc. Automated tests must not require network access or real credentials.

## Git and release discipline

- Before committing, inspect the complete diff and staged file list. Stage only the requested, reviewed files.
- Never commit private runtime data, uploads, reports, credentials, tokens, machine paths, backups, or unrelated changes.
- Do not commit, push, publish a mapping, migrate/reset real data, or start public sharing unless the user explicitly requests it.
- Before pushing, fetch and confirm the intended branch and remote. After pushing, verify the remote branch SHA.
- Report verification precisely: distinguish tests, syntax checks, server checks, browser checks, rendered-PDF checks, and live Google checks.
