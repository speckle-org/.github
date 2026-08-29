# Contributing

This is the organisation-wide default. **A repository's own
`CONTRIBUTING.md` overrides this file completely** — where one exists, read
that instead. What follows is the part that is true everywhere.

## Before you build it

Every Speckle repository is private and small. Discuss a change before you
write it: an issue, or a direct conversation. A pull request is a bad place to
discover that a shape was going to move next week anyway.

## The contract comes first

The object model lives in exactly one place —
[`speckle-spec`](https://github.com/speckle-org/speckle-spec) — and the emitted
JSON Schemas are normative. If your change alters the shape of an object:

1. Change `speckle-spec` first, in its own pull request.
2. Re-emit the schemas.
3. Bump the consumers in dependency order, not alphabetically.

No repository keeps its own copy of a contract. A copy that can go stale is a
copy that will.

## Branches and commits

Branch from `main`. Never commit to `main` directly.

```
feat/…   fix/…   chore/…   docs/…   refactor/…   test/…
```

Commit with [Conventional Commits](https://www.conventionalcommits.org). The
release tooling reads them, so the prefix decides the next version number:

```
feat(canon): resolve traits at a timeline point
fix(sdk): retry a 429 from the control plane
docs(engine): correct the port table
```

Do not bump a version by hand in a feature pull request. Releases are
tag-driven and cut by the maintainer.

## Before you open the pull request

Run the same gate CI runs — each repository's `README.md` names it, because it
differs by language. Paste the output into the pull request rather than
asserting that it passed.

Then say three things: what changed, why, and how you verified it. The pull
request template asks for exactly that.

## Review

One approving review from a code owner. Keep the pull request small enough
that a reviewer can hold all of it in their head; if you cannot describe it in
a paragraph, it is two pull requests.

## Documentation

Documentation follows code; it never leads it. If your change moves a public
surface, update the `README.md` in the same pull request. If it moves a seam
*between* repositories, update the matching page in
[`speckle-docs`](https://github.com/speckle-org/speckle-docs) too.

## Style

The house voice, which the repository READMEs already set:

- Tables for anything enumerable, prose for anything that needs a reason.
- ASCII diagrams, not images. They diff, and they cannot drift from a source
  file someone exported them from.
- Say what a thing does **not** do. That is the most useful half.
- Second person for instructions, present tense for behaviour.
- No marketing adjectives. Nothing is powerful, seamless or robust.
