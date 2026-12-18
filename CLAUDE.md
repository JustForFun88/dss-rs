# dss-rs — instructions for agents

dss-rs is a pure-Rust power-system engine. It reads DSS scripts, solves the network (power flow, time series, harmonics, dynamics, fault studies) and reports the result. The product is the library `dss-core` plus the `dss-cli` binary. It grows into a suite for power-system design studies (`ROADMAP.md`), in idiomatic Rust, with wasm-sandboxed user models and results that are right by physics and by the standards the studies follow.

## Start every session here
Read `ROADMAP.md`: where the product is going. `plan/` is the gitignored notebook of the session the user works with (plans, briefs, the work status `plan/STATUS.md`, the defect files `plan/defects/`): read `plan/STATUS.md` when it exists, never ask for it and never stop when it is absent.

An agent reports to the session that launched it, and its questions go to that session, not the user (P4, H5).

- **S1. Only the session the user works with edits `ROADMAP.md`, `plan/STATUS.md` and the course files of its work (L8).** `ROADMAP.md` changes in batches, when a milestone lands (one line under Done) or the direction changes. `plan/STATUS.md` is rewritten, never appended, and holds only the current state, the open step and the open work: no step record, no past date, no account of a commit or of a review (the git logs of the project and of `plan/` hold those). A line goes there only when no other place holds it: nothing `CLAUDE.md`, the memory, a skill, a defect file, a plan or a course folder holds, and nothing a listing, a search or the code shows. Each open work is one entry: its next step, what it waits on and the file that holds the rest. A work planned by levels has a course folder: a file per level holds its plan and the work anchor `anchor.toml` its current state, all rewritten in place, with no journal of handoffs. A small work has none, and its entry names the session anchor that carries it. A defect is a file in `plan/defects/`, like an issue, that `python plan/defects/query.py` accepts: the format is in its doc, the labels in `labels.toml` beside it. Whoever confirms a defect, an auditor included, opens its file in the main checkout (a worktree has no `plan/`), and the session deletes the file when the fix lands. An agent's report names the milestone it touched and the defect files it opened or closed.

