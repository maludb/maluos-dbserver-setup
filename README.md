# maluos-dbserver-setup

Instructions and Claude Code skills that turn a freshly installed MaluOS server into the **database
server** of an office: PostgreSQL 18 with the MaluDB engine, on its own machine, ready for MaluOS
application servers running the MaluDB Business OS kernel to connect over TLS.

> **Status: planned, not built.** This repository holds the plan (`docs/plan.md`). The runbook, the
> skills and the scripts arrive with milestone 1. Do not point a server at it yet.

## The four steps (as they will work)

1. **Install the server from the MaluOS server ISO.**
2. **Install Claude Code and sign in**, as the operator account, not root:

   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   claude            # then /login
   ```

3. **Give Claude one prompt:**

   ```
   Set up this machine as a MaluOS database server. Clone
   https://github.com/maludb/maluos-dbserver-setup and follow its SETUP.md.
   ```

   Claude asks a few questions (the name the other servers will use for this one, which servers may
   connect, the certificate), then configures, provisions and verifies PostgreSQL.

4. **Receive the connection instructions**: the exact steps, with this server's name, port and files
   filled in, to run on each MaluOS application server so it keeps its data here.

## What it sets up

- PostgreSQL 18 with the MaluDB engine (`maludb_core`) and pgvector, and a template database that
  carries both.
- An admin role for the other servers (`maluos_admin`) that can create their roles and databases and
  is never a superuser.
- TLS with a certificate that carries this server's name; the other servers verify it.
- `pg_hba` admitting exactly the addresses you name, with `scram-sha-256`.

## What it does not do

Backups, replication, tuning, PostgreSQL major upgrades, the firewall, the network's configuration,
and moving the data of an office that already has some.

## Related

- [maludb/maluos](https://github.com/maludb/maluos): the distribution. `docs/phase14-database-server.md`
  is the design this implements; `docs/database-setup.md` is the packaged form (`maluos-database-setup`).
- `maluos-office-setup`: the same idea for the kernel server, and the side that consumes step 4.

MIT licence.
