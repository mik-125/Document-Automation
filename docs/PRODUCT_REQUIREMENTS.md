# Brightline MVP product requirements

These requirements describe the product, not the current developer's uploaded
files. They must be considered when changing the application or reviewing a PR.

## Empty by default; local test data is not product content

- A fresh installation has no classes, students, uploaded files, report templates,
  completed samples, comments, scores, or generated reports. A Week 1 upload option
  is a UI convenience, not a seeded student record or uploaded reporting period.
- Users supply their own data. Developer and coworker uploads are local test
  material only. Never initialize an installation from that material.
- Keep the reporting capabilities in the application; do not remove them when
  clearing data or preparing a release. Do not hardcode current student identities,
  file paths, class names, or stored database IDs into production behavior.
- Version code, documentation, and clearly synthetic tests. Do not version local
  databases, uploaded files, generated student reports, credentials, tokens, or
  machine-specific settings. Preserve existing local uploads during Git operations.
- The Data Inbox reset requires typing `CLEAR` and removes local student records,
  reporting periods, scores, comments, import history, review items, generated
  reports, and exports across all weeks. It keeps classes, templates and mappings,
  completed samples, the Google connection, and existing Google Drive files.
- The full reset in Connections also clears classes, templates, and completed samples.

Brightline serves the app only over loopback. Public tunnels are unsupported.

## Two distinct report inputs for each class

- The original blank template is authoritative for layout, structure, section
  placement, design, and page artwork. A completed sample must not override it.
- Uploaded PDF reports require a published original with detectable homework,
  Weekly Test, and teacher comment panels, plus a completed sample with at least
  one readable section heading. Readiness and generation surface the same review
  reason when an input cannot be used.
- Completed samples explain what kind of content belongs in each section. Analyze
  section meanings, text location, fonts and sizes, graph type/location where
  supported by evidence, and variation across samples/pages for that class.
- Preserve the individual teacher's wording. Organize source passages into the
  appropriate sections without rewriting, inventing, losing, or duplicating them.
  Never copy a sample student's feedback, identity, or results into another report.
- PDF generation requires a Korean-capable font. Prefer the Mac system fonts
  when available and use bundled NanumGothic otherwise. Report missing font
  support in `/api/health` and before generating a PDF.
- Evaluate each class independently. An ESS example is not a universal template
  or routing convention. Different subjects can have different section semantics,
  fonts, layouts, graphs, and feedback styles.
- High-precision handling across different formats is a continuing quality goal.
  Current local, evidence-based rules are not general semantic understanding or
  OCR. Unclear mappings and unsupported layouts need review, not silent guessing.
  Validate new formats separately before claiming equivalent quality.
- Build class-specific section profiles from completed samples: recognized heading,
  corresponding blank-template region, content features, typical text length and
  fill, rendered body font and size, and graph evidence. These profiles are local
  statistical evidence, not reusable sample prose.
- Split incoming feedback at paragraph and numbered-question boundaries. Record one
  destination, confidence score, and matching signals for every passage. Show those
  decisions in review. Low-confidence routing blocks report generation.
- Multi-student comment PDFs may mark each student with a standalone name line,
  or with a score block (총점 and/or Q-score lines, optionally followed by
  "Overall Feedback") whose comment opens with `OOO 학생은`. Both formats can
  appear in one PDF. A new score block or a new paragraph introducing another
  student ends the preceding headed comment. A score block whose
  comment names no student, names more than one, or does not open with the
  name goes to manual review. A Sheet score wins; otherwise a score block's own
  `총점: X / Y` line is the Weekly Test score. Q scores are never summed.
- Comments keep their paragraph breaks, date lines, and original characters
  (superscripts/subscripts). A comment imported into an explicit section stays there.
