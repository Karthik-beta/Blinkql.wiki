# Release Plan: v1.7, Quality and trust

**Status:** released (v1.7.0 on 2026-12-20, v1.7.1 on 2026-12-22); the checks still open are in [#311](https://github.com/Karthik-beta/Blinkql/issues/311) · **Target:** 2027-01-22 · **Tracking issue:** [#273](https://github.com/Karthik-beta/Blinkql/issues/273) · **Milestone:** [v1.7: Quality and trust](https://github.com/Karthik-beta/Blinkql/milestone/11)

v1.7 aims to be the highest-quality Blinkql release so far. It adds few features. Instead, it fixes the bugs that can lose or confuse work, makes the workbench fit on phones and tablets, lets anyone check that a release is what it claims to be, and makes CI a signal you can trust. It ships when the [quality bar](#quality-bar) is met, not on a date: the date moves before the bar does.

## Why this release, and why now

- **Work can still be lost or confused.** Four open bugs do it: two windows overwrite each other's tabs ([#220](https://github.com/Karthik-beta/Blinkql/issues/220)), a database's tables change name after a reload ([#222](https://github.com/Karthik-beta/Blinkql/issues/222)), stray pastes create tables ([#223](https://github.com/Karthik-beta/Blinkql/issues/223)), and a sort can hit the wrong query ([#224](https://github.com/Karthik-beta/Blinkql/issues/224)). Workbooks (v2.0) will build on tabs and stored tables, so these come first.
- **Phones are the gap.** The landing page and docs work on a phone, but the workbench doesn't.
- **Trust should be checkable.** Releases now carry signed build provenance, but users aren't told how to verify it, and there's no list of what a build contains.
- **CI must mean something.** Two flaky end-to-end tests need re-runs, and nobody knows how much code the unit tests cover.
- **Engine 2.0 is still upstream.** No DuckDB 2.0-based DuckDB-wasm is published (npm's newest is a 1.33 dev build), so M11's engine work can't be the next release.

## Scope

| # | Work | Issue | Priority | Size |
|---|---|---|---|---|
| 1 | Two windows keep their own query tabs (see [ADR-014](Architecture-Decision-Records#adr-014-each-browser-tab-keeps-its-own-query-tabs)) | [#220](https://github.com/Karthik-beta/Blinkql/issues/220) | P1 | M |
| 1 | A DuckDB database's tables keep their names, and stay forgotten, after a reload | [#222](https://github.com/Karthik-beta/Blinkql/issues/222) | P1 | M |
| 1 | Sorting the old result never applies to the new query | [#224](https://github.com/Karthik-beta/Blinkql/issues/224) | P1 | S |
| 1 | Paste makes a table only from spreadsheet cells, never behind a dialog | [#223](https://github.com/Karthik-beta/Blinkql/issues/223) | P2 | S |
| 1 | Reopen a closed query tab | [#221](https://github.com/Karthik-beta/Blinkql/issues/221) | P2 | S |
| 2 | Fit the workbench on phones and tablets | [#268](https://github.com/Karthik-beta/Blinkql/issues/268) | P1 | L |
| 2 | Open a column's menu without right-clicking | [#225](https://github.com/Karthik-beta/Blinkql/issues/225) | P2 | S |
| 3 | Clear everything Blinkql keeps on this device | [#269](https://github.com/Karthik-beta/Blinkql/issues/269) | P2 | M |
| 3 | SBOM with each release, and how to verify a release | [#270](https://github.com/Karthik-beta/Blinkql/issues/270) | P2 | S |
| 4 | Flaky end-to-end tests made reliable, without weakening them | [#271](https://github.com/Karthik-beta/Blinkql/issues/271) | P1 | M |
| 4 | Unit-test coverage reported in CI, with a floor | [#272](https://github.com/Karthik-beta/Blinkql/issues/272) | P2 | S |

Workstreams: **1** no lost or confused work · **2** works on phones and tablets · **3** privacy and verifiable releases · **4** checks you can trust.

**Welcome, but the release doesn't wait for it:** contributors' work in progress ([#240](https://github.com/Karthik-beta/Blinkql/pull/240) for #238, [#241](https://github.com/Karthik-beta/Blinkql/pull/241) and [#242](https://github.com/Karthik-beta/Blinkql/pull/242) for #234) and the good first issues (#231 to #233, #235 to #237). Those stay open for contributors: the maintainer doesn't take them for v1.7.

### Not in v1.7

- **The DuckDB 2.0 engine upgrade** (M11): waiting for an upstream release.
- **An opt-in multithreaded engine** (`?threads=1`): a prototype exists, but [ADR-007](Architecture-Decision-Records#adr-007-start-single-threaded-adopt-multithreading-only-if-benchmarks-justify-it) and [P-08](P-08-Multithreaded-Engine) stand. It's re-tested with the 2.0 engine (M15).
- **Workbooks** (M12) and everything else in v2.0.
- **Escaping spreadsheet formulas in exports**: an accepted risk, see the [Security Assessment](Security-Assessment).
- **OpenSSF Best Practices silver**: it needs a second person with access to the project (`access_continuity`), which is a people question, not a code one.

## Order of work

1. **Baseline (before any change).** Record the starting figures below on this page: Scorecard, alerts, tests and bundle sizes now, and coverage once [#272](https://github.com/Karthik-beta/Blinkql/issues/272) lands. Benchmarks are the exception: the reference laptop drifts about 10% between days, so v1.6.1 and the candidate are benchmarked back to back on the same day, at release (checklist step 2). Until then, CI's benchmark smoke test checks the budgets on every pull request.
2. **Make CI trustworthy first:** [#271](https://github.com/Karthik-beta/Blinkql/issues/271) and [#272](https://github.com/Karthik-beta/Blinkql/issues/272). Every later change is judged by these checks, so they come first.
3. **No lost work:** [#224](https://github.com/Karthik-beta/Blinkql/issues/224) and [#223](https://github.com/Karthik-beta/Blinkql/issues/223) (small), then [#222](https://github.com/Karthik-beta/Blinkql/issues/222) (a stored-format change, with tests that read the old format), then [#220](https://github.com/Karthik-beta/Blinkql/issues/220) as ADR-014 describes, then [#221](https://github.com/Karthik-beta/Blinkql/issues/221), which builds on the same tab storage.
4. **Phones and tablets:** [#268](https://github.com/Karthik-beta/Blinkql/issues/268), then [#225](https://github.com/Karthik-beta/Blinkql/issues/225).
5. **Privacy and releases:** [#269](https://github.com/Karthik-beta/Blinkql/issues/269), [#270](https://github.com/Karthik-beta/Blinkql/issues/270).
6. **Release candidate:** freeze features, then run the [release checklist](#release-checklist).

Each issue gets its own branch and pull request, a test that fails before the fix, a DCO sign-off, and passing CI in all three browsers. PRs merge one at a time.

## Quality bar

v1.7.0 ships only when all of these hold. The same list is on [#273](https://github.com/Karthik-beta/Blinkql/issues/273), ticked as each is met.

| Area | Bar |
|---|---|
| Bugs | No open `bug` issue without a fix or a written reason to defer it |
| Tests | Every fix lands with a test that failed before it; no test weakened, skipped or retried to pass |
| CI | The release-candidate commit passes CI three times in a row, in Chromium, Firefox and WebKit, with no re-runs |
| Coverage | Unit-test coverage not lower than the floor recorded at the start |
| Performance | All [performance budgets](Performance-and-Benchmarks#performance-budgets) met; same-day benchmarks of v1.6.1 and the candidate show no regression beyond noise |
| Accessibility | axe clean on the app, landing page and docs in light and dark mode, at phone, tablet and desktop widths; a keyboard-only walkthrough of the core flows |
| Devices | A manual pass on a real phone and tablet, and in Chromium, Firefox and WebKit on a desktop |
| Security | No open CodeQL or Dependabot alerts; `pnpm audit` clean; Security Assessment reviewed for v1.7; OpenSSF Scorecard not lower than the baseline; Best Practices passing and Baseline Level 2 kept |
| Release | The release has its archive, provenance attestation and SBOM; `gh attestation verify` passes on the published archive |
| Docs | Docs pages, wiki (Home, FAQ, roadmap, ADRs, Security Assessment) and release notes updated; release notes read by a person before publishing |

## Baseline

| Measure | At the start (2026-12-11) | At release (v1.7.1, 2026-12-22) |
|---|---|---|
| OpenSSF Scorecard | 7.1 | 7.4 |
| OpenSSF Best Practices | passing (100%); Baseline Levels 1 and 2 met (100%) | the same |
| Open CodeQL / Dependabot alerts | 0 / 0 | 0 / 0; four Scorecard findings about the repository itself are open (Maintained, Code-Review, Branch-Protection, SAST) |
| Unit tests | 979 passing | 1,075 passing |
| Initial JavaScript (gzipped) | workbench 243.3 kB of 250 kB, landing 2.5 kB of 5 kB, docs 1.0 kB of 5 kB | workbench 247.6 kB, landing 2.5 kB, docs 1.0 kB |
| Coverage | recorded by [#272](https://github.com/Karthik-beta/Blinkql/issues/272) | statements 89.9%, branches 85.3%, functions 86.9%, lines 91.4% |
| Benchmarks | run at release: v1.6.1 and the candidate on the same day | queries and imports level; a result's first rows take about 5 ms longer to draw, so this item of the bar was missed ([#317](https://github.com/Karthik-beta/Blinkql/pull/317)) |

## Release checklist

1. Feature freeze: only fixes for the candidate merge.
2. Same-day benchmarks of v1.6.1 and the candidate ([Bench same-day baseline](Performance-and-Benchmarks)).
3. Three clean CI runs on the candidate commit.
4. Manual passes: phone, tablet, three desktop browsers, keyboard only, screen reader spot check.
5. Review and update the [Security Assessment](Security-Assessment) (it's due at each minor release).
6. Merge the release-please PR; check the release has the archive, attestation and SBOM, and run `gh attestation verify` on the downloaded archive.
7. Check production at blinkql.karthik.nz: version, headers (`scripts/verify-headers.ts`), offline mode.
8. Update the docs, wiki, landing page copy if features changed, and the board; close the milestone.
9. Re-check OpenSSF Scorecard and the Best Practices answers, and fill in the "At release" column above.

## Risks

| Risk | What we do about it |
|---|---|
| [#222](https://github.com/Karthik-beta/Blinkql/issues/222) changes a stored format and could lose kept tables | Tests that read the old format; old entries are read, never deleted, until the new ones are written |
| [#220](https://github.com/Karthik-beta/Blinkql/issues/220)'s design is hard to undo | Decided first in ADR-014, with alternatives written down |
| The phone layout breaks the desktop | e2e at three widths, desktop screenshots compared, benchmarks re-run |
| A flaky test turns out to be a real bug | Treated as a bug: traced and fixed, never silenced |
| One maintainer, limited time | Small PRs in a fixed order; contributors' work isn't on the critical path; the date moves before the bar does |

## Decisions

- [ADR-012](Architecture-Decision-Records#adr-012-ask-before-running-a-shared-query-that-reads-beyond-the-loaded-tables): ask before running a shared query that reads beyond the loaded tables (accepted, shipped in v1.6.1)
- [ADR-013](Architecture-Decision-Records#adr-013-make-releases-verifiable-and-contributions-certified): make releases verifiable and contributions certified (accepted; the SBOM part lands in v1.7)
- [ADR-014](Architecture-Decision-Records#adr-014-each-browser-tab-keeps-its-own-query-tabs): each browser tab keeps its own query tabs (accepted, for [#220](https://github.com/Karthik-beta/Blinkql/issues/220))
