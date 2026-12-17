# 🧰 freva-forge tool template

The [Copier](https://copier.readthedocs.io) template every
[freva-forge](https://github.com/freva-forge) tool is made from: a manifest,
a [pixi](https://pixi.sh) environment, an example that works on lon/lat and
HEALPix data, tests on [shared sample data](https://github.com/freva-forge/sample-data),
CI, a licence and pre-commit hooks.

> [!NOTE]
> 🚧 freva-forge is a prototype; this template will change. That's what
> `copier update` is for.

## A new tool

You don't need this to contribute a tool: copy `tools/example/` in
[staged-tools](https://github.com/freva-forge/staged-tools) instead. To
start one on your own computer:

```console
pipx install copier          # or: pip install copier
copier copy gh:freva-forge/tool-template my-tool
cd my-tool
pixi run -e test check       # needs pixi: https://pixi.sh
pixi run -e test test
```

Copier asks for the tool's name, a summary, you, the maintainers (GitHub
handles) and a licence (MIT unless you choose another).

## What a tool gets

| File | Follows the template? | What |
|---|---|---|
| `freva-tool.toml` | no, it's yours | the manifest |
| `pixi.toml`, `pixi.lock` | no | the environment |
| `src/`, `tests/` | no | the code and its tests (an example to start from) |
| `README.md` | no | written once |
| `.github/workflows/ci.yml` | yes | check, test, and on a tag: tag = version |
| `.github/workflows/bot.yml` | yes | passes `@freva-forge-admin, please …` on to the bot |
| `.github/ISSUE_TEMPLATE/` | yes | issue forms: bug, idea, "🤖 Use a bot command" |
| `LICENSE`, `forge.toml` | yes | the licence, the maintainers |
| `.pre-commit-config.yaml`, `.gitignore` | yes | |

Files that follow the template come up to date when a tool's maintainers
ask: `@freva-forge-admin, please rerender` in an issue, and the bot opens
a pull request (`copier update`). Your own files are never touched.
`please update` also updates `pixi.lock`, `please check` runs the checks
and tests. Nothing runs on a schedule.

## Changing the template

Open a pull request here. The CI makes a tool from the template and runs
its checks and tests, so a change that breaks tools fails here first.
Renovate keeps the template's actions (pinned to commits) and pre-commit
hooks up to date; tools get them with their next rerender.

## Licence

The template itself is [MIT No Attribution](LICENSE): what it puts into
a tool comes with no strings. Each tool picks its own licence when it's
made (MIT by default; BSD-3-Clause, Apache-2.0 or GPL-3.0 on request).
