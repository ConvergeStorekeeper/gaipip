# Production reviews · multi-tenant SaaS and payments

Two private codebases, assessed by their owners with the full method (assess, plan, approval, fixes with tests, re-assess, fixes report, final report) in December 2026. Both run on private software, so this page reports aggregate numbers and root causes only: no project names, paths or code. Each root cause below is now pinned by a regression test, named in the last column.

## The targets

| | SaaS | Payments |
| --- | --- | --- |
| Software | Multi-tenant SaaS, Python backend split into 26 modules, agent harness with a single source of instructions | Payments platform: Next.js 16 + Prisma, two Expo apps, nginx and Docker Compose on a VPS |
| Toolkit version | 0.15.0 | 0.16.0 |
| First-pass candidates | 77 | 237 in 168 files |
| Not actionable | 65 (84%) | 236 (99.6% by literal claim); about 86% by "pointed at something to fix" |
| Real findings in the end | 1 low from the tool, more from manual review | about 38 (5 medium, 20 low, 13 informational), about 30 fixed |
| Real findings the tool led to directly | 1 | about 8% |
| `fixes-report` rate | 0% | 0%, with about 30 real fixes merged |

What worked on both: the method itself (two approval gates, the competing-explanation step, severity by reachability), post-quantum as a baseline (payments now negotiates `X25519MLKEM768` in production), stable finding IDs with the exceptions file, and offline HTML reports in Portuguese. `taint-slice` reported no false positive on payments, and the reviewed sample contained no confirmed injection.

## Root causes and what changed

| Review issue | Cause | Change | Test |
| --- | --- | --- | --- |
| 50 false SQL injections (SaaS) | A method called on a receiver of unknown type resolved to every like-named function in the repository | Unresolved receivers follow only a same-file or single unambiguous definition (0.16.0) | `test_pilot2_precision` |
| 149 of 149 route candidates wrong (payments) | Guards with project names (`denyUnlessAdmin`, `getDeviceSession` + 401) were not recognised; `{ params }` in the signature was read as the handler body | Guards learned from the code, transitively; `--guards`/`.osa.toml`; middleware matchers; handler bodies read past their parameters | `ProjectGuardLearningTest` |
| 166 "high" findings, none high (payments) | Every neighbour difference was rated high | High only for a write whose body never reads identity; otherwise medium, needs validation | `ProjectGuardLearningTest` |
| Phantom routes | `headers.get('authorization')` and `prisma.x.delete({...})` matched the Express pattern | A route needs a path starting with `/` and a handler | `test_express_lookalike_calls_are_not_routes` |
| 15 duplicates from a local backup folder and a personal settings file (payments) | Git-ignored paths were scanned | Every analyzer walks through a `.gitignore`-aware walker that matches `git check-ignore`; ignored paths are listed as local-only | `GitIgnoreTest` |
| `skill-audit files>500`, partial verification (payments) | Identical skills in `.claude/` and `.agents/` were read twice | Audit each content once; limits count distinct files; `--max-skill-files` | `MirrorAndProseTest` |
| 46 skill findings from example text, 11 from local `npx tsc` | Warning prose and local build tools read as instructions | Warning prose kept at low as `prose-mention` (never dropped, so a malicious step cannot hide by sounding like a warning); local dev tools are not remote runners | `MirrorAndProseTest`, `test_pilot2_precision` |
| The tool flagged its own exceptions file and its own notes | Text read as code | Files byte-identical to the package, and this tool's own JSON artifacts, are skipped | `MirrorAndProseTest`, `TextIsNotCodeTest` |
| An attack test that expects 401 reported as `alg: none` use | No test context | Signals surrounded by a rejection assertion are set aside as `negative_test_signals`; `rejectUnauthorized: false` is still reported | `TextIsNotCodeTest` |
| Silent incompleteness (SaaS), `listed-sinks>500` made runs partial (both) | The dataflow budget was not recorded; a listing cap counted as lost coverage | Each analyzer names its own limit; listing caps are informational | `test_pilot2_precision`, `TextIsNotCodeTest` |
| 0% fix rate with 30 real fixes (payments) | Only analyzer findings could close | `fixes-report --manual` counts reviewer-attested fixes next to analyzer-verified ones, with a combined rate | `ManualLedgerTest` |
| Spoofable client IP in `nginx.conf`, the most serious medium (payments) | No edge analyzer | `edge-config` for nginx | `EdgeConfigTest` |
| Node 20 past end of life; Compose without `no-new-privileges`/`cap_drop`; certbot image unpinned (payments) | Not checked | End-of-life runtimes in `dockerfile`; new `compose` analyzer | `ComposeAndRuntimeTest` |
| Final report only in English (SaaS) | No translation | `final-report --lang pt`; reports and plans in Portuguese no longer mix English guidance | `PdfTest` |

## What these numbers do not show

The "before" numbers come from the original triage records. The changes were verified on synthetic reproductions of each root cause and on the public benchmark (`evaluation/vuln_benchmark.py`: route-audit 4/4 true positives and 4/4 true negatives, taint-slice 6/6 and 6/6); they were not re-run on the two private codebases. Measuring current precision requires a new review on the same systems.

Still not covered after these changes: mobile apps (the payments app’s forged receipt through a deep link), Caddy and Traefik, dependency advisories without an imported scanner export, and secret history without Gitleaks. Business rules and object-level authorization remain reviewer work, as the method says.


---

📡 daily picks: [https://194-242-56-10.sslip.io/m/gh](https://194-242-56-10.sslip.io/m/gh)
