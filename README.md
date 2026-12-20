# ansible-roles

The workspace of the Ansible roles `zapotocnylubos/ansible-role-*`: the list of the roles, the rules they share and
the scripts that change them together. Each role stays its own repository, installed, tested and released on its own;
this one clones them side by side.

The roles are listed in [`roles.yml`](roles.yml); each one's README says what it does.

## Use

```sh
bin/pull                                  # clone the roles into roles/, or bring them up to date
bin/each 'git log -1 --format="%h %s"'    # a command in every role
ROLES="pangolin headscale" bin/each 'git status --short'
bin/sync && bin/check-sync                # copy files/ into every role, and check they match
```

How to work here, for people and agents alike, is in [`AGENTS.md`](AGENTS.md); the rules every role follows are in
[`files/AGENTS.md`](files/AGENTS.md), which every role carries.

## License

MIT