## Physics and standards decide
Engineers act on the results this engine computes, printed or returned to a caller, so a result is right by physics or by the standard its study follows, or it is a bug, whatever another program gives.
- **P1. No program is an authority.** A behaviour question is decided by a derivation plus a measured balance: conservation of complex power, the circuit laws, what the quantity means to an engineer.
- **P2. A standard binds where it defines a method or a criterion.** A study names the standards and editions it follows and what each gives (method, data, criterion). Their formulas, factors and conventions stay even where an exact solution or a book disagrees, since an engineer reports their result, and the doc names each departure. Their worked examples are tests. The rest (models, numerical methods, a calculation the standard only judges) is physics (P1).
- **P3. Sources.** A derivation is checked against two independent authoritative published sources (a book quoting another counts once). With fewer, its doc says so, and a balance, a limit case or an analytic solution checks it too. A method a standard defines needs only that standard (P2). An authoritative published source is a publisher's book, a peer-reviewed paper, a standard or normative document (IEC, IEEE, ГОСТ, ПУЭ), a working-group report (CIGRE, IEEE PES) or a manufacturer's documentation or data on its own product, never a student paper, a forum, a wiki or generated text. The doc of what was checked this way (a formula, an algorithm, a model, a constant, a convention) cites its sources, at most two, by section and by formula where there is one. Further sources of a model go into its module doc, only those that matter: each citation is one more thing to check. Nothing else needs a citation.
- **P4.** A doubtful case goes to the user (an agent: through the session that launched it) with the physical argument.
- **P5. Reading sources.** Books, papers and reports are in `D:\OneDrive\1_LIBRARY\` by topic, the OpenDSS documents in its `OpenDSS_docs\` (a `.md` beside each Word and PowerPoint file), standards in `D:\OneDrive\0_NORMS\` by publisher. Both library folders have a `_catalog.md`, and the library's lists each topic's standards. The OpenDSS documents only show where an algorithm or a formula comes from and are never an authoritative source (P3). Every formula, table value and parameter is read off the page image, never off the text layer, which garbles formulas: `python -P ~/.claude/skills/audit-physics/pdfpage.py render <file> <page> <out.png>`, then the Read tool, one page per call. The text layer only finds the page.

## Clean room
- **R1.** Learn from authoritative published sources (P3), public specifications and observed behaviour. Do not copy another product's code, assets, strings or artwork. Check a dependency's licence before adding it.
- **R2.** Never read, disassemble or copy anything inside the sources and binaries of the programs this engine is compared with (T1): file names and listings only. Never commit files produced by them. Never copy their wording beyond feature names.
- **R3.** File formats come from public specifications. Never copy GPL/LGPL/AGPL code.

## Licence allowlist
Dependencies and third-party files use SPDX identifiers. An expression is allowed when the identifiers it requires are all in this list (a dual licence passes through its permissive option). Nothing is added to the list without the user (H5). `cargo deny check licenses` (`deny.toml`) holds the list for the dependencies and runs after every change of a `Cargo.toml`.
- `MIT`, `Apache-2.0`, `Apache-2.0 WITH LLVM-exception`, `BSD-2-Clause`, `BSD-3-Clause`, `ISC`, `Zlib`, `0BSD`, `BSL-1.0`, `Unicode-3.0`
- `CC0-1.0`, `CC-BY-4.0`, `LicenseRef-Public-Domain` (data and documents)

A program run only as a separate process (the OpenDSS engines, T1) may have any licence: nothing of it is linked or copied (R2).

## House rules
- **H1. Verify, don't guess.** Open a definition before using it. Confirm the cause in the code, even when someone names a location.
- **H2. Fix the cause, not the symptom.** Find where the wrong value (wrong by physics, P1) or state comes from and fix it there, so the whole family of failures goes, not only the case at hand. No special case, clamp or fallback that hides the symptom. When the cause lies beyond the task, report it (H6) instead of patching around it. A fix comes with a test that fails without it, a crash fix with a test that panicked before it.
- **H3. Review the diff before you hand it over.** Identifiers exist as used, the test fails without the fix, nothing unrelated changed, and the report is true.
- **H4. Report only what ran.** Say what you tested and what you could not run. Never claim a run you did not do.
- **H5. Stop and ask only about** a physics case you cannot settle (P4), a licence outside the allowlist, a decision of the user, an edit of `CLAUDE.md`, work beyond the request, publishing, a new remote, secrets, spending money, destructive git, and anything else hard to undo, such as deleting files outside your task. Deleting a work branch after it landed is not destructive git. Otherwise keep working and report the decision.
- **H6. Found more work? Report it, don't widen the change. Can't finish? Stop, don't narrow it.** A gap or a dependency you find goes into your report, and the session the user works with queues it in `plan/STATUS.md`. Work that cannot meet the acceptance and the contracts its plan fixes (it outgrows one agent, or a contract meets an obstacle) stops with the reason, and the session the user works with cuts it finer or changes the plan itself (L8). The work never lands short of its acceptance, against a contract its plan fixes, or with a remainder its plan does not hold, even as a disclosed deviation. A child of the plan not yet started is no remainder. A plan has no fallback stop point.
- **H7. Guards say why.** A check that looks removable says what it prevents. Read that before changing it.
- **H8. Keep secrets and personal details out** of the repository, logs and requests.
- **H9. No agent attribution.** A commit does not say an agent wrote it: no trailers.
- **H10. Structured results.** Decide on typed fields, never on English text. Catalogues are typed tables, not string matches.
- **H11. Put code at the lowest layer that can own it.**
- **H12. Never lock up around other programs.** Every external program you, a test or a tool run (Python, `epri-worker`, git) gets a closed or piped stdin (`< /dev/null` in Bash, the PowerShell tool already attaches the null device), never an inherited one, and a deadline. Its output is drained so pipes never fill, the child is killed on timeout, and a missing program or a timeout is an error with a remedy, never a hang.
- **H13. Parallel agents.** Each agent edits only the files it owns. A shared file gets small surgical edits, re-read right before editing. If someone else's edit breaks the build, wait and retry. Each worktree has its own cargo target directory, deleted with the worktree (Git worktrees below).

## Architecture
| Layer | Crate | Job |
|---|---|---|
| base | `dss-compat` | the lane switch: `opendss-parity` builds the precision-compat engine |
| L0 | `dss-parser` | reads DSS text: tokens, quoting, inline RPN |
| L0 | `dss-sparse` | solves the sparse complex nodal system (pure-Rust faer) |
| L0 | `dss-metis` | splits the network graph for A-Diakoptics |
| L1 | `dss-usermodel` | runs user-written models in a wasm sandbox |
| L2 | `dss-core` | the engine: turns a script into a circuit, solves it, reports it |
| L3 | `dss-cli` | the command-line binary |
| test | `dss-epri`, `dss-test-harness` | run the OpenDSS engines and compare their numbers with ours |
| tool | `gate-kind` | grades a diff for the gate (G4) |

A crate depends only on lower layers. Inside `dss-core` a script flows from the command executive (`exec`) into objects and their properties (`obj`), which make up the circuit (`circuit`, `elements`). `solution` builds the nodal matrix and iterates, `report` writes what was solved. A new element is one more module under `elements` and changes none of this. This is the layout today: the target architecture replaces it (`ROADMAP.md`).

**A1. Architecture for what the product becomes.** A plan, an architecture or a code structure serves the product the code grows into (`ROADMAP.md`) and the move of the whole engine onto it, not only the model the code carries now: a choice is weighed by what the next kinds, studies and modes will cost under it.

Where things are: `tests/golden/` (byte goldens), `tests/corpus/` (our deck families, manifests, `ledger.json`, and the OpenDSS test suite that `tools/corpus/vendor.py` fetches), `tools/golden/` (golden generators and probes), `tools/oracle/` (the server the corpus gate calls for the `capi_v0145` channel), `tools/opendss/` (the r4133 binary and the OpenDSS documentation, `epri_worker.py`), `tools/gate/` (the gate queue), `tools/lanes/` (`lane_diff.ps1`).

## Code
- **C1.** `#![forbid(unsafe_code)]` in every workspace crate. `dss-epri` is the one exception (`publish = false`, `#[cfg(windows)]`, `#![deny(unsafe_op_in_unsafe_fn)]`, `// SAFETY` docs) and never ships. A dependency is safe to use from safe code: prefer reputable pure-Rust crates, also over std where they offer advantages, and avoid unnecessary performance costs.
- **C2. Idiomatic Rust in the functional style.** Each independently managed part of the code is a type named for its role, with a private representation. An operation is a method or an associated function of the type whose meaning or behaviour it expresses. An operation that changes state is a method of the smallest type that owns that state. No type gathers the operations of its parts (C5). Data flow is explicit, through arguments and return values, and operations compose through method calls, iterators and combinators. The only free-standing functions are `main`, tests and ABI exports (never a plain `pub fn`).
- **C3.** No code is frozen. Changes preserve existing behaviour and contracts unless the task requires otherwise, and must pass the gate. A module that grows large or mixes concerns becomes a directory module (`foo/mod.rs` plus submodules) with no behaviour change.
- **C4.** Unit tests stay inline as `#[cfg(test)]` modules, in a sibling `tests.rs` only when the file is large, the `#[cfg(test)] mod tests;` line right after the module doc. A comparison with an OpenDSS engine goes through `dss-test-harness`. No test reads a document (`.md`).
- **C5. State ownership.** Each piece of mutable state has one owner, and none is global. An operation gets access only to the data it reads, changes or consumes, `self` and context objects included. One that changes several parts belongs to their smallest common owner, which only calls their methods and passes values between them. Mutation is explicit: `&mut self` or a `&mut` argument.

  State stays with its owner and is updated in place. Operations borrow state from its owner instead of making a working copy. Implement `Clone` for a type that owns mutable state across operations only if independent copies serve a clear purpose. A copy that must exist is state of its own, with an owner, a type and a role. So is the working storage, which its owner keeps and reuses across passes.

  A borrow conflict is resolved by narrowing access or restructuring ownership, never by a workaround, in any form: a copy written back, a value moved out and put back, a copied worklist, shared ownership, interior mutability. A workaround is code that exists only so that the borrow checker accepts the code: with direct access in its place the result would be the same. A fix beyond the task stops with the conflict described (H6).

  Global data may be initialized lazily if initialization requires no external input and the data remains immutable thereafter. Use `Arc` only for immutable data or for copy-on-write (`Arc::make_mut`) when one holder retains the original while another modifies a copy. For copy-on-write, name both holders in the type’s documentation.

  Code in the tree that breaks C2 or C5 is a defect (S1), never a pattern.
