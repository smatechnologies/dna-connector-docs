# Sources

The source repository these docs are written from, and the releases they have been checked
against. The Classic docs refresh in smatechnologies/landing-page (`automation/run-refresh.sh`)
reads this file, and the refresh (`automation/refresh-prompt.md` there) writes it. Nothing here is
published: the site mirrors `docs/`, `static/` and `sidebars.js` only.

## Source repository

- **Product:** Fiserv DNA Connector
- **Repo:** https://github.com/Continuous-GHE/DNA (private)
- **Integration branch:** `develop`. Code there is not documented until a release contains it.
- **A release is** a tag matching `^[0-9]+\.[0-9]+\.[0-9]+(\.[0-9]+)?$`.
- **Clone:** the automation's own, at `~/src/classic-sources/DNA` unless `REFRESH_SOURCE`
  says otherwise. Cloned without a checkout and never written to. Never a developer's working clone.

## Release ledger

Every release listed here has been handled: documented by the refresh, or already covered by the
docs when the automation was installed. A release in the source that is **not** listed is a new
release, and the next run documents it. The refresh adds each version it documents, newest first.
**Never remove one**: the run would document that release again.

<!-- release-ledger:start -->
26.0.1
26.0.0
21.3.0
21.2.3
21.2.2
21.2.0
21.1.2
21.1.0.1
20.0.0.5
20.0.0.4
<!-- release-ledger:end -->

## Baseline (2026-12-17)

The automation was installed on 2026-12-17. The newest release in the release notes is **26.0.1**. Releases up to it are in the ledger.

Nothing released is missing from the release notes.

The pages were **not** re-verified against the latest release at install; the first weekly full
check does that.

**Setup note:** Pilot.

## Upcoming on `develop`

Rewritten by each weekly full check: doc-impacting changes on `develop` that no release
contains yet. Early warning for writers, not documentation.

As of 2026-12-17 (`26.0.1..origin/develop`, 1 commit): no doc-impacting changes.

- CON-3112: adds a vulnerability check to pull-request CI. Build only; no page affected.

## Delta history

Newest first. One entry per release documented: the release, its previous release, the pages
changed and the tickets behind them, and the tickets judged to have no doc impact.

*None yet.*

## Coverage

What the released product has that no page documents yet. Rewritten by each coverage check (weekly full check, or `--backfill`).

2026-12-17 at 26.0.1: 164 items inventoried, 162 covered, 38 written this run, 2 still missing.

Inventoried: SMARunDNAJob.ini settings (42), SMAOracleConnection.ini (6),
SMADNAQueryProcessor.ini (3), SMARunDNAJob command-line switches (25), environment
variables a customer sets (1), exit codes (5), files read or written (13), programs shipped
(4), platform prerequisites (2), Fiserv DNA sub-type screen fields (25), SMAConvertDNATemplate
screen fields and INI-only settings (38).

Written this run: the sub-type's actual fields and tabs, the Convert DNA Template screens and
INI-only settings, TrustServerCertificate, the Oracle connection Timeout, the
`[[ApplNumber]]`/`[[ApplName]]` tokens, Distribution Ticket file contents and the `$JOB:ADD`
event, the `Queue#<number>` job status text, property initialisation, the query processor's
exit codes, error words file validation, and how the environment file forms SQRWT's
environment.

Still missing:

- DNA Query Processor log file `dna.log`: its folder is decided by a shared library outside
  this repo, so its location cannot be confirmed from source. Belongs on
  `reference/troubleshooting-tips.md`.
- SMAConvertDNATemplate.ini `[SQRT Parameters]` `SQTDatabase`, read when `OracleDatabase` is
  empty. Belongs on `convert-dna-template.md` (low importance).

## Full-check history

Newest first. One line per weekly full check, even when nothing was wrong.

- 2026-12-17 at 26.0.1: 23 pages checked, 16 corrected.
