# Changelog

## 1.3.9
- Fix `azdo_pr_update`: with `status=completed` the pull request's last source commit is read and sent automatically (previously 400 "You must specify a valid LastMergeSourceCommit").
- New optional `mergeStrategy` parameter: `noFastForward`, `squash`, `rebase`, `rebaseMerge`.

## 1.3.8
- 18 new MCP tools (87 total): environments, approvals and checks (branch control, exclusive lock), pipeline permissions, project pipeline settings, branch policies, `azdo_build_cancel` and `azdo_pipeline_delete` (requires `confirmName`).
- State-changing tools return the before/after state and reject duplicates; secrets in check settings are masked.
- Compact `build status` is a summary plus failed or running steps; the `build logs` step filter prefers exact names.

## 1.3.7
- `azdo build logs` / `azdo_build_logs`: filter by step name (`--step`) and by regex on log lines (`--pattern`, linear-time engine), with per-step and total match counts.
- Compact `build status` lists steps only (plus failed or canceled records), without ids.
- Timeline table shows full step names.

## 1.3.6
- Build diagnostics: `azdo build logs` returns each step's log text (`--log-id`, `--tail`, `--failed-only`).
- `build list` is ordered by queue time; `build status` is always fresh and sorted by start time.
- Compact output no longer crashes on null fields.

## 1.3.5
- Sources moved to a private repository; this repo now hosts documentation and release binaries only.
- Release binaries for macOS arm64, Linux x64, Linux arm64 and Windows x64.
