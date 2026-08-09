<p align="center">
  <img src="../assets/banner.svg" alt="RepoOrbit — every branch gets its own Odoo" width="100%">
</p>

<p align="center">
  <em>A development platform for teams who ship Odoo for other people.</em>
</p>

---

## The problem

An Odoo team works for several clients at once. Every client has their own modules, their own data, and their own idea of when a thing is broken. Meanwhile the branch on your laptop has one database, one port and one filestore, and switching between two pieces of work means tearing down the first.

So the day fills up with the parts that are not the work: rebuilding a database to reproduce a bug, discovering a colleague took port 8069, finding out that the enterprise addons on your machine are three weeks older than the ones on theirs.

## What RepoOrbit does

**One task, one workspace, no collisions.** Ask for a workspace and you get a git worktree, a branch, a database, a filestore and a set of ports that belong to nobody else — reserved centrally, so two people cannot be handed the same one.

**The commit is the version.** Odoo publishes no git tags in any series, so a "19.0" checkout means whatever the day you cloned it means. Sources are pinned by commit in a lock file, and re-cloning lands on exactly what everybody else is running.

**Tenants that cannot see each other.** Every tenant-owned table is `FORCE ROW LEVEL SECURITY`, the application connects as a role that cannot alter a table, and a request for something you have no grant on is answered `404` rather than `403` — because `403` confirms it exists.

**Your machine stays yours.** The control plane plans work and never executes it. An agent on your machine re-derives the command from the same typed request and refuses anything that does not match, so a compromised control plane cannot make your laptop run an arbitrary command.

---

## How it fits together

```mermaid
flowchart LR
    subgraph internet [" "]
        dev["👩‍💻 Developer<br/><i>browser</i>"]
        client["🧑‍💼 Client<br/><i>looks at a demo</i>"]
    end

    subgraph host ["Deployment host — one process faces the internet"]
        edge["Caddy edge<br/><i>TLS on demand</i>"]
        dash["Dashboard"]
        cp["Control plane<br/><i>plans, never executes</i>"]
        db[("PostgreSQL<br/><i>row-level security</i>")]
    end

    subgraph laptop ["Developer machine"]
        agent["Machine agent<br/><i>claims typed jobs</i>"]
        stack["Odoo dev stack<br/><i>worktree · db · ports</i>"]
    end

    dev --> edge
    client --> edge
    edge --> dash
    edge --> cp
    dash --> cp
    cp <--> db
    agent -.->|"poll · claim · report"| cp
    agent --> stack

    classDef box fill:#20242f,stroke:#343947,color:#e6e8ee
    classDef accent fill:#1d2130,stroke:#5b8def,color:#e6e8ee
    class dev,client,edge,dash,db,agent,stack box
    class cp accent
```

The arrow that matters is the dotted one. The machine agent **polls outward** — it is never connected to. That is what lets a developer work from a laptop on a home network, behind NAT, with no inbound port and no VPN to install.

## The shape of a day

```mermaid
sequenceDiagram
    autonumber
    participant P as Person
    participant C as Control plane
    participant A as Agent on your machine

    P->>C: New task, fix invoice rounding
    P->>C: Reserve a workspace
    C->>C: Allocate branch, database, filestore and ports
    C-->>A: Typed job with argv, cwd and limits
    A->>A: Re-derive the argv and refuse on mismatch
    A->>A: git worktree and a fresh database
    A-->>C: Succeeded
    P->>P: Open localhost:31069 and work
```

Nothing in that sequence asks a human to remember a port, a database name, or which branch the last piece of work was on.

---

## The repositories

| | |
|---|---|
| **repoorbit** | Control plane (Litestar · SQLAlchemy · Alembic) and the dashboard |
| **repoorbit-tools** | The machine agent — enrol, heartbeat, claim, execute, report |
| **repoorbit-infra** | Compose stacks, the public edge, deploy and backup scripts |
| **odoo-19-dev-stack** | The engine: worktrees, instances, images, pinned Odoo sources |
| **repoorbit-demos** | Disposable instances a client can be shown |

Most are private while the platform settles. This page is the public front door.

---

## Design positions

These are the decisions that are easy to get wrong and expensive to reverse, so they are written down.

**A digest, unless it has to be replayed.** Passwords, session tokens, machine tokens and enrolment codes are stored as digests, because verifying is all anyone ever needs to do with them. Git credentials are the exception — the agent has to hand the original bytes to git — so those alone are encrypted, with a key that has no fallback. A deployment that forgot to configure one refuses to start rather than quietly using a key everybody can read.

**Enterprise is a source tree, not a flag.** It is layered onto `addons_path` like any other addons directory. The licence forbids redistribution, so the image builder refuses to push an image with enterprise sources baked in.

**Migrations run with the API stopped.** A few seconds of `502` beats an old process meeting a new schema. Rolling deploys across a schema change need expand/contract migrations, and pretending otherwise produces failures that take a day to understand.

**No `latest` in production.** Deploys pin an immutable `sha-` tag. A deploy nobody can name is a deploy nobody can repeat, and a rollback is re-pointing that pin at the previous value.

---

<p align="center">
  <sub>Built by <a href="https://github.com/Liviuxyz-ctrl">Liviuxyz-ctrl</a></sub>
</p>
