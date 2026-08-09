<p align="center">
  <img src="../assets/banner.svg" alt="RepoOrbit — every branch gets its own Odoo" width="100%">
</p>

<p align="center">
  <em>A development platform for teams who ship Odoo for other people.</em>
</p>

---

An Odoo team works for several clients at once, and every laptop has one
database, one port and one filestore. So switching between two pieces of work
means tearing down the first.

RepoOrbit hands each task its own **git worktree, branch, database, filestore and
ports** — reserved centrally, so two people are never given the same one.

- **The commit is the version.** Odoo publishes no git tags, so sources are
  pinned by commit and a fresh clone lands where everyone else already is.
- **Tenants cannot see each other.** Row-level security on every tenant table,
  and no grant answers `404` rather than `403`.
- **Your machine stays yours.** The control plane plans work and never runs it.
  An agent on your machine re-derives the command and refuses a mismatch.

```mermaid
flowchart LR
    dev["👩‍💻 Developer"] --> edge["Caddy edge<br/><i>TLS on demand</i>"]
    edge --> dash["Dashboard"]
    edge --> cp["Control plane<br/><i>plans, never executes</i>"]
    dash --> cp
    cp <--> db[("PostgreSQL<br/><i>row-level security</i>")]
    agent["Machine agent<br/><i>on your laptop</i>"] -.->|"poll · claim · report"| cp
    agent --> stack["Odoo dev stack<br/><i>worktree · db · ports</i>"]

    classDef box fill:#20242f,stroke:#343947,color:#e6e8ee
    classDef accent fill:#1d2130,stroke:#5b8def,color:#e6e8ee
    class dev,edge,dash,db,agent,stack box
    class cp accent
```

The dotted arrow is the one that matters: the agent **polls outward** and is
never connected to. That is what lets someone work from a laptop behind NAT,
with no inbound port and no VPN to install.

---

<p align="center">
  <sub>Built by <a href="https://github.com/Liviuxyz-ctrl">Liviuxyz-ctrl</a> · repositories are private while the platform settles</sub>
</p>