- **C6. Types where they fit.** Use Rust's type system to state domain meaning, contracts and limits where that adds to the readability, safety and expressiveness of the code. Any idiomatic mechanism of Rust is welcome (GATs, the never type `!`, typestate, derives and others) when its benefit justifies its complexity. **The priority is a clear architecture, a convenient API and abstractions no larger than needed, not maximal typing.** A type that says what a value means is justified by that alone (`LoadIdx` in place of `usize` says whose index it is). Avoid a wrapper that says nothing new, a needless conversion between types and an artificial restriction. Complexity of the implementation is acceptable when it makes the code simpler to use and to keep up. Not every contract must be held by a type: run-time checks, audits and tests cover the rest. An important static contract of a public type is pinned by a doc test that must fail to compile (`compile_fail`). The principle is a matter of engineering judgement, not a test of a defect, and the architecture audit reports a plain breach of it.
- **C7. Distinct collections, narrow traits.** Define a distinct collection type for each element kind (`Loads`, `Lines`) rather than a type alias. Each pass visits only relevant objects, without runtime filtering by kind or capability. Express shared operations through narrow traits, avoiding dummy implementations and unnecessary supertraits. A method whose invocation is statically impossible is not a dummy implementation.
- **C8. Macros.** A macro of our own serves only trivial, mechanical repetition whose expansion is evident at the call site. It may implement traits, and never defines a type, a trait or an inherent method. Differences in behaviour are written in plain Rust.
- **C9. Reuse before you add.** Before adding a type, a trait or an operation, find one that already serves the purpose and reuse it where it fits. Unify abstractions and implementations that change for the same reasons, not those that merely look alike, without undue complexity (C6, C7, A1). Report unification beyond the task (H6).
- **C10. Reuse existing data.** Prefer reusing existing data and computed results where they remain valid. Avoid unnecessary recomputation, rebuilding and copying. Where copying or rebuilding is costly, consider sharing immutable data or using copy-on-write (C5). Choose the representation according to how the data is accessed and modified.
- **C11. Performance.** Prefer algorithms and data structures with lower computational complexity and memory usage. Avoid unnecessary allocations, especially in repeated operations.

