# Getting started

From nothing to a plugin of your own running in your Achievehaus. You need
Achievehaus installed (it is on Steam) and a terminal.

## 1. Install the kit

Download `achievehaus-plugin` for your OS from
[the latest release](https://github.com/achievehaus/plugin-kit/releases/latest)
and put it on your `PATH`.

**Windows** (PowerShell). Open a new terminal afterwards, so it sees the new
`PATH`:

```powershell
$dir = "$env:LOCALAPPDATA\achievehaus-plugin-kit"
New-Item -ItemType Directory -Force $dir | Out-Null
Invoke-WebRequest https://github.com/achievehaus/plugin-kit/releases/latest/download/achievehaus-plugin-x86_64-windows.zip -OutFile "$dir\kit.zip"
Expand-Archive -Force "$dir\kit.zip" $dir
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";$dir", "User")
```

**macOS** (Apple silicon) and **Linux** (x86_64), into `~/.local/bin`, which
must be on your `PATH`:

```sh
mkdir -p ~/.local/bin
# macOS
curl -L https://github.com/achievehaus/plugin-kit/releases/latest/download/achievehaus-plugin-arm64-macos.tar.gz | tar -xz -C ~/.local/bin
# Linux
curl -L https://github.com/achievehaus/plugin-kit/releases/latest/download/achievehaus-plugin-x86_64-linux.tar.gz | tar -xz -C ~/.local/bin
```

Then, anywhere:

```sh
achievehaus-plugin --version
```

## 2. Install your language's toolchain

| language | you need |
|---|---|
| **Rust** (recommended: the smallest and fastest plugins) | [Rust](https://rustup.rs), then `rustup target add wasm32-wasip2` |
| **TypeScript**, **JavaScript** | Node.js 22.20+ or 24.12+ |
| **C#** | the .NET 10 SDK; builds on Windows and Linux, not macOS |
| **C** | CMake 3.24+ (and Ninja on Windows) and [wasi-sdk](https://github.com/WebAssembly/wasi-sdk/releases) |

You do not have to get this right by hand: `achievehaus-plugin doctor`, run
inside a project, says what is missing and how to install it.

## 3. Make a plugin

```sh
achievehaus-plugin new my-plugin     # asks for the language and what it does
cd my-plugin
achievehaus-plugin doctor            # is the toolchain installed?
achievehaus-plugin test              # build it and hold it to its cases
achievehaus-plugin run --for 30      # build it and watch what it would clip, for 30 s
```

`new` asks what it is not told. To skip the questions (or in a script, where
it cannot ask), say it all:

```sh
achievehaus-plugin new my-plugin --lang rust --role detector --example log
```

`--role` is what the plugin does. Most plugins are a **detector**:

| role | what it does | starts as |
|---|---|---|
| `detector` | is asked every few seconds what happened, and answers with clip events | `--example basic` (the structure, nothing implemented), `log` (follows a log file) or `api` (asks a local HTTP API) |
| `screen` | reads a region of the game's picture when it changes | a kill-feed reader |
| `action` | does something with a finished clip | a YouTube uploader |
| `resolver` | lists a launcher's installed games | a launcher's installs, from the registry |
| `page` | a page of its own in the app | a stat and a button; comes with another role |

The project is yours from here: an ordinary project in your language that
depends on the published SDK (`achievehaus-sdk` on crates.io,
`@achievehaus/plugin` on npm, `Achievehaus.Plugin` on NuGet, or the C SDK
from a release here), plus:

| file | what it is |
|---|---|
| `source.json` | everything the app shows about the plugin (its name, its settings, the titles of its clips) and everything it may reach. Your editor completes and documents it. |
| your code | `start` once, then `check` every few seconds, emitting a clip event for each thing that happened |
| `tests/*.case.json` | what the plugin is handed and what it must say back; `achievehaus-plugin test` runs them |
| `README.md` | the project's own: its roles, how they are called, how to publish |
| `AGENTS.md` | the same loop and the rules, for a coding agent working in the project |

## 4. The loop

```sh
achievehaus-plugin test      # after every change
achievehaus-plugin run       # see it live: one line per clip the app would save
achievehaus-plugin check     # would the app load this folder?
```

`run` loads the plugin exactly as the app does: the same sandbox, the same
limits, the same permissions, cooldown and titles. `--set key=value` sets one
of its settings, `--feed lines.txt` appends lines to the log a log detector
follows, `--json` prints one JSON object per clip, which is the shape a test
case's `expect` holds.

## 5. Try it in the app

```sh
achievehaus-plugin install --to "<the app's plugins folder>"
```

The plugins folder is `plugins`, in the folder Achievehaus is installed in:
in Steam, right-click Achievehaus, **Manage**, **Browse local files**. Make
the folder if it is not there. Then restart Achievehaus: the plugin has a
row of its own on the Detectors page, with its settings and its log. A folder
you placed yourself runs without being asked about; only a plugin installed
from the Steam Workshop asks for approval first.

`install` checks the plugin, copies what ships and keeps the settings you
already chose in the app. Run it again after each change you want to see
there.

## Next

- [Testing](testing.md): hold the plugin to what it promises while you change it.
- [The pipeline](ci.md) and [Publishing](publishing.md): get it to other people.
- [The guide](authoring.md) is where every `source.json` key and every
  role is written down.
