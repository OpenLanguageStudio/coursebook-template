# Open Language coursebook template

The template every Open Language coursebook is built from. It holds the files that are the same in every language repository, so that each coursebook is checked, built, explained and reported on in the same way. It is a [Copier](https://copier.readthedocs.io/) template: Copier creates a new coursebook from it, and brings existing coursebooks up to each new release.

## What it holds

**Shared files.** These are the same in every coursebook, apart from the language's name. A change here reaches every coursebook at its next update.

- `README.md`, `AGENTS.md`, `LICENSE`
- `conf.py`, the Sphinx configuration
- `pyproject.toml`, which pins the `open-language` release every coursebook is checked and built with
- `.gitignore`, `.vscode/tasks.json`
- `.github/`: the issue forms, the Content checks workflow and the Template update workflow

**Starting files.** These are created once for a new coursebook and then belong to it. An update never touches them.

- `index.md`, `glossary.md`
- `open-language.yml`, `glossary-terms.yml`, `track-tags.yml`
- `standards/writing-<code>.md`, the language's own writing rules
- `.ol-validate-baseline`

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

Two values in `copier.yml` are not questions, and are the same for every coursebook: `engine_release`, the `open-language` release, and `coursebooks`, the list of published coursebooks in every README. A change to either reaches every coursebook at its next update.

## Starting a new coursebook

```sh
uvx copier copy --trust gh:OpenLanguageStudio/coursebook-template <slug>
cd <slug>
uv sync
```

Then write the Glossary entries and the first level, following `uv run ol templates`. `uv run ol check` passes once every term on the shared list has a glossary entry.

The new repository needs, before its first update runs:

- an environment named `template-update`, limited to the `main` branch,
- the variable `OPEN_LANGUAGE_BOT_APP_ID` and, in that environment, the secret `OPEN_LANGUAGE_BOT_PRIVATE_KEY`, for the Open Language bot,
- the same branch ruleset and merge settings as the other coursebooks: squash merges only, branches deleted after merging, the Content checks required, and one approving review from someone other than the author.

## Keeping coursebooks up to date

Each coursebook runs its Template update workflow every Monday, or by hand from its Actions tab. When a newer release of this template exists, the workflow opens a pull request that brings the shared files up to it. A shared file that was also changed in the coursebook is merged line by line. Where both changed the same lines, the pull request opens as a draft and lists the files with conflict markers to resolve.

When the new release needs pages changed, Content checks fails on that pull request. The page changes are pushed to its branch, so the engine, the shared files and the pages move in one pull request.

A coursebook can be updated by hand too:

```sh
uvx copier update --trust --defaults
uv lock
```

`--trust` lets the release's migrations run: the steps that rename a starting file, so that the coursebook's own text moves with it.

## Releasing a change

Coursebooks only take tagged releases, and the Release workflow tags them. Every merge that changes `copier.yml` or `template/` is released: a minor release when `copier.yml` changed, a patch release otherwise.

When `open-language` publishes a release, the Engine release workflow opens a pull request that moves `engine_release` to it. Merging that pull request releases the template, and every coursebook gets its update pull request.

**Never rename or remove a starting file without a migration.** Copier deletes a file from every coursebook when the template stops producing it, with the coursebook's own text in it. Add a step under `_migrations` in `copier.yml` that moves the file first, as v0.2.0 does for `terminology.md`.

## Licence

The template is licensed under [CC BY-SA 4.0](LICENSE), the licence of the coursebooks it creates.