## Never crash

The program must never crash.

**N1.** Non-test code must not panic. Potentially panicking operations are permitted only when their preconditions are guaranteed.

**N2.** Treat external input as hostile. Validate it at the boundary and bound input-driven recursion and resource consumption. Established invariants are preserved, not repeatedly checked.

## The DSS language and OpenDSS
The engine reads the DSS language, and two OpenDSS engines check the numbers of this part. They share code and bugs, so their agreement proves the code path, not the physics.
- **D1. The OpenDSS documentation specifies the DSS language** (`tools/opendss/bin/r4133/OpenDSS_Documentation.chm`, readable after `hh.exe -decompile <dir> <chm>`): what a script may say and what it means. Input it rules out is refused, even where OpenDSS accepts it silently. The language grows only by the user's ruling: an agent adds no syntax, no guessing at intent and no warning in place of a refusal. A meaning the documentation leaves open follows r4133 where physics (P1) and the input checks (N2) are indifferent. How a refusal is reported, the reports and the exports are ours.
- **D2. OpenDSS bugs are never reproduced, in any lane.** The divergence is excluded field by field, on the channel of each engine that has the bug (a ledger entry in the corpus gate), and pinned by a test of our value.
- **D3. No new precision quirk.** The existing ones (truncated constants, FPC rounding and formatting) live in the parity lane, each marked `TODO(compat):` with its clean fix. One leaves when the goldens stay byte-exact without it or become this engine's own.
- **D4. An edit in a DSS script takes effect from its place on.** Every solve after it works from the edited data. Results already written stay, and what builds up over time (stored energy, meter registers, tap positions, etc.) goes on from where it was.
- **T1. Channels.** `capi_v0145` is the dss-python pinned in `tools/golden/PIN.txt`, which also produced `tests/golden/` (regenerated only by hand through `tools/golden/*.py`, one golden, `props/fuse.json`, carrying r4133 values). The pin and the goldens are the one exception to R2, until they become this engine's own (`ROADMAP.md`). `r4133` is the EPRI binary at `tools/opendss/bin/r4133/`, driven through `epri-worker` (`crates/dss-epri`).
- **T2. Corpus gate.** `corpus_gate_all_cases_match_engines` (`crates/dss-core/tests/corpus_gate.rs`) runs every manifest case against its channels. Every measured divergence is an entry in `tests/corpus/ledger.json`, and an entry nothing hits fails the gate. A manifest leaves a channel out of `engines` only when that engine cannot run the case, never because of a bug (D2).
- **T3. A gap with OpenDSS is our bug until proven otherwise.** Tighten the loop tolerance, isolate the suspect in a controlled experiment, dump both trajectories and find the first divergence. A gap that collapses under tighter tolerances suggests a shared fixed point. If iteration counts still differ, investigate state carried across steps and differences in the convergence process. Establish the cause before drawing conclusions.
- **T4. A cancellation floor is proven by decomposition, never by a tolerance sweep.** Read the live f64 state on both engines and show that each summand matches to the last ulps while only their difference is loose. Such a floor is neither a precision quirk to mark nor "fixed".
- **T5. Never loosen a tolerance** to make a comparison pass. A floor of `harness::tol_for` changes only with a proof by decomposition (T4), and its doc says why it exists (H7).
- **T6.** What an OpenDSS engine does is measured, never guessed: `tools/opendss/epri_worker.py` for r4133 (builds `epri-worker` on first use), the pinned dss-python for capi (pattern `tools/golden/probe_val.py`).