- A week is identified by its week number (`Week N`, `WEEK N`, `N주차`). Dates are
  descriptive and may repeat across weeks; a label without a number falls back to
  matching by dates. One Sheet may hold several `WEEK N` blocks side by side (class,
  student, optional grade/school, dated homework marks, one Weekly Test % column; the
  class header may be blank). All blocks import in one all-or-nothing step, replacement
  is confirmed once and names the affected weeks, and the Week selector is ignored for
  such a Sheet. A block without a week heading or with a repeated number is an error.
- A report for week N is cumulative: it uses the class's numbered weeks 1..N. A week
  without an effective score for the student is omitted from the graph and the average.
- The upload window defaults to the highest saved week number and remembers an explicit
  week selection for the browser session. The chart subtitle rounds the student average
  to one decimal place, with ties rounded up and trailing `.0` omitted.
- Missing data never blocks an otherwise valid report. A week's roster is every
  student with Sheet data or any imported score/comment for that week; a rostered
  student needs only one piece of data. Missing parts are omitted or blank, never
  invented or replaced by generated summaries.

## Fitting and page rules

- Comment text starts at 10.5 points. Weekly Test feedback (product-owner approved)
  never goes below 10 points: it fills the space beside its graph, then the full
  width below, then continues on generated pages built from the original template
  page with the template's own 위클리 테스트 heading bar and a full-width box.
- An empty 선생님 코멘트 panel is hidden and the Weekly Test panel extends into it.
- Graphs: 과제이행도 shows the week's daily A/B/F marks (X/blank = gap), titled with
  the raw name and class and a `기간` line; 위클리 테스트 shows 학생점수, 평균, 최고점,
  최저점 for week 1 up to the chosen week, each point labelled `Week N`. Its subtitle
  is the range and the student's own average over the included weeks, for example
  `Week 1 ~ Week 4 · 평균 84%` (one week: `Week 2 · 평균 84%`), to one decimal with a
  trailing `.0` dropped. Unnumbered weeks keep date labels. No data means no graph.
- Display-only: 성명 drops a leading `(ON)`, the class line drops `[...]` tags, `___`
  in the 과제이행도 comment becomes the student's name, and characters the font cannot
  draw use a plain look-alike. Stored data is unchanged.
- Additional teacher-comment pages are allowed only when the last page's comment
  area is at least half occupied. Build them from an appropriate full-width feedback
  page in the blank template, relabel the continuing section, and compact sparse
  remainders into earlier pages. Never use a completed sample as page artwork.
- 과제이행도 text may shrink to fit its panel with a 7-point safety floor; if the page rules still cannot be met, request review rather than clip or
  silently discard text. Preserve readable fonts and inspect rendered output.
- Remove unused trailing blank-template pages from generated reports.
- A student with neither Weekly Test feedback nor a Weekly Test score for the chosen
  week uses this academy-requested assumption: the student missed the test. Use the
  notice below, omit the test graph, and fit the report on one page. A student with
  a score but no feedback is not a missed test: show the graph and average and leave
  the feedback area blank.

  > 학생은 이번 위클리 테스트를 응시하지 않았기에 정확한 이해도 판단이 어렵습니다. 위클리 테스트를 나중에 한 번 풀어보시는 것을 추천드립니다.

  This is an explicit output policy, not verified attendance. Do not overwrite
  stored scores or source comments with the assumption.

## Connection and release checks

- Remember private local Google OAuth configuration and a valid saved refresh token
  across restarts. Reuse the token automatically until the user disconnects or Google
  revokes it. If refresh fails, show exactly `Google connection expired. Reconnect.`
  and require a new connection. Configuration and tokens remain outside version control.
- The first start after the week-number change rebuilds the weeks table once. It
  writes `data/backups/brightline-before-week-number-<timestamp>.db` first and leaves
  the database unchanged if any row count differs afterwards.
- Before publishing changes, run the regression suite and the isolated empty-start
  test. Review the staged file list for uploads, secrets, and local configuration.
- Test layout changes using synthetic documents as well as authorized local
  examples; never commit the latter. Verify content conservation and pagination,
  and distinguish implemented behavior from future cross-format quality goals.
