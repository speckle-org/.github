# `.github`

The organisation's **public** repository. It does two jobs and no others.

| Path                    | What GitHub does with it                                             |
| ----------------------- | -------------------------------------------------------------------- |
| `profile/README.md`     | Renders on <https://github.com/speckle-org> for anyone, signed in or not |
| `.github/*`             | Supplies **default community health files** to every repository in the organisation that lacks its own |

Everything in this repository is world-readable. Assume anything you add here
is public even though the repositories it serves are not.

## How the defaults cascade

GitHub falls back to this repository per *file*, not per *set*. A repository
that ships its own `SECURITY.md` keeps it and still inherits the issue
templates from here. There is no merging — the nearest file wins outright.

Lookup order inside a repository, then here:

```
<repo>/.github/  →  <repo>/  →  <repo>/docs/  →  speckle-org/.github/.github/  →  …
```

Files that cascade:

| File                              | Serves                                    |
| --------------------------------- | ------------------------------------------ |
| `.github/CODE_OF_CONDUCT.md`      | The Code of Conduct link on every repo      |
| `.github/CONTRIBUTING.md`         | The banner shown when opening an issue or PR |
| `.github/SECURITY.md`             | The **Security** tab                        |
| `.github/SUPPORT.md`              | The *Support* link on new issues            |
| `.github/FUNDING.yml`             | The Sponsor button (deliberately empty)     |
| `.github/ISSUE_TEMPLATE/*`        | The issue picker                            |
| `.github/PULL_REQUEST_TEMPLATE.md`| The pull request body                       |

## What does not cascade

Knowing this saves an afternoon:

- **`LICENSE`** — never inherited. Each repository ships its own.
- **`CODEOWNERS`** — never inherited. Per repository.
- **Workflows** — `.github/workflows/` here runs *for this repository only*.
  Reusable workflows are opt-in: another repository must call them by path.
- **Repository settings** — branch protection, labels, rulesets. Those live in
  organisation settings, not in a file here.
- **Anything in `.github-private`** — that repository serves the member-only
  profile page and nothing else. Health files placed there are inert.

## Changing something

A change here lands on every repository at once, including ones you were not
thinking about — Rust, Python and TypeScript repositories all inherit the same
issue templates. Keep the defaults language-neutral and let each repository
override what it needs to say differently.

Issue templates are validated against the organisation's issue types
(`Task`, `Bug`, `Feature`) and against labels that actually exist in the target
repository. A `type:` or `labels:` value that does not exist is silently
dropped when the issue is created — it does not error, it just does nothing.