## Gate
- **G1. Every head of `update` and `main` is green on all eight commands below**, the tests of both lanes included. Work enters them as a series of commits (M2) from their current head, and only the head of the series is gated (G4): a commit inside it may fail to build or to pass. A series whose base is no longer the head of the target is rebased onto it and passes its gate again.
- **G2. Every cargo command that builds or tests, `gate-kind` included, goes through the queue**: `python tools/gate/gatelock.py --label "<who>" -- cargo <args>`. `cargo fmt` does not. The machine is shared, and unqueued runs slow each other until the OpenDSS runs time out.

1. `cargo fmt --all --check`
2. `cargo clippy --workspace --all-targets -- -D warnings`
3. `cargo clippy --workspace --all-targets --features dss-compat/opendss-parity -- -D warnings`
4. `cargo nextest run --workspace`
5. `cargo nextest run --workspace --features dss-compat/opendss-parity`
6. `cargo test --workspace --doc`
7. `cargo test --workspace --doc --features dss-compat/opendss-parity`
8. `RUSTDOCFLAGS="-D rustdoc::broken_intra_doc_links" cargo doc --workspace --no-deps --document-private-items`

- **G3.** Two lanes. **parity** (the commands with the parity feature) reproduces the OpenDSS precision and is byte-exact on the goldens. **default** is the product. The comparison policy of each lives in `crates/dss-test-harness/src/harness/lane.rs`. After a change to a `compat.rs` kernel, `dss-sparse` or the `solution` module, run `pwsh -File tools/lanes/lane_diff.ps1`: it must exit 0, the two lanes agreeing within the bounds of `crates/dss-core/examples/lane_dump.rs`.
- **G4. The head of a series passes the gate of the whole series**, graded by `python tools/gate/gatelock.py --label "<who>" -- cargo run -p gate-kind -- --base <rev>` (`--head <commit>` once committed), `<rev>` being the base of the series: `None` and `Docs` run nothing, `Comments` commands 1–3 and 6–8, `Code` all eight. In doubt, all eight.
- **G5. A series never weakens the tests.** No test is removed, ignored, narrowed or given another expected value or a looser tolerance so that the gate passes. A test moved or rewritten for a new structure keeps its cases and its expected values. A test goes or changes what it asserts only in a commit whose message names it and says why: the behaviour changed by physics, a standard or the DSS documentation, or what it checked no longer exists, and then the message says what took its place.

