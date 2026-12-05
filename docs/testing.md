# Testing

A plugin has two kinds of test, and they answer different questions:

| | answers | runs |
|---|---|---|
| **cases**, `tests/*.case.json` | "handed this, does the app save these clips?" | the built plugin, in the app's own sandbox: its permissions, limits, cooldown, switches and titles |
| **unit tests**, in your language | "does this function read this line right?" | your code alone, natively, in milliseconds |

Use both. A unit test is where you work out the parsing; a case is the only
thing that proves the app would do what you meant, because the title, the
cooldown and the permissions are `source.json`'s, not your code's.

## Cases

```sh
achievehaus-plugin test          # build, then every case
achievehaus-plugin test log      # one case, by its file's name
achievehaus-plugin test --no-build
```

One line per case, and the difference when one fails; a non-zero exit when
any does. Every project starts with a case for its starting code.

A case is what the plugin is handed and what it must say back. The `log`
detector's own:

```json
{
  "about": "An unlock in the log is a clip; a second one inside the 2 s cooldown is not.",
  "feed": ["noise", "Achievement unlocked: Welcome to Bayview", "Achievement unlocked: Second"],
  "expect": [
    { "title": "Welcome to Bayview", "event": "unlock", "chain": null,
      "vars": { "kind": "unlock", "name": "Welcome to Bayview", "title": "Welcome to Bayview" } }
  ]
}
```

What you hand it depends on what the plugin reads:

| the plugin reads | hand it | |
|---|---|---|
| a log file | `feed` | lines appended to a scratch log its `path` setting is pointed at |
| a local HTTP API | `http` | canned answers per URL, served by the kit on this machine |
| a launcher's folders (a resolver) | `library` | the files, by path |
| the screen | `sighting` | a folder of frames beside the case |
| a clip (an action) | `clip` | a file beside the case |
| a page | `page`, `press` | which page to draw and which buttons to press |

`settings` sets the plugin's settings for the case. Every key, with an
example for each role, is in [the guide](authoring.md#testing-your-plugin).

### Writing a case without typing its `expect`

`expect` is exactly what `run --json` prints, so let the plugin write it:

```sh
achievehaus-plugin run --json --for 10 --feed lines.txt
```

Each line it prints is one clip. Read them, and when they are what you
meant, they are the case's `expect`. When they are not, you have found the
bug before writing the test.

### The loop while you change the plugin

1. Write the case for what you want (a new event, a line the plugin should
   ignore) and watch it fail: `achievehaus-plugin test <name>`.
2. Change `source.json` and the code.
3. `achievehaus-plugin test` until every case passes, the old ones included.

Two things that surprise people:

- **A case runs in real time.** `check` is called every `every_secs`, as in
  the app, because the cooldown is the app's own clock. A case with two
  checks takes about one period; keep `every_secs` small while developing.
- **Each case starts fresh**, with an empty state folder, so no case depends
  on the one before it. `run` keeps its state between runs; `run --fresh`
  empties it.

Never delete or loosen a case to get a green run. A case that fails after a
change is the plugin no longer doing something it promised.

## Unit tests

Keep the reading apart from the watching: one plain function that takes a
line (or a JSON answer) and returns an event or nothing, and a `check` that
only fetches and calls it. The plain function needs no file, no app and no
sandbox to test.

**Rust.** `cargo test` runs natively, and the template already has both
kinds of unit test: the pure function, and the detector itself over a real
temporary file.

```rust
/// One line of the log, read. Kept apart from the file so it is tested
/// without one.
fn unlock(line: &str) -> Option<ClipEvent> {
    let name = line.strip_prefix("Achievement unlocked: ")?.trim();
    (!name.is_empty()).then(|| ClipEvent::new().var("name", name))
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn an_unlock_line_is_an_event_and_anything_else_is_not() {
        assert_eq!(unlock("Achievement unlocked: Welcome").unwrap().value("name"), Some("Welcome"));
        assert!(unlock("Loaded level 3").is_none());
    }

    #[test]
    fn a_line_written_after_start_is_reported() {
        let dir = tempfile::tempdir().unwrap();
        let log = dir.path().join("game.log");
        std::fs::write(&log, "Achievement unlocked: Before we started\n").unwrap();
        let settings = Settings { log_path: log.to_string_lossy().into_owned() };
        let mut plugin = Unlocks::start(settings, &Context::new(Default::default())).unwrap();

        let mut out = ClipEvents::new();
        plugin.check(&mut out).unwrap();
        assert!(out.is_empty(), "the log's history is not news");
    }
}
```

`ClipEvents::new()` is an empty list you hand to `check` and then read:
`out.len()`, `out[0].value("name")`. The crate must stay
`crate-type = ["cdylib"]`.

**TypeScript.** `npm run typecheck` runs `tsc`, and the project's workflow
runs it on every push. The template sets up no test runner: put the reading
in functions that import nothing from the SDK, and test those with the
runner you already use.

**JavaScript, C#, C.** No unit-test setup comes with the template; the same
advice holds, and the cases are what holds the built plugin. In C#,
`ClipFile.FromBytes(...)` makes a clip file for a test that calls an
action's `Run` itself.

## What runs where

| | on your machine | in the pipeline |
|---|---|---|
| cases | `achievehaus-plugin test` | every push, and before every release |
| unit tests | `cargo test`, `npm run typecheck` | every push (Rust and TypeScript) |
| would the app load it? | `achievehaus-plugin check` | every push |

Next: [the pipeline](ci.md).
