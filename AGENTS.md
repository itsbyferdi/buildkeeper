# Engineering Agent repository rules

These rules apply to people and agents that work in this repository.

## Language

Use simple English. Use short sentences. Use active voice. Use present tense. Use the same word for the same thing.

## Branch names

Use a work-type prefix and a short kebab-case name.

| Prefix | Use |
| --- | --- |
| `feat/` | Product behaviour |
| `fix/` | A defect |
| `chore/` | Configuration, tools, dependencies, or maintenance |
| `docs/` | Documentation only |
| `refactor/` | An internal change with no behaviour change |
| `test/` | Tests only |
| `release/` | Release stabilisation |

Do not use an agent or tool name as the prefix.

## Commit and pull request titles

Use `Thing: message`.

- `Thing` is one to three product or code words. Its first letter is a capital.
- `Message` is one sentence. It uses the present tense. It has no final period.
- Use exactly one colon.
- Do not use a work type such as `feat`, `fix`, `chore`, `docs`, `test`, or `refactor` as `Thing`.
- Use the same form for the commit subject and pull request title.

Example:

```text
Repository: initialize Engineering Agent
```

Use simple English in the commit body and pull request body. Explain why the change is necessary.

## Pull requests

Use `.github/pull_request_template.md` for every pull request.

- Record the exact verification command and result.
- Bind verification evidence to the exact commit SHA and merge base.
- Do not reuse verification evidence after the commit changes.
- State every check that did not run.
- Use `None` only when the section is empty.

## Scope

Keep each commit focused on one logical change. Do not combine unrelated cleanup with the requested work.
