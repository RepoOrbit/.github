# .github

Organization-level defaults for [RepoOrbit](https://github.com/RepoOrbit).

GitHub reads a few things from a repository with this exact name, and nowhere
else:

| Path | What it does |
|---|---|
| `profile/README.md` | The page shown at `github.com/RepoOrbit` |
| `assets/` | Images that page references |

Two things are worth knowing before editing:

**This repository has to be public** for the profile page to render at all, even
when every other repository in the organization is private. Nothing that is not
meant for a stranger belongs here.

**The profile README's image paths are relative to `profile/`,** so the banner is
referenced as `../assets/banner.svg`. GitHub resolves it; a local Markdown
preview may not.
