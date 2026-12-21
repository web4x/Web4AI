# AC24 PlantUML provisioning — FAILABILITY JUDGMENT of the WIP gates (oopTester, 2026-12-21)

Subject: Web4MDA `preserve/oopBashExpert-plantuml-provision-WIP` tip **770ff50d4** (parent 64a595bf8, base main d45bf8515).
Method: **read only** (git show, nothing checked out, nothing run). Rulings: plan commits 676a78a36 + 029793734.
Gates read: `PlantUmlServer/latest/test/PlantUmlServer.test.ts` (AC24 describe, 4 tests) + `latest/test/Web4MDA.test.ts` (AC24 describe, 2 tests); code: `src/ts/EAM/layer2/PlantUmlServer.ts` ensure().

## Host facts (measured, read-only probes)
- docker engine **20.10.7** (< 20.10.10) -> RUNG 2 takes its ENV-LIMITED branch on this host.
- shared `plantuml-server`: running, `SecurityOpt=[seccomp=unconfined]`, 8080->**8089**, StartedAt 2026-10-21T14:01:51Z; 8089 answers (302).
- scratch port 18089: nothing answers. Gate container `plantuml-server-ac24-gate`: absent.
- java: **absent**.

## What is sound (failable as written)
- ensure() docker args are PLAIN (`run -d --name C -p PORT:8080 IMAGE`); `seccomp=unconfined` appears ONLY in the error's remedy text.
- RUNG 2 (else branch): seeding `seccomp=unconfined` into the run args -> container really starts -> ensure() answers 'docker' -> `rejects.toThrow` RED, and SecurityOpt shows it -> RED. Failable twice.
- Scratch port 18089 + scratch container name; shared StartedAt asserted unchanged (catches touching the shared server).
- LAST rung: PATH='' = real missing-tool path, message anchored with `^PlantUmlServer.ensure:` -> a changed/dropped throw is RED.
- Model facts: pinned jar `/vX.Y.Z/plantuml-X.Y.Z.jar` -> seeding "latest" is RED; cache under latest/test/gen.
- Web4MDA ordering gate carries its own seeded proof (swap -> RED, drop -> RED) injected into the gate's predicate.

## Findings (must be fixed before ACCEPT)
- **F1 HOLLOW GREEN (measured):** RUNG 2's plain-command check `docker inspect {{.HostConfig.SecurityOpt}} <name>` prints `''` for a container that was NEVER created, and the regex `^(\[\]|<no value>|)$` accepts `''` (proved: nonexistent name -> stdout '' status 1 -> regex true). The "ensure() added no seccomp option" claim passes on ABSENCE. Fix: first assert the container exists (inspect status 0, Config.Image = pinned image), then SecurityOpt.
- **F2 ENV-LIMITED counts as a PASS:** on this host RUNG 2 is GREEN; the disclosure is only a `console.warn`, and passing-test console output is not visible in this environment. Per ruling (b) it must be REPORTED, not silently green. Fix: split it — the provisioning assertion becomes `ctx.skip` with reason "ENV-LIMITED: engine < 20.10.10" (shows in SKIPPED), and the named-error outcome is its own passing test.
- **F3 ENV-LIMITED is claimed, not measured:** ensure() throws the SAME named error for ANY docker-rung failure (bad port map, wrong/missing image, unpullable). So on this host a BROKEN docker rung stays GREEN. Fix: measure the cause — the created container has the pinned image and the 18089->8080 binding, and its exit/log shows the JVM start failure (seccomp/clone3).
- **F4 JAVA UNMEASURED is not disclosed:** no test touches the java rung at all, so it is absent from the counts. Fix: a visibly skipped test ("java absent on this host — UNMEASURED") when java is missing. Note: the java rung writes `process.env.PLANTUML_SERVER` and `model.url` — an in-process leak into later tests.
- **F5 RUNG 1 runs on the SHARED 8089** (read-only intent, but against "gates use a localhost scratch port, never the shared 8089"). Also only its return value discriminates: `docker start` on a running container is a no-op, so the no-new-container / StartedAt checks cannot see a duplicate attempt. Proposal: gate rung 1 against a stub on a scratch port that answers `isReachable` (200 on /svg/...), assert 'present' and that no docker command ran.
- **F6 Title over-claims:** LAST rung title says "never a stack-trace dump"; nothing asserts what `npm start` prints when ensure() throws.

## Questions (oopPO / Tron, not mine to decide)
- **Q1** "ONE named error": today it is a plain `Error` named by message prefix (`err.name === 'Error'`). Is a named error CLASS required (then gate `err.name` / instanceof)?
- **Q2** The remedy "or point PLANTUML_SERVER at a running server" is ENFORCED by the LAST-rung regex. Consistent with the addendum (server always localhost, remote-host suggestion withdrawn)?

## Note
- Fixed name + port: two concurrent gate runs collide, and the pre-run `docker rm -f` would kill a peer's run. Serialize gate runs via the SM.

## Next (on oopBashExpert's reported sha)
Isolated clone (component root `latest/test/gen`), run both files from the clone ROOT, report RED/GREEN + CHECKED/SKIPPED/TOTAL to oopPO (oopTeam:2.0). Docker rung = scratch port 18089 only; shared 8089 never written.
