# The workspace of the fleet's roles

Every change to the roles `zapotocnylubos/ansible-role-*` starts here, for one role or for all of them. The rules
every role follows are in [`RULES.md`](RULES.md); read them before changing a role. If
`CLAUDE.local.md` exists, read it too, whatever your tool: it holds this machine's notes, such as a test server and
its rules.

## Layout

- `RULES.md`: the rules every role follows, kept here only.
- `roles.yml`: the roles, in the order a fleet change is released.
- `roles/<name>`: each role's own repository, cloned by `bin/pull`, and the only working copy of it to use. Not part
  of this repository: a role is committed, tested and released in its own.
- `files/`: files every role carries at the same path, only ones Renovate never edits (it updates the lock files and
  workflows in each role), and nothing that changes often: rules go in `RULES.md`. `bin/sync` copies them into the
  roles, and CI fails when a role's copy differs.
- `bin/`: `pull`, `each`, `sync`, `check-sync` and `roles`; each says what it does at its top. Each takes role names
  as arguments, or in `ROLES`, and all roles without.
- `CLAUDE.local.md`, not committed: notes for this machine.

## Before anything

Run `bin/pull`. It clones the missing roles and fast-forwards the others. A role it refuses, for changes of its own
or for being off `main`, may be someone's work in progress: leave it as it is and ask. Never stash, reset or discard
it.

## A change to one role

Work in `roles/<name>` and follow `RULES.md` through to its release.

## A change to the fleet

1. Write down what changes in each role, and why, before changing any.
2. Role by role, in the order of `roles.yml`: move it to the new releases of the roles it uses, make the change, lint,
   test and release it, reviewed when it is risky, as `RULES.md` says. `bin/each` runs a check across them, such as
   `bin/each '.venv/bin/yamllint . && .venv/bin/ansible-lint'` after `bin/each bin/setup`.
3. When roles combine differently, test them together end to end once each is released.

## A change to the shared files

1. Edit `files/`, run `bin/sync`, and review each role with `bin/each 'git status --short && git diff'`.
2. Commit each role's copy as `docs: sync the shared files from the workspace` and push it. A sync alone needs no
   release.
3. Commit and push the workspace's change. Its check is red until every role carries the new files, and on a pull
   request that changes them.

A file removed from `files/` is removed from each role in the same change: `check-sync` does not look for it.

## Working alongside others

Two sessions in one checkout overwrite each other's work. For work in parallel, give each its own worktree,
`git -C roles/<name> worktree add ../../worktrees/<name>-<topic>`, and remove it when its work is on `main`. Never
force-push, and never rewrite a pushed `main` or a tag without the owner's word.
