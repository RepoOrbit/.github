<p align="center">
  <img src="../assets/banner.svg" width="900" alt="RepoOrbit — every branch gets its own Odoo: Worktree, Branch, Database, Filestore, Ports">
</p>

<h1 align="center">RepoOrbit</h1>

<p align="center"><strong>Every branch gets its own Odoo — a development platform for teams who ship Odoo for other people.</strong></p>

<p align="center">
  <img src="../assets/pillars.svg" width="520" alt="Multi-tenant RLS, Commit-pinned, Pull-only agent">
</p>

<p align="center">
  <strong>Isolate</strong> · Each task gets its own git worktree, branch, database, filestore, and reserved ports.<br>
  <strong>Pin</strong> · Odoo publishes no git tags, so sources are pinned by commit for reproducible clones.<br>
  <strong>Separate</strong> · Row-level security on every tenant table; unauthorized access answers <code>404</code>, not <code>403</code>.<br>
  <strong>Verify</strong> · The control plane plans work and never executes it; your local agent re-derives every command.
</p>

<p align="center">
  <a href="#why-it-exists">Why it exists</a> ·
  <a href="#how-it-works">Architecture</a>
</p>

## Why it exists

An Odoo team works for several clients at once, and every laptop has one database, one port, and one filestore. Switching between two pieces of work normally means tearing down the first.

RepoOrbit reserves a dedicated **git worktree, branch, database, filestore, and port set** centrally for each task, so two people are never handed the same slot and switching clients never destroys in-flight work.

| Guarantee | How RepoOrbit enforces it |
| --- | --- |
| The commit is the version | Sources are pinned by commit SHA so every fresh clone lands where the rest of the team already is. |
| Tenants cannot see each other | PostgreSQL row-level security sits on every tenant table, and missing grants return `404` instead of leaking existence with `403`. |
| Your machine stays yours | The control plane only plans work; the local machine agent re-derives every command and refuses any mismatch. |

## How it works

<p align="center">
  <a href="../assets/architecture.svg"><img src="../assets/architecture.svg" width="900" alt="RepoOrbit architecture showing Caddy edge, Dashboard, Control plane, PostgreSQL with row-level security, outbound-polling Machine agent, and isolated Odoo dev stack"></a>
</p>

The dashed arrow is the one that matters: the machine agent **polls outward** (`poll · claim · report`) and is never connected to. That lets developers work from a laptop behind NAT with no inbound port and no VPN to install.

---

<p align="center">
  <sub>Built by <a href="https://github.com/liviuxyz-ctrl">liviuxyz-ctrl</a> · repositories are private while the platform settles</sub>
</p>
