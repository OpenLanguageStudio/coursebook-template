# Open Language coursebook template

The template every Open Language coursebook is built from. It holds the files that are the same in every language repository, so that each coursebook is checked, built, explained and reported on in the same way. It is a [Copier](https://copier.readthedocs.io/) template: Copier creates a new coursebook from it, and brings existing coursebooks up to each new release.

## What it holds

**Shared files.** These are the same in every coursebook, apart from the language's name. A change here reaches every coursebook at its next update.

- `README.md`, `AGENTS.md`, `LICENSE`
- `conf.py`, the Sphinx configuration
- `.gitignore`, `.vscode/tasks.json`
- `.github/`: the issue forms, the Content checks workflow and the Template update workflow

**Starting files.** These are created once for a new coursebook and then belong to it. An update never touches them.

- `index.md`, `terminology.md`
- `open-language.yml`, `glossary-terms.yml`, `track-tags.yml`
- `standards/writing-<code>.md`, the language's own writing rules
- `pyproject.toml`, which pins the `open-language` release, and `.ol-validate-baseline`

Articles are never part of the template.

## Questions

| Question | Example | Used for |
|---|---|---|
| `language` | German | Titles, README, issue forms |
| `language_code` | de | The writing-rule codes (`DE-W1`) and `standards/writing-de.md` |
| `slug` | german | Repository name and site address, `german.openlanguage.studio` |
| `prose_language` | English | The language headings, explanations and translations are written in |
| `levels` | a1, a2, b1, b2 | The levels named in the README and AGENTS.md |
| `coverage_detail` | from the first words to formal and precise German | Optional words after the levels in the README |
| `custom_roles` | noun, verb, …, dativ, akk | The marking roles `conf.py` declares |
| `engine_version` | v0.36.0 | The `open-language` release a new coursebook starts on |

The list of published coursebooks in every README is kept in `copier.yml`, under `coursebooks`. Adding a language there adds it to every README at the next update.

## Starting a new coursebook

```sh
uvx copier copy --trust gh:OpenLanguageStudio/coursebook-template <slug>
cd <slug>
uv sync
```

Then write the Terminology entries and the first level, following `uv run ol templates`. `uv run ol check` passes once every term on the shared list has a glossary entry.

The new repository needs, before its first update runs:

- an environment named `template-update`, limited to the `main` branch,
- the variable `OPEN_LANGUAGE_BOT_APP_ID` and, in that environment, the secret `OPEN_LANGUAGE_BOT_PRIVATE_KEY`, for the Open Language bot,
- the same branch ruleset and merge settings as the other coursebooks: squash merges only, branches deleted after merging, the Content checks required, and one approving review from someone other than the author.

## Keeping coursebooks up to date

Each coursebook runs its Template update workflow every Monday, or by hand from its Actions tab. When a newer release of this template exists, the workflow opens a pull request that brings the shared files up to it. A shared file that was also changed in the coursebook is merged line by line. Where both changed the same lines, the pull request opens as a draft and lists the files with conflict markers to resolve.

A coursebook can be updated by hand too:

```sh
uvx copier update --defaults
```

## Releasing a change

Coursebooks only take tagged releases. Merge the change, then tag `main` with the next version (`v0.1.1` for a fix, `v0.2.0` for a new shared file or question) and push the tag. Every coursebook picks it up at its next update.

## Licence

The template is licensed under [CC BY-SA 4.0](LICENSE), the licence of the coursebooks it creates.
