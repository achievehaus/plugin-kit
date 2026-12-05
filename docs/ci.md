# The pipeline

Every project `achievehaus-plugin new` makes comes with a GitHub Actions
workflow, `.github/workflows/plugin.yml`. Push the project to a GitHub
repository and it runs: there is nothing to write, and for building and
testing there is nothing to configure.

```sh
cd my-plugin
git init && git add -A && git commit -m "A plugin"
gh repo create my-plugin --private --source . --push
```

(Or make the repository on github.com and push to it. A private repository
works the same.)

## What it does

It runs on every push to `main`, every pull request, every `v*` tag, and by
hand (Actions, Plugin, Run workflow). One job, on GitHub's Linux runner:

| step | what it runs | fails when |
|---|---|---|
| your language's toolchain | Rust with `wasm32-wasip2`, Node 22, .NET 10 or wasi-sdk | |
| Install the plugin kit | `uses: achievehaus/plugin-kit@v<version>`: the same kit as on your machine, at the version that made the project | |
| Build and check | `achievehaus-plugin check` | the app would not load the folder |
| Test | `achievehaus-plugin test --no-build` | a case in `tests/` no longer passes |
| Tests / Type check | `cargo test` (Rust), `npm run typecheck` (TypeScript) | a unit test or the types fail |
| Pack | `achievehaus-plugin pack` | |
| upload-artifact | keeps `dist/<id>/`, the folder that ships, on the run's page | |

So a green run means the same as green on your machine, with no step of its
own: if `check` and `test` pass locally they pass here. Download the artifact
from a run's page to hand a build to someone: it unzips into a `plugins`
folder ([Getting started](getting-started.md#5-try-it-in-the-app)).

A `v*` tag's run goes on, after the same checks:

| step | what it does |
|---|---|
| Which Workshop item the tag releases to | refuses a tag that is not `v` + `source.json`'s version; picks the pre-release item for a `-pre.<n>` version |
| GitHub release | attaches `<id>-<version>.zip` to a release of the tag |
| Publish to the Steam Workshop | `uses: achievehaus/plugin-kit/workshop@v<version>`: uploads `dist/<id>/` as a new version of your item |

Those need a little setup, once: [Publishing](publishing.md). Until it is
done, a tag's run still builds, tests and makes the GitHub release, and stops
at the upload saying what is missing.

## What it needs from you

Nothing, to build and test. To publish, in the repository's Settings, Secrets
and variables, Actions:

| kind | name | what it is |
|---|---|---|
| variable | `WORKSHOP_ITEM_ID` | your Workshop item's number |
| variable | `WORKSHOP_PREVIEW_ITEM_ID` | optional: a second, unlisted item that pre-releases go to |
| secret | `STEAM_USERNAME` | the Steam account that uploads |
| secret | `STEAM_CONFIG_VDF` | that account's SteamCMD session, base64 |

With the `gh` CLI, from the project's folder:

```sh
gh variable set WORKSHOP_ITEM_ID --body 1234567890
gh secret set STEAM_USERNAME --body my-steam-account
gh secret set STEAM_CONFIG_VDF < config.vdf.b64
```

How to make the item and the session: [Publishing](publishing.md).

## When a run is red

Open the run and read the failed step; the kit's errors are sentences.

| it says | do |
|---|---|
| a case's difference, under **Test** | run `achievehaus-plugin test <name>` locally: it is the same run. Fix the plugin, or the case if what it promises changed |
| `check` refused the folder | run `achievehaus-plugin check` locally; it names the key in `source.json` |
| "the tag is v0.2.0, but source.json says 0.1.0" | set `version` in `source.json`, commit, and tag that commit |
| "no Workshop item id" | set the variable `WORKSHOP_ITEM_ID` |
| "STEAM_USERNAME and STEAM_CONFIG_VDF are not set" | set the two secrets |
| a SteamCMD login error at the upload | the session expired: make it again ([Publishing](publishing.md#3-give-the-pipeline-a-steam-session)) and set the secret again, then re-run the job |

Passing locally and failing here usually means a file that is not committed
(a case's frames, a card's picture), or a path that only exists on your
machine in a case.

## Changing it

The workflow is yours to edit. Three things worth knowing first:

- **Keep the job on Linux.** The Workshop upload runs only there.
- **The kit's version appears three times**: the two `uses:` lines
  (`achievehaus/plugin-kit@v<version>` and `.../workshop@v<version>`) and the
  `version:` under the first. Moving to a newer kit is changing those and the
  SDK dependency in your project to the same number, then running
  `achievehaus-plugin test`.
- **A tag publishes.** If you add a step that must pass before a release, put
  it before "Which Workshop item the tag releases to".

Next: [Publishing](publishing.md).
