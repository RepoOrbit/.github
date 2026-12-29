<p align="center">
  <img src="../assets/banner.svg" alt="RepoOrbit — every branch gets its own Odoo" width="100%">
</p>

<p align="center">
  <em>A development platform for teams who ship Odoo for other people.</em>
</p>

---

An Odoo team works for several clients at once, and every laptop has one database, one port, and one filestore. Switching between two pieces of work means tearing down the first.

RepoOrbit hands each task its own **git worktree, branch, database, filestore, and ports** — reserved centrally, so two people are never given the same slot.

- **The commit is the version.** Odoo publishes no git tags, so sources are pinned by commit and a fresh clone lands where everyone else already is.
- **Tenants cannot see each other.** Row-level security sits on every tenant table, and no grant answers `404` rather than `403`.
- **Your machine stays yours.** The control plane plans work and never runs it. An agent on your machine re-derives every command and refuses a mismatch.

<p align="center">
  <a href="../assets/architecture.svg"><img src="../assets/architecture.svg" alt="RepoOrbit two-zone architecture: Cloud Control Plane and PostgreSQL RLS separated by a NAT boundary from an outbound-only Machine Agent running isolated Odoo stacks" width="100%"></a>
</p>

The dashed arrow crossing the NAT wall is the one that matters: the agent **polls outward** and is never connected to. That lets someone work from a laptop behind NAT, with no inbound port and no VPN to install.

---

<p align="center">
  <sub>Built by <a href="https://github.com/liviuxyz-ctrl">liviuxyz-ctrl</a> · repositories are private while the platform settles</sub>
</p>
