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

2026-12-17 (develop at `c3512ea`, one commit past 26.0.1): no doc-impacting changes.

- CON-3112: CI pull-request vulnerability check. No doc impact.

## Delta history

Newest first. One entry per release documented: the release, its previous release, the pages
changed and the tickets behind them, and the tickets judged to have no doc impact.

*None yet.*

## Coverage

What the released product has that no page documents yet. Rewritten by each coverage check (weekly full check, or `--backfill`).

2026-12-17 at 26.0.1: 139 items inventoried, 133 covered, 16 written this run, 6 still missing.

Inventory: SMARunDNAJob.ini settings (42), SMAOracleConnection.ini (6), SMADNAQueryProcessor.ini (2),
SMAConvertDNATemplate.ini settings and configuration-window fields (32), SMARunDNAJob command-line
switches (25), SMAConvertDNATemplate `-ConfigFile` (1), SMADNAQueryProcessor test switch (1), exit
codes (6), files written or read (8), programs and components (4), platforms and prerequisites (3),
Fiserv DNA sub-type tabs and fields (9).

Still missing:

- SMAConvertDNATemplate.ini `[General] DirectoryForXMLFiles`: still required at startup but unused since 26.0.1. Held back pending a human decision (see the 2026-12-17 run report). Page: `docs/convert-dna-template.md`.
- SMAConvertDNATemplate.ini `[General] ShowCommandPrefix`: prefix shown by **Show or Update Command Line**. Page: `docs/convert-dna-template.md`.
- SMAConvertDNATemplate.ini `[SQRT Parameters] SQTDatabase`: fallback when `OracleDatabase` is empty. Page: `docs/convert-dna-template.md`.
- SMADNAQueryProcessor `TESTDATA=<path>` test switch. Page: `docs/configuration/sma-dna-query-server.md` (as a test option).
- DNA Query Processor log file `dna.log`: its folder is set by a shared library and was not established. Page: `docs/reference/troubleshooting-tips.md`.
- Fiserv DNA sub-type **File Loader** tab fields (**File Name**, **File Batch Count**, **File Record Count**, **Credits**, **Debits**, **File Number**) and how they map to `-FileLoad` and the `-FL*` arguments. Page: `docs/overview/fiserv-dna-subtype.md`.

## Full-check history

Newest first. One line per weekly full check, even when nothing was wrong.

- 2026-12-17 at 26.0.1: 23 pages checked, 15 corrected.
