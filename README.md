![Achievehaus and the Steam Workshop](docs/banner.png)

# Build a plugin for Achievehaus

[![Achievehaus on Steam](https://img.shields.io/badge/Achievehaus-on%20Steam-1b2838?logo=steam)](https://store.steampowered.com/app/5406160/)
[![Steam Workshop](https://img.shields.io/badge/Steam%20Workshop-plugins-1b2838?logo=steam)](https://steamcommunity.com/app/5406160/workshop/)
[![The kit](https://img.shields.io/github/v/release/achievehaus/plugin-kit?label=kit)](https://github.com/achievehaus/plugin-kit/releases/latest)
[![crates.io](https://img.shields.io/crates/v/achievehaus-sdk?label=Rust)](https://crates.io/crates/achievehaus-sdk)
[![npm](https://img.shields.io/npm/v/%40achievehaus%2Fplugin?label=TypeScript)](https://www.npmjs.com/package/@achievehaus/plugin)
[![NuGet](https://img.shields.io/nuget/v/Achievehaus.Plugin?label=C%23)](https://www.nuget.org/packages/Achievehaus.Plugin)


Achievehaus records your game in the background and saves a clip when
something worth keeping happens. **A plugin is how it learns what "worth
keeping" means in your game.**

Your game writes a line to a log when you win. It has a local API that knows
about every kill. It shows a kill feed in the corner of the screen. You know
where to look, so you write the few lines that look there, and Achievehaus
does everything else: it records, cuts the clip around the moment, titles it
and files it.

This is the heart of one, in Rust:

```rust
fn check(&mut self, out: &mut ClipEvents) -> Result<()> {
    for line in self.log.new_lines()? {
        if let Some(name) = line.strip_prefix("Achievement unlocked: ") {
            out.emit(ClipEvent::new().var("name", name));
        }
    }
    Ok(())
}
```

The kit writes the rest of the project for you, tests included.

## What you can build

- **A detector**: clip a kill, a win, an unlock, by reading a game's log or
  its local API.
- **A screen reader**: clip what the game only shows on screen, like a line
  in the kill feed.
- **An action**: do something with a finished clip, like uploading it.
- **A resolver**: teach Achievehaus the games a launcher has installed.
- **A page of your own** in the app: tonight's stats, a match history.

Write it in **Rust, TypeScript, JavaScript, C# or C**. It runs on every OS
Achievehaus does, in a sandbox that reaches only what you ask for, and it
ships to other players through the
[Steam Workshop](https://steamcommunity.com/app/5406160/workshop/).

## Five minutes to a running plugin

1. Download `achievehaus-plugin` for your OS from
   [the latest release](https://github.com/achievehaus/plugin-kit/releases/latest)
   and put it on your `PATH`
   ([the commands](docs/getting-started.md#1-install-the-kit)).

2. Make a plugin and run it:

   ```sh
   achievehaus-plugin new my-plugin     # asks for the language and what it does
   cd my-plugin
   achievehaus-plugin doctor            # checks your toolchain, and says how to fix it
   achievehaus-plugin test              # builds it and runs its tests
   achievehaus-plugin run --for 30      # shows each clip the app would save
   ```

That is one executable and nothing to clone. `run` loads your plugin exactly
as the app does, so what works here works there.

## Where to go next

| | you end with |
|---|---|
| [Getting started](docs/getting-started.md) | the kit installed, a plugin that runs, and that plugin in your own Achievehaus |
| [Testing](docs/testing.md) | tests that hold the plugin to what it promises while you change it |
| [The pipeline](docs/ci.md) | the GitHub Actions workflow your project comes with, understood and green |
| [Publishing](docs/publishing.md) | your plugin on the Steam Workshop, and a release that is one `git tag` |
| [The guide](docs/authoring.md) | the reference: every role, every `source.json` key, cards, pages, permissions |

Do you work with a coding agent? Every project the kit makes has an
`AGENTS.md` that tells the agent the loop, the rules and where these pages
are. Open the project and ask.

## In this repository

- [Releases](https://github.com/achievehaus/plugin-kit/releases): the kit for
  Windows, macOS and Linux, and the C SDK.
- Two GitHub Actions your project's workflow uses:
  `achievehaus/plugin-kit@v<version>` installs the kit, and
  `achievehaus/plugin-kit/workshop@v<version>` uploads a release to the Steam
  Workshop.

This page and `docs/` are released from the Achievehaus repository. A change
made here is overwritten by the next release.
