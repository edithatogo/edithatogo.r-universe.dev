# Source-only merge-conflict observer adoption

## Scope and source

This caller applies to `edithatogo/edithatogo.r-universe.dev` on `main`, starting from commit
`626f3d8dd2269fee4c2cc26b7680d56cc4e39c9a` (tree `7f50ff133b2f92e530b2de9febf0e6e6fe23cf18`).
This is the repositories-with-other-open-PRs rollout cohort; that retained census
classification is not a fresh assertion that every current PR is conflict-free.

This observer covers this R-universe catalogue repository only. Package entries, upstream source refs and catalogue publication retain their current owners. It does not rebuild or publish packages, install observers in listed source repositories, or close the separate repository-hardening issues #2 and #3.

Both the reusable workflow reference and `standards_revision` select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`.
The selected `.github/workflows/reusable-merge-conflict-reconcile.yml` has Git blob
`8f05c4e0f48445c1c45da0027a9f3541a2dd49f2` and SHA-256
`6d88a693cd681cbe03b426679deb68c1b780948c87e8467931eca636a46c90a4`.

The caller grants only `contents: read` and `pull-requests: read`, with no local
checkout or steps and no inherited secrets. The shared job checks out its fixed
central source with credential persistence disabled. It may acquire bounded
public Git objects and construct at most two isolated proposals per invocation;
its actual job timeout is 12 minutes. Repository/PR writes, merges, model
execution and automatic acceptance are not authorized.

PR events, pushes to the actual default branch, eligible workflow wake-ups,
daily checks and manual invocation request reconciliation. The self-loop guard
excludes the three central reconciliation workflow names. Serial GitHub
concurrency may coalesce pending events; it does not guarantee an independent
run for every event.

## Ownership and qualification

The complete current open-PR file lists were checked: #9 (`f6aad3627de2`), #6 (`34f44f72e555`), #5 (`4bbd9c2ee96a`).
Neither new path overlaps those PRs. No existing workflow, native source,
shared governance file, setting or test gate is changed.

The proposed caller passed actionlint 1.7.12 and Zizmor 1.31.1 with
`--offline --persona pedantic`. Exact canonical source/caller checks and 16
negative controls rejected altered source refs/inputs, write permissions,
inherited secrets, caller execution, unbounded timeouts, weakened serialization
or event guards, wrong branches, duplicate YAML keys and unsafe shared checkout
settings. The actual shared source bytes and 12-minute bound were verified.
The exact two-file additive diff and whitespace are checked before handoff.

The current catalogue is a JSON array of three package entries and was inspected as source context; the repository declares no application test runner. Package discovery, R package builds and R-universe publication were not executed. The unchanged privacy workflow, final proposed-head checks and receiving-main observer evidence remain required.

## Integration

- [x] Prepare the reviewable caller and source qualification evidence.
- [ ] Recheck the current base, path ownership and applicable checks on the published PR.
- [ ] Integrate through the normal repository process after required checks pass.
- [ ] Observe a receiving-default-branch run before reporting deployment complete.

Rollback removes this new caller. No installation on a user computer or upstream
fork is implied. Existing application, data, release and security owners retain
their authority.

## Applicable source context

[packages.json](https://github.com/edithatogo/edithatogo.r-universe.dev/blob/626f3d8dd2269fee4c2cc26b7680d56cc4e39c9a/packages.json)

[.github/pull_request_template.md](https://github.com/edithatogo/edithatogo.r-universe.dev/blob/626f3d8dd2269fee4c2cc26b7680d56cc4e39c9a/.github/pull_request_template.md)

[.github/workflows/privacy-secrets.yml](https://github.com/edithatogo/edithatogo.r-universe.dev/blob/626f3d8dd2269fee4c2cc26b7680d56cc4e39c9a/.github/workflows/privacy-secrets.yml)
