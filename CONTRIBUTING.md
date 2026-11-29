# Contributing

Every issue is judged against the bar in [`SCOPE.md`](./SCOPE.md). Read it first.

## Where each request goes

| You have | Go to |
| --- | --- |
| A bug in a skill | [Bug issue](https://github.com/mattpocock/skills/issues/new?template=bug.yml) |
| A change to an existing skill | [Idea or feedback issue](https://github.com/mattpocock/skills/issues/new?template=idea.yml) |
| A question, or "how do I...?" | [Discussions: Q&A](https://github.com/mattpocock/skills/discussions/categories/q-a) |
| An idea for a new skill, or a skill to donate | [Discussions: Ideas](https://github.com/mattpocock/skills/discussions/categories/ideas) |
| Support for another harness or issue tracker | [Discussions: Ideas](https://github.com/mattpocock/skills/discussions/categories/ideas), after you read [`.out-of-scope/`](./.out-of-scope) |

Pull requests are open to collaborators only, so describe the fix in an issue instead.

## Branch names

Name each new pull request branch `<type>/<short-description>`. Choose the prefix that matches the main purpose of the change. Write the description in lowercase, using hyphens between words.

| Prefix | Use for | Example |
| --- | --- | --- |
| `feat/` | New skills or capabilities | `feat/add-review-skill` |
| `fix/` | Corrections to existing behavior | `fix/resolve-tracker-remote` |
| `chore/` | Repository setup, dependencies, or maintenance | `chore/repository-workflow` |
| `docs/` | Documentation changes | `docs/explain-triage-labels` |
| `refactor/` | Internal restructuring that preserves behavior | `refactor/share-manifest-reader` |
| `test/` | Test coverage | `test/check-plugin-metadata` |
| `ci/` | Build and CI workflows | `ci/validate-skill-links` |

Release automation manages its own branch names.

## Issues written with AI

Agents are welcome to help, but you post the issue, so you own it:

- **One problem per issue.** Several findings from one session are several issues, or none.
- **Short.** If it does not fit on one screen, cut it.
- **Repro first.** The steps that show the problem come before any analysis.
- **No pasted specs.** No full proposals, plans, or rewritten `SKILL.md` files. Describe the problem; the fix is ours to design.
- **Not your project's issues.** If your agent files the specs or tickets for your own project here, it has the wrong repo. Run `/setup-matt-pocock-skills` in your project.