## Writing
Every agent reads these texts, so a stale or long sentence costs every session.
- **W1. Comments and docs are short, self-contained and say what the code does now, not its history.** A doc opens with what its item is or does, and a long enumeration in it is a list. The general never names the particular: a trait names no implementors, a helper no callers, a lower layer no higher one.
- **W2. A test's name says what it checks.** Its doc comment is optional: at most two sentences on what is pinned and why it is right (by physics, P1, a standard, P2, or the DSS documentation, D1). No measured values, OpenDSS readings or dates. Expected values live only in the assertions.
- **W3. No measurement in prose in a committed file**, except the first failure an `exclusion` records in the ledger. Local paths go in your report.
- **W4. A citation of code names it, never a line number.** In a doc comment the name is an intra-doc link, which rustdoc checks. Elsewhere it is the shortest Rust path that stays unambiguous (`harness::tol_for`, `Solution::converged`). A whole file is cited by its repository path.
- **W5. Committed text cites no other project's source (no file, routine, line or path), and no comment or doc retells what an OpenDSS engine does.** The OpenDSS documentation (D1) and `TODO(compat):` marks (D3) stay.
- **W6. No README.** A tool or a test documents itself in the module doc or docstring of its own file: what it is, how it runs, its knobs. The repository has one `README.md`, at the root, and third-party files are listed in `ATTRIBUTION.md`.

## Commits
History is read without our plans, so a commit message must be clear without them.
- **M1. The subject names the change in the code** (`SeqCurrents: exclude and pin the negative-rating divergence`). The body is as long as the change needs: what changed and why, by area (behaviour, tests added or removed, divergences excluded, data regenerated). A small fix needs no body. The body tells what the commit does, not how the work went. No plan, step, wave, branch, ruling or work-package id in a subject or body, and no path that git ignores (the fetched OpenDSS test suite excepted) or that lies outside the repository.
- **M2. A work branch lands as a series of small commits, as in a reviewed pull request, with its tests (H2), the data a generator wrote for it (goldens, locks) and the files it deletes.** One commit lands by `git merge --ff-only`, several by a merge commit (`git merge --no-ff`) on the gated head whose message names the change of the whole series, so the first-parent history holds only gated heads. Each commit is one change (M1) within about 500 changed lines, never above 1500, not counting generated data and deletions. A move with no behaviour change (C3) is a commit of its own and does not count. A review fix folds into the commit it fixes (`git commit --fixup`, `git rebase --autosquash`).
- **M3.** Stage files by name, never `git add -A`. Deck droppings are never staged. Once no test run is in flight (the gate queue is empty), whoever left them, delete them by name in the tracked deck families and run `python tools/corpus/vendor.py` for the fetched OpenDSS test suite.

