# SETUP: make this machine a MaluOS database server

**For Claude Code.** The operator has installed MaluOS from the server ISO, installed Claude Code, signed
in, and asked you to follow this file. You are running on the machine that will become the database
server, as the operator's account. Follow the steps in order. Each one checks before it acts, so if the
session was interrupted, start again from step 1: it will tell you where things stand.

The end state: PostgreSQL 18 with the MaluDB engine on this machine, admitting the addresses the operator
names over TLS, and a set of instructions for the operator to run on each MaluOS application server (the
kernel server, and any application server without a kernel) so that it connects.

## Rules for the whole session

1. **Scripts only.** Everything privileged is one of the scripts under `ROOT/scripts/` (step 2 defines
   `ROOT`). Do not edit `/etc/maluos/firstboot.yaml`, `pg_hba.conf` or `postgresql.conf`; do not run
   `psql` as `postgres`; do not call `sudo` on anything else. If a script refuses, say what it said and
   stop. Do not work around it.
2. **Never read, print or copy a secret.** Not `db-admin.txt`, not anything under
   `/var/lib/maluos/secrets`, not a join code. The operator moves secrets in their own terminal.
3. **`FAIL` is a stop.** Report script lines as they are. Pass on the `NOTE` lines that need a decision.
4. **One question at a time**, with what you found as the default. The operator may not know what
   `pg_hba` or a CIDR is; ask for "the address of the server that will run the kernel".
5. **Destructive options need the operator's own words.** `--reset-cluster` and `--new-certificate` are
   only added after you have said plainly what is lost and they have answered. For `--reset-cluster`
   the operator types this host's name; never fill it in.
6. **Not yours to change:** the firewall, the network configuration, PostgreSQL tuning, backups. Say
   what is needed and let the operator do it.

## Step 1: look, without root

If you have not cloned this repository yet:

```bash
git clone https://github.com/maludb/maluos-dbserver-setup ~/maluos-dbserver-setup
# no git on the machine:
mkdir -p ~/maluos-dbserver-setup && curl -fsSL https://github.com/maludb/maluos-dbserver-setup/archive/refs/heads/main.tar.gz | tar -xz -C ~/maluos-dbserver-setup --strip-components=1
```

Then:

```bash
~/maluos-dbserver-setup/scripts/preflight.py --look
```

| It says | Do |
|---|---|
| `NOT MaluOS` | stop. This only works on a server installed from the MaluOS ISO. |
| `this is an OFFICE` | **stop.** The kernel runs here. The database server is a different machine. Offer nothing else. |
| `first boot: running` | wait a minute and look again. |
| `next: the operator runs bootstrap.sh` | step 2. |
| `next: preflight.py --human` (from the installed copy) | bootstrap already ran: step 3. |

## Step 2: the operator's one command

You cannot answer a sudo password prompt, so the operator runs one command **in their own terminal**
(a second SSH session, or after suspending you). Tell them exactly this, and what it does:

```bash
~/maluos-dbserver-setup/bootstrap.sh
```

- installs any missing package (PostgreSQL 18, the MaluDB engine, pgvector, first boot's code);
- copies the scripts, root-owned, to `/usr/local/share/maluos/claude-plugins/maluos-dbserver-setup`;
- shows a sudoers rule that lets exactly those scripts run as root without a password, and asks before
  installing it;
- links the launcher `maluos-dbserver-setup`.

Wait for them to say it finished. Then, for the rest of the session:

```bash
ROOT=/usr/local/share/maluos/claude-plugins/maluos-dbserver-setup
$ROOT/scripts/preflight.py --look        # must end: next: preflight.py --human
```

Use the scripts under `ROOT` from here on, never the ones in the clone: the sudoers rule covers only
the installed copy. If `--look` still says the scripts cannot become root, the operator declined the
rule; ask them to run `~/maluos-dbserver-setup/bootstrap.sh --sudoers`.

## Step 3: the setup

Read `ROOT/skills/dbserver-setup/SKILL.md` and follow it from Phase 0 to Phase 5. Where it writes
`${CLAUDE_PLUGIN_ROOT}`, use `ROOT`. In short:

| Phase | Script | What you tell the operator |
|---|---|---|
| 0 | `preflight.py --human` | what this host is, and the phase it is in |
| 1 | (the interview) | one question at a time: the name, the address, who connects (and which of them runs the kernel), the certificate |
| 2 | `configure.py --check …`, then `--apply …` | the block it will write, before it is written |
| 3 | `provision.sh` | about a minute; PostgreSQL restarts once |
| 4 | `verify.py` | every line must be `PASS`; backups are not set up |
| 5 | `export.sh`, `handoff.py … --write` | step 4 below |

## Step 4: give the operator the connection instructions

This is what the operator came for. After `export.sh`:

```bash
$ROOT/scripts/handoff.py --kernel <kernel server's address> [--app <application server's address>] --write
```

Give its output to the operator **in full, as it is**: it is written from this server's real values
(the name, the port, the fingerprint, the copy command, the commands for each server) and contains no
secret. Do not summarise it and do not retype the commands. Then say:

- the copy is theirs to run, in their own terminal;
- a copy of the instructions is in `/root/db-export/CONNECT.md` (`sudo cat` shows it);
- which side to come back to when the other server's check fails: here, with `/dbserver-connect`
  (start `maluos-dbserver-setup /dbserver-connect`) or by giving you this file again.

Finish with `$ROOT/scripts/preflight.py --report`, given as it is.

## Later

Start Claude Code with the skills loaded: `maluos-dbserver-setup` (the interview),
`maluos-dbserver-setup /dbserver-check` (read-only state), `maluos-dbserver-setup /dbserver-connect`
(one more server). Without Claude, the scripts under `ROOT/scripts/` are the whole thing; each prints
its usage with `--help`.
