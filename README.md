# pixi-starters

A [pytemplate-uv](https://github.com/yuxuzi/pytemplate-uv) template pack for people who
use [pixi](https://pixi.sh/). Each project it makes has one `pyproject.toml` that works
with pixi (Python and tools from conda-forge) and with uv, so a team can mix both.

## Profiles

- **cli**: a Typer command-line app with two subcommands, `--version`, and CliRunner tests.
- **library**: a typed library for PyPI with `py.typed`, a small `__all__` API, and a changelog.

Every project gets:

- `[tool.pixi.workspace]` with conda-forge and the four common platforms.
- The project itself installed editable as a PyPI dependency, and a `dev` feature from
  `[dependency-groups]`.
- `pixi run lint`, `format`, `format-check`, `typecheck`, `test`, and `check` (all four checks).
- The same checks with `uv run`, so nothing changes for uv users.
- A GitHub Actions workflow with a uv job and a pixi job.
- An `AGENTS.md` that tells coding agents to use whichever tool the project's lock file shows.

## Create a project

```bash
uvx pytemplate-uv@latest create my-app -p cli -t https://github.com/yuxuzi/pixi-starters --template-ref v1.0.0
cd my-app
pixi run check
```

Use `-p library` for the library profile.

## Notes

- Lifecycle commands in `profile.toml` are uv commands, because `pytemplate-uv pack check`
  runs only uv. The pixi path is tested in this pack's own checks.
- Dependencies go in `[project.dependencies]`, so `pixi add --pypi` and `uv add` edit the
  same list.
- Ruff skips `.pixi/` through `extend-exclude`, and `.pixi/` is in `.gitignore`.

This pack is maintained by the author of pytemplate-uv. Issues and pull requests are welcome.