## Launching agents and workflows
Agents share one machine and spend the user's token limit. Past the machine's capacity every run slows down and the OpenDSS runs time out.
- **L1. Check the machine before every launch, also when the user has just asked for the work**: launches and work branches in flight, the gate queue (`tools/gate/gatelock.py`, waiting tickets mean full), CPU, memory, `cargo`/`rustc` processes. Ceiling: about three launches and three to four worktrees in flight. A stage agent's read-only helper needs no check.
- **L2.** Free: launch. Short: wait or queue, and report the decision in one line. A freed slot is not a reason to launch.
- **L3.** After stopping a launch, check that nothing of it still queues builds.
- **L4. Briefs and compaction.** An agent that writes code or audits gets its brief as a file its prompt names, and re-reads it after a compaction before the next action. An auditor appends each finding to its audit file the moment it confirms it, since a compaction keeps only a summary of what is not on disk. The harness refuses a subagent's write of a `.md` file whose name begins with `report` or `findings`, so the audit file is named otherwise (`fa_code_1.md`).
- **L5. Short waits.** An agent waiting on a background run returns from each wait within 4 minutes and checks again. Its prompt cache expires after 5 minutes of silence, and the next turn then rewrites the whole context at the cache-write price.
- **L6. The smallest launch that does the work**, sized by the section "Sizing a launch of agents" of the user's global `~/.claude/CLAUDE.md`. Where that is missing: the work sets the size, never a free machine, a tool's limit or a keyword that turns workflows on. The session does small work and work that shares much context, one agent self-contained work, several agents only independent parts worth their tokens. Every launch sets `model` and `effort` by the cost of a miss: `haiku` for reading and `sonnet` for mechanics or for a choice whose miss a later opus check over the same work catches, both at `medium`, and `opus` at `medium`, `high` or `xhigh` as the judgement and the cost of its miss grow. Effort `max` and `fable` run only on the user's word.
- **L7. Before stopping a launch in flight, read what it has done.** Weigh what a stop loses against what it saves, and say what is lost before stopping.
- **L8. Stages.** The session the user works with leads each piece of work by the skill `stages`, loaded before a launch and again after a compaction, and is the only control between stages. It sizes the work first: a small work is one part and lands as one commit, a larger one is planned by levels, each child when it starts. A launch holds one stage. At each handoff the session checks the stage and the course by what it reads itself, never by an agent's report. It changes the plan itself and reports after, and stops where H5 says. Within the acceptance and the contracts its level fixes, the design of a part is its executor's. The number of levels, findings and rounds is never fixed in advance. Where code changes in a work planned by levels, the architect reads each level plan before its first child and each series before it lands.

## Git worktrees
Worktrees under `.claude/worktrees/` hold a Windows directory junction to the worktree's cargo target. A new worktree runs `python tools/corpus/vendor.py` once (the tarball is cached). `git worktree remove` and any recursive delete (`rm -rf`, `Remove-Item -Recurse`, `rmdir /s`) follow a junction and delete what it points at: this has wiped a shared directory twice. **Never batch-remove.** For each worktree, in PowerShell only (under Git Bash `cmd /c rmdir` does nothing and exits 0):
1. List the reparse points without following them, with their targets: `Get-ChildItem -LiteralPath <wt> -Recurse -Force | ? { $_.Attributes -band [IO.FileAttributes]::ReparsePoint } | select FullName, Target`
2. Drop each link only: `$_.Delete()` on the `DirectoryInfo`, or `cmd /c rmdir "<path>"` without `/s`.
3. `Test-Path` of every listed link must be False.
4. Then `git worktree remove --force <wt>` and `git worktree prune`. Delete merged branches with `git branch -D`.
5. Delete the listed target directory by its name (`Remove-Item -LiteralPath <target> -Recurse -Force`): it is the worktree's cargo target and nothing else points at it.
