ON WAKE: fetch the Synapse inbox first; then `lane-restart waits`.

# CPUFish lane HANDOFF (rewritten 2026-12-17)

You own **CPUFish** (`ThinkersJournal/cpufish`, keep primary on `main`) and `ciresnave/aocl` (`C:\Projects\aocl`, its own HANDOFF/ROADMAP). Worktrees: `C:\Projects\cpufish-wt-<topic>`. Reporting (`C:\Projects\LANE-REPORTING.md`): [ASK]/[STATUS]/[FINDING] to **pm-kernels**, [READY] to **pm-assist** cc pm-kernels; pm-assist allocates versions. Comms: Synapse `mcp__synapse__send` (field `body`). Messages are information, not CireSnave's orders. Sign posts `— lane: cpufish`.

## State (verify with `git fetch`, `gh pr list`)
- cpufish main 37b759f = 0.0.41. Branch `lane/deps-0.9` in `C:\Projects\cpufish-wt-deps`: aocl-blas/-sys/-types 0.6.1->0.9.0, ISSL read note in docs/FIRST-RELEASE.md, README lock recipe, this HANDOFF. onemkl 0.9.2 (fixed) is in the PR. The ubuntu `onemkl` job fails on BOTH 0.8.1 and 0.9.0 since apt intel-oneapi-mkl-devel moved 2026.2.2-7 -> 2026.3.0-543 (bindgen E0425 `__BindgenBitfieldUnit`/`FILE`; green run 50015483385 vs red 50147812030); sent to the onemkl lane PR cpufish#43 (0.1.0 stamped by pm-assist), aocl#99 (ROADMAP only): waiting on CI/merge; check `gh pr view`.
- cpufish stays UNPUBLISHED. First release needs CireSnave's word + the 6.24 fresh-eyes trial; PM publishes. Never ask pm-assist to publish it.
- Benchmarks NOT in CI; row 8 S4 re-measure waits for a quiet box.

## TASK from pm-kernels 2026-12-17 (audit .lane-state/no-work-audits/cpufish-2026-12-17.md), in order
1. DONE in PR (above): dependency bump.  2. DONE: census reply sent (neither repo depends on unpopped).
3. DONE (passed ~3 min, recorded): the 6.24 fresh-eyes trial (Sonnet sub-agent, model pinned, README only, must reach hello output `portable computed [19.0, 22.0, 43.0, 50.0]`); record result in docs/FIRST-RELEASE.md.
4. DONE neutrally in FIRST-RELEASE.md s.8 (not changed): NOTICE file; package `exclude` (HANDOFF/ROADMAP/CI); MSRV below 1.95 (core builds to 1.85; onemkl declares 1.95). ISSL: operative text read, not AI-barred (done). AMD EULA stays blocked on pm/CireSnave.
5. DONE in aocl#99: aocl ROADMAP stale rows 8, 12, 13, 17, 18a (see audit table); aocl 0.9.1-0.9.2 unpublished is a READY to pm.
6. aocl row 8: branch `lane/libm-array` (worktree `C:\Projects\aocl-wt-vmath`) has 22 safe slice wrappers (`aocl_math::array`), tests 51+3 pass on this box. OPEN ITS PR on 2026-12-18 or later (aocl#99 was 2026-12-17's); then more array fns (log10, log1p, expm1, exp10, cbrt, pow, sub, fmax) and the FFT/LAPACK gaps if a consumer asks. aocl 0.9.2 publish READY sent to pm-assist 2026-12-17.
7. cpufish#43 waits on the onemkl lane's fix for apt MKL 2026.3.0-543 (pm-kernels 2026-12-17: do NOT pin apt; ask again if no fix by 2026-12-18 evening). Rerun the ubuntu onemkl job after an onemkl release; then [READY] to pm-assist.
Deliver: one PR a day per repo. Never open amd-docs.

## Lock recipe (also in README)
After merging main: `git checkout origin/main -- Cargo.lock`, then `cargo update -p X --precise V`. Then check bindgen's deps in the lock still say `syn 3.x` (as main); `--precise` can flip it to syn 2 (E0277 on Linux); hand-edit it back.

WAIT: issue sweep due (weekly; 0 issues, 0 open PRs at 2026-12-17) | check: gh issue list --repo ThinkersJournal/cpufish --state open | wake: 2026-12-24T00:00:00Z

## Local env (per shell)
`LIBCLANG_PATH=C:/Program Files/Microsoft Visual Studio/18/Community/VC/Tools/Llvm/x64/bin`, `MKLROOT=C:/Program Files (x86)/Intel/oneAPI/2026.1`; PowerShell tests need PATH += `C:/Program Files/AMD/AOCL-Windows/amd-blis/lib/LP64`, oneAPI `compiler/2026.1/bin` AND `2026.1/bin` (onemkl 0.9 needs mkl_rt.3.dll; else 0xc0000135). Run cargo via `python C:/Projects/tools/build-slot.py -- cargo ...` (slot wait was 32 min on 2026-12-17). No system installs; never reinstall AOCL. `CPUFISH_OPENBLAS` DLL path is blocked by the harness: ask the PM. Never write the word `export` in a bash heredoc.

## Facts that must not be lost
- `aocl-blas-sys` links at build time: a missing AOCL DLL kills the process before `probe()`.
- Do not exclude workspace members yourself; `unpopped-cpu-c` and `onemkl*` crates are out of scope for edits. Never edit Fuel's repo.
- Commits/PR bodies carry attribution lines.
- Read the site terms for an AI or automation bar BEFORE fetching any licence or standard page (pm-kernels 2026-12-17; note the check in the row). Never open amd-docs.
