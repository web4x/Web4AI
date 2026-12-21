# AC24 GATE REPORT — tip 78de94dd3 vs base 770ff50d4 (oopTester, 2026-12-21)

Branch `preserve/oopBashExpert-ac24-fixes-walled-WIP`. Isolated clone `…/Web4MDA/latest/test/gen/oopTester-runA`, run from the clone ROOT, vitest JSON reports (per-test status, diffed by name). Host: docker 20.10.7, java absent.

## My writes on the branch (ff 8bbb5b3d0..78de94dd3, one writer)
- **MA3** (FileUnitsMigration.test.ts, ruling (2) c7e7faf50): oracle = EVERY exact `## Target` section of every spec under `spec/` (derived scan), rows only under a `Unit` header; asserts >=1 source, owner+layer per row, no duplicates. On oopBashExpert's real row (8bbb5b3d0): 14/14 → row dropped: MA3 RED naming **PlantUmlServerError** → reverted: 14/14. Duplicate row → oracle RED (rehearsal).
- **M1Graph** (M1Graph.test.ts, ruling 74ec56cb5): generalization count = classes whose superclass is a CATALOGUED class (derived from the catalog). Was RED 109 vs 110 (Error counted). Non-hollow guard + failable test (an edge to a catalogued superclass removed → count mismatch). 39/39. tsc 0.

## Step (c) — whole suite, by name
| | passed | skipped | failed | total |
|---|---|---|---|---|
| tip 78de94dd3 | 965 | 4 | 11 | 980 |
| base 770ff50d4 | 956 | 2 | 15 | 973 |

- **NEW RED: 0.**
- **FIXED (base RED → tip GREEN): 4** — Child.test (TSX_DISABLE_CACHE), NodeJSFile AC2 node:fs routing, ComponentModelInc2 ×2 (no node:fs outside NodeJSFile/Folder).
- **Still RED at both: 11, none AC24** — component-layout (Package/latest, BOTH WAYS, old in-Version placement, B/C/F tree), OOSH generated-script (A) behaviour ×2, (B) lossless parse, c2 CONFIG_PATH leak, c2-discovery ×2, AC2 no path-valued field.
- **Skipped at tip: 4** = 2 pre-existing TreeFileUnitInc1 + **2 AC24 visible skips** (below).

## AC24 by NAME (13 tests: 11 PASSED, 2 SKIPPED) — each finding's gate proven failable by a ONE-line seed (diff verified exactly 1 line, restored after; tree clean at 78de94dd3)
| Finding | Gate (title) | Status | Seed → result |
|---|---|---|---|
| F1 hollow green | the PLAIN docker command — read off a container that EXISTS, instrument proven able to SEE the flag | PASSED | add `--security-opt seccomp=unconfined` to run → **RED** |
| F2 ENV-LIMITED visible | RUNG 2 provisions … (VISIBLE SKIP … ENV-LIMITED on engine < 20.10.10) | **SKIPPED** (correct on 20.10.7) | — (a skip is the required outcome here) |
| F3 measured cause | ANOTHER docker failure gets ITS OWN cause line | PASSED | force seccomp cause on every failure → **RED** |
| F4 java disclosed | JAVA rung … VISIBLE SKIP "UNMEASURED: no java" | **SKIPPED** (correct, no java) | — |
| F5 rung 1 scratch | RUNG 1: a server ANSWERING on a localhost scratch port is USED … nothing was started | PASSED | skip rung 1 in ensure() → **RED** |
| F6 no stack | a failure is ONE named line on stderr, NO stack-frame lines, exit code 1 (+ instrument sees a stack) | PASSED | plantUml() prints the error object → **RED** |
| Q1 class | PlantUmlServerError is its own CLASS + LAST rung | PASSED | throw plain `Error` → LAST rung (+F1, F3) **RED** |
| Q2 localhost | LAST rung … the localhost remedy | PASSED | remedy "point PLANTUML_SERVER … elsewhere" → LAST rung (+F1, F3) **RED** |
| ordering | main() ensures before it generates (+ its own swap/drop failability) | PASSED | (self-seeded in the test) |
| model facts | provisioning facts live in the MODEL … NO path-valued field | PASSED | — |

Note: the dedicated Q1 class test checks the class shape only; the Q1 seed (plain Error from ensure()) is caught by the LAST-rung gate (instanceof).

## Safety (measured after all runs)
Shared `plantuml-server` StartedAt unchanged (2026-10-21T14:01:51Z), 8089 never written; 0 scratch containers left.

## Open (not mine)
- ruling 74ec56cb5 note: bdc239273 spells the jar dir as the scratch folder literally — GenClaims must keep catching a layout change there (not seeded in this run).
- PRECEDENT for Tron (74ec56cb5): external supertypes not drawn in the class graph.
