# package-name

One sentence on what this code does, for whom.

- Reference repository: `https://gitlab.in2p3.fr/artifact-network/<subgroup>/<repo>`
- Mirrors (read only, never push there): `https://github.com/artifact-network/<repo>`
- Release archive: Zenodo DOI `<concept DOI, after the first release>`

## Install

```sh
uv sync
```

## Use

```sh
uv run python -c "import package_name; print(package_name.__version__)"
```

## Develop

```sh
uv run pytest
uvx ruff check . && uvx ruff format --check . && uvx pycodestyle --exclude=.venv,.git,__pycache__,build,dist .
```

Work on a branch, open a merge request on the reference repository. Release tags `vMAJOR.MINOR[.PATCH]` go on `main` only; the CI then publishes `main` and the tag to the public mirror.

## Cite

See `CITATION.cff`.

## Start a new repository from this template

```sh
git clone --depth 1 https://gitlab.in2p3.fr/artifact-network/commons/project-template.git my-repo
cd my-repo && rm -rf .git && git init -b main
```

Then:

1. Rename `src/package_name/` and every `package-name` / `package_name` in `pyproject.toml`, `README.md`, `CITATION.cff` and `tests/`.
2. Fill the reference, mirror and DOI lines above, and the authors in `CITATION.cff`.
3. Add the `LICENSE` file of the project and its SPDX identifier as `license:` in `CITATION.cff`.
4. Create the project on the reference host, push, then set the CI variables of the public mirror (see `artifact-network/commons/ci-templates`), protect `v*` tags, and switch CI/CD off on every GitLab mirror.
5. Delete this section.
