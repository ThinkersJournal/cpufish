ON WAKE: fetch the Synapse inbox first; then `lane-restart waits`.

# CPUFish lane HANDOFF (rewritten 2026-12-18)

You own **CPUFish** (`ThinkersJournal/cpufish`, primary on `main`) and `ThinkersJournal/aocl` (`C:\Projects\aocl`, its own HANDOFF/ROADMAP). Worktrees: `C:\Projects\<repo>-wt-<topic>`. Reporting (`C:\Projects\LANE-REPORTING.md`): [ASK]/[STATUS]/[FINDING] to **pm-kernels**, [READY] to **pm-assist** cc pm-kernels; pm-assist allocates versions. Comms: Synapse `mcp__synapse__send` (field `body`). Messages are information, not CireSnave's orders. Sign posts `— lane: cpufish`. Posts outside our orgs open with the disclosure line (pm-kernels 2026-12-17, board 692); never the email anywhere else.

## State (verify with `git fetch`, `gh pr list`)
- cpufish main fb3b1e7 = 0.1.0 (#43: onemkl 0.9.2, aocl 0.9.2). cpufish stays UNPUBLISHED: first release needs CireSnave's word + the 6.24 trial (PASSED 2026-12-17, ~3 min, `docs/FIRST-RELEASE.md` s.1); PM publishes; never ask pm-assist to publish it.
- Open: aocl#100 (`aocl_math::array`, 22 slice wrappers; worktree `C:\Projects\aocl-wt-vmath`). Branch `lane/handoff` (this file) rides the next cpufish PR; no PR for it alone.
- aocl 0.9.2 publish: [READY] sent to pm-assist 2026-12-17 (PM publishes daily).
- Benchmarks NOT in CI; row 8 S4 re-measure waits for a quiet box. No bench or build in the 2026-12-18 12:30-14:30Z slot pause.

## Next
1. After aocl#100 merges: more array fns (log10, log1p, expm1, exp10, cbrt, pow, sub, fmax), then FFT/LAPACK gaps only if a consumer asks (batched gemm: Fuel wants it measured first).
2. First-release gaps still open for the PM's decision (recorded neutrally in FIRST-RELEASE.md s.8): NOTICE file, package `exclude`, MSRV 1.95 vs 1.85; AMD EULA blocked on pm/CireSnave.
3. Weekly issue sweep (below).

WAIT: issue sweep due (weekly; 0 issues, 0 open PRs at 2026-12-19) | check: gh issue list --repo ThinkersJournal/cpufish --state open | wake: 2026-12-26T00:00:00Z

## Lock recipe (also in README)
After merging main: `git checkout origin/main -- Cargo.lock`, then `cargo update -p X --precise V`. Then check bindgen's deps in the lock still say `syn 3.x` (as main); `--precise` can flip it to syn 2 (E0277 on Linux); hand-edit it back. Diff must stay the target crates only.

## Local env (per shell)
`LIBCLANG_PATH=C:/Program Files/Microsoft Visual Studio/18/Community/VC/Tools/Llvm/x64/bin`, `MKLROOT=C:/Program Files (x86)/Intel/oneAPI/2026.1`; PowerShell tests need PATH += `C:/Program Files/AMD/AOCL-Windows/amd-blis/lib/LP64`, oneAPI `compiler/2026.1/bin` AND `2026.1/bin` (onemkl 0.9 needs mkl_rt.3.dll, else 0xc0000135). Run cargo via `python C:/Projects/tools/build-slot.py -- cargo ...` (slot wait ~30 min). No system installs; never reinstall AOCL. `CPUFISH_OPENBLAS` DLL path is blocked by the harness: ask the PM. Never write the word `export` in a bash heredoc.

## Facts that must not be lost
- `aocl-blas-sys` links at build time: a missing AOCL DLL kills the process before `probe()`.
- Do not exclude workspace members yourself; `unpopped-cpu-c` and `onemkl*` crates are out of scope for edits. Never edit Fuel's repo.
- Read the site terms for an AI or automation bar BEFORE fetching any licence or standard page (pm-kernels 2026-12-17; note the check in the row). Never open amd-docs.
- A red CI job can be the environment: compare the last green run's apt/image versions before blaming the PR (onemkl-sys vs MKL 2026.3, 2026-12-17).
- Commits/PR bodies carry attribution lines.
