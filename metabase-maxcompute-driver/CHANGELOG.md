# Changelog

All notable changes to the MaxCompute Metabase Driver are recorded here.

## [Unreleased]

- Fifth pass of the range-sweep coverage check, and the in-window minor moved for
  the first time: Metabase `0.63.23` shipped 2026-12-15T03:17:59Z, so `0.63.22` is
  no longer the newest patch of the window's current minor. Read 22:13 +08:00 two
  ways (300-release enumeration window 2024-11-11T17:13:51Z..2026-12-15T03:18:59Z,
  plus the repo's own `releases/latest` = `v0.65.10`, 2026-12-15T03:17:34Z), so the
  conclusion does not rest on my filtering alone. Re-run on the same published
  artifact bytes (`b3beee5a...`, verified with `sha256sum` before the run): plugin
  load pass 22:26:58 -> 22:27:17 +08:00 on image digest `78d463fa...`, and the real
  data path (driver registered, database created HTTP 200, native `SELECT 1` =
  `[1]`, database deleted) pass 22:29:11 -> 22:34:09 +08:00. What is *not* claimed
  for 0.63.23: full schema sync and the per-table MBQL counts - those were measured
  on 0.63.22 and this round's harness does not attempt them, so those cells keep
  their own dates. Out of window 0.64 is `0.64.12`, 0.65 `0.65.10`, 0.58 `0.58.46`;
  no boundary and no `max_exclusive` change. The 12-01 entry's "unchanged,
  including the in-window 0.63.22" was true at its read time and is one patch
  behind now; it is left as written. This is also the first time the in-window
  re-verification obligation actually caught something: the present-tense coverage
  claim goes stale without anyone editing the file, which is exactly what the
  pending window decision would narrow.
  One more present-tense label went stale the same way and is corrected here rather
  than left to rot: the 0.58 row carried `current-latest-patch-of-0.58-minor` from
  the 12-01 pass, while the release list (read 22:53 +08:00, full `--paginate`
  enumeration of 878 releases plus a direct read of each tag) shows `v0.58.44`
  (2026-12-04), `v0.58.45` (2026-12-08) and `v0.58.46` (2026-12-15) after it. The
  row is **not** re-pulled - 0.58 is outside the window proposed for 0.1.1 and the
  rule above says such rows keep their `tested_at`. Only the label changed, to
  `latest-patch-of-0.58-minor-as-of-2026-12-01`, so the file stops asserting a
  currency it no longer has.

- Fourth pass of the range-sweep coverage check, and the refresh rule for those rows
  changed. 0.58 had moved again, to 0.58.43 (published 2026-11-29T21:21:52Z): the
  cell was re-run on the same published bytes - rc=0, image digest `cdf4e9ac...`,
  started 14:28:45 finished 14:29:42 +08:00 on 2026-12-01 - and 0.58.42 is marked
  superseded. Twelve minors including the in-window 0.63.22 are unchanged (thirteen
  are tracked and one moved; an earlier version of this line said eleven); out of
  window 0.64 is 0.64.9 and 0.65 is 0.65.7, noted only, no boundary change. The
  drift is now measured two ways (the 300-release enumeration plus the repository's
  own `releases/latest` summary, `v0.65.7` / 2026-11-29T21:22:19Z, same instant).
  Two things besides the number: the 11-21 entry's list of that minor's shipped
  patches is marked dated (the release list now also holds `v0.58.43`; `v0.58.36`
  and `v0.58.41` are still absent), and from this pass only the **in-window** minor
  is re-verified each look - out-of-window rows keep their `tested_at` and are
  re-pulled only if the wide pre-policy range survives the pending window decision.
  That is a scope statement about what the matrix promises, not a claim that no
  newer patch exists: 0.58.43 is the counter-example, recorded because measured.

- Third pass of that coverage claim; one minor had moved again: 0.58.42, published
  2026-11-18T20:10:18Z, load-smoked on the same published bytes (digest
  `7d1c8ca1...`, pass, started 23:41:11 finished 23:44:07 +08:00 on 2026-11-21) and
  the 0.58.40 entry is marked superseded. The other twelve minors were compared,
  not assumed, and are unchanged, including the in-window 0.63.22. Out of window
  0.64 went to 0.64.8 and 0.65 to 0.65.6 - noted only, no boundary change.
  Two corrections to my own records, kept visible rather than quietly rewritten:
  the 2026-11-15 entry said "0.58.36-0.58.40 shipped 2026-10-27 and 2026-11-13",
  but the release list has no v0.58.36 and no v0.58.41 (both are source tags only),
  so that minor shipped .35, .37, .38, .39, .40 and .42; and "this image resolves"
  rests on the pull each cell performs, not on registry queries, because
  `docker manifest inspect` fails for every tag tried from this host, including
  tags already pulled.

- Re-check the range sweep's "latest published patch of every minor" claim against
  upstream and refresh the one row that had drifted: 0.58.36-0.58.40 shipped
  2026-10-27 and 2026-11-13, so 0.58.40 is now load-smoked on the same published
  bytes (image digest `adc6b30f...`, pass, 2026-11-15). The other twelve minors
  were compared rather than assumed - each is still at its swept patch, including
  the in-window 0.63.22. Out-of-window rows stay observations, not commitments;
  `max_exclusive` and every boundary are untouched.
  (Kept as written; the entry above corrects two things in it: that minor has moved
  again, to 0.58.42, and the ".36/.41" numbers in the range sentence are source
  tags rather than published releases.)

- Decide the MBQL cell from the gate itself and correct two claims inside my own
  2026-11-11 retraction. The cell does not fail because of the asynchronous `202`
  response - that body is terminal and readable on 0.51.14, 0.63.22 and 0.64.4;
  what breaks the shipped cell is `curl -fsS` inside a command substitution under
  `set -euo pipefail` (`scripts/run-real-e2e.sh:3`, `:310-337`) stopping at the
  first HTTP 400, plus a success test that requires exactly one row (line 330).
  And the second non-answering table holds a Long value below -2^63
  (`InvalidData: Bigint out of range`, HTTP 500), not a column-statistics error.
  With the cell fixed: 0.63.22 **pass** (16 of 18 answered - 11 with rows, 5
  completed empty, 2 housekeeping errors), 0.51.14 control pass, 0.64.4 **fail**
  (18 of 18 `ODPS-0130071`, the defect whose fix is under review). The
  2026-11-08 row keeps `mbql_query: not_determined` - the same enum as the driver's
  build repository - is marked superseded, and stays as what actually ran;
  `scripts/run-real-e2e.sh` in this directory still has the unfixed cell, so
  re-running it reproduces that no-verdict row.

- Retract my own 2026-11-08 MBQL claim. The released 0.1.1 JAR answers MBQL on
  16 of 18 synced tables of a project without the schema model when run on
  Metabase 0.63.22; the hard failure (`ODPS-0130071`, every question) begins at
  Metabase 0.64, outside the declared window. The earlier `fail` came from the
  repository gate aborting its candidate loop at the first HTTP 400 under
  `set -euo pipefail`, plus a success check that cannot read the asynchronous
  `202` response - a gate limitation, not a driver verdict, and the gate is now
  documented as not usable as the MBQL oracle. (Kept as written; the second blame
  in this sentence is itself corrected by the entry above - the 202 body is
  terminal and readable.)

- Record the full acceptance gate on the released 0.1.1 JAR against Metabase
  0.63.22, on a project without the schema model: plugin load, database
  creation, native `SELECT 1` and full schema sync (18 tables / 42 fields)
  pass, while MBQL returns HTTP 400. A measured failure moves out of
  `not_verified` into a new `known_failures` entry, and `not_verified` is
  narrowed to the two things still without any reading: sync at
  large-project scale, and MBQL on a schema-enabled project. Includes a
  0.51.14 control row, reported without interpretation.
- Fix a duplicated `full_schema_sync_e2e` entry in `not_verified` left by the
  2026-11-01 evidence update.

- Record the 0.1.1 range evidence on the published JAR: plugin load on the
  latest patch of every minor 0.51-0.63 (13/13), and on Metabase 0.63.19 the
  in-window data-path cells driver registration, real database creation and
  native `SELECT 1`. `0.64.0-beta` loads with an identical dependency surface
  to 0.63.19 and is recorded as a boundary candidate excluded from the window,
  not as a reason to raise the upper bound. Full schema sync and MBQL remain
  unrecorded, so 0.1.1 stays verification-pending.
- Re-check the window after upstream moved: the in-window anchor is now 0.63.22
  (0.63.20/0.63.21/0.63.22 shipped 10-19 and 10-27), re-run on the same published
  bytes for plugin load, database creation and native `SELECT 1`. The
  `0.64.0-beta` boundary row's stated reason was written when 0.64 had no stable
  release; 0.64 went GA on 2026-10-07 (0.64.4 on 2026-10-30), so that row is now
  labelled a historical reading and the 0.64.x window is left to its own
  verification line. The declared upper bound is unchanged.
- Correct the 0.1.1 compatibility status to verification-pending. Keep the
  artifact-specific ARRAY observations, but require full schema sync, native
  SELECT 1 and MBQL evidence before declaring the target window supported.

- Declare the supported scope as the current Metabase stable minor, in
  `compatibility.yaml` and `README.md`. Metabase minors that are no longer
  current are outside the window and fixes are not backported to them; the
  per-version observations for 0.1.1 are recorded in
  `docs/e2e/v0.1.1-metabase-supported-window.md`.
- Move the build baseline and the CI pin inside the supported window. The
  published 0.1.1 JAR is still compiled against 0.51.14, and the runtime
  fallback that resolves pre-0.56 Metabase driver APIs becomes dead code once
  the baseline moves.

## [0.1.1] - 2026-09-22

- Upgrade the bundled ODPS JDBC from 3.10.11 to 3.10.14.
- Append `legacyArrayGetObject=false` to the JDBC URL so ARRAY columns are
  returned as `java.sql.Array` from `ResultSet.getObject()`, matching the
  declared `Types.ARRAY` mapping Metabase relies on; the previous
  `ClassCastException` on ARRAY columns (and the `TO_JSON` workaround) is no
  longer needed on this artifact inside the supported Metabase window, which is
  `>=0.63.0, <0.64.0`. Outside that window the unwrapped ARRAY read is not
  guaranteed: on 0.51.x the value reaches the UI as an unrendered object
  reference. Requires ODPS JDBC >= 3.10.14 bundled.

## [0.1.0] - 2026-07-29

- Add compatibility with the Metabase 0.63 driver APIs.
- Pin the verified Metabase baseline to 0.63.1.12.
- Upgrade ODPS JDBC from 3.6.0 to 3.10.11 and bundle it in the driver JAR.
- Use the Metabase driver API for secret values and settings access.
- Migrate query processor extension points for float types, inline values, and
  field-filter dispatch.
- Remove the external JDBC class dependency declaration because the JDBC driver
  is packaged inside the plugin.
- Add a versioned compatibility matrix, reproducible build, checksum, SBOM,
  real MaxCompute E2E gate, and a reproducible release pipeline.
