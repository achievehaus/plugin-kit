# Writing a plugin

> This is the app's own guide, published as it is written. The app is
> closed source: a path such as `crates/...`, `docs/...` or
> `sdk/<language>/examples`, an RFC, an issue number (`#292`) and the
> `achievehaus/plugin-*` repositories it calls worked examples name
> things that are not public yet.

Your plugin tells Achievehaus *when* a moment is worth a clip. It watches
something only it knows how to read -- a game's local API, an emulator's log, a
launcher's files -- and reports what happened. The app does the rest: it saves
the clip around that instant, titles it with the words in your
`source.json`, and lets the person switch each kind of event on or off.

Your plugin is two things in one folder: **your code**, written against the SDK
for your language, and **`source.json`**, which says everything the app shows
about your plugin and what it may reach. There is no interface file, no
generated code and no extension to install: the SDK is an ordinary dependency (`npm install`,
Cargo, NuGet, CMake), and `source.json` completes and documents itself in any
editor that reads a `$schema`.

## Start

Download `achievehaus-plugin` for your OS from the kit's releases,
[achievehaus/plugin-kit](https://github.com/achievehaus/plugin-kit/releases),
and put it on your PATH. It is the whole kit: the project it writes depends on
the published SDK for your language (`achievehaus-sdk` on crates.io,
`@achievehaus/plugin` on npm, `Achievehaus.Plugin` on NuGet, or the C SDK from
the same release), at the kit's own version. Nothing else to clone.

```sh
achievehaus-plugin new my-plugin     # asks for the language and what it does
cd my-plugin
achievehaus-plugin doctor            # is the toolchain installed? says how, if not
achievehaus-plugin test              # build it and hold it to its cases
achievehaus-plugin run               # build it and watch what it would clip
```

`new` asks for what it is not told (`--lang`, `--role`, `--example`); on a pipe
or in CI it asks nothing and names the flag instead. `--role` is what your
plugin does, one role or several (`--role detector,page`, or the flag again);
each role's starting code is a file of its own, `source.json` declares exactly
those roles, and every role brings its own cases under `tests/`:

| role | starts as | its cases |
|---|---|---|
| `detector` | `--example basic` (the structure, nothing implemented -- the default), `log` (follows a log file) or `api` (asks a local HTTP API) | `nothing`, `log`, `kills` and `no-match` |
| `screen` | a kill-feed reader: a watch on the feed's corner, and `seen` saying which line is your kill | `kill-feed`, over the frames in `tests/kill-feed/` |
| `action` | a YouTube uploader: "Upload to YouTube" in a clip's menu, the video sent a chunk at a time, and its own page, "YouTube account", for Google's device-flow sign-in (`secrets.set` keeps the token) -- so it plays the page role too | `upload-signed-out` and `account-signed-out`: nobody signed in, which needs no Google account |
| `resolver` | a launcher's installs, from the registry | `none-installed` |
| `page` | "Tonight": a stat read from the state folder, and a button | `tally` |

The app takes some roles together and not others, and so does `new`, in the
same words: a source that watches the screen plays the screen role *instead
of* the detector and acts on no clip; a resolver reaches no network, so it
goes with neither the uploader nor the `api` detector; a page alone shows
nothing (it shows what the other roles keep), so it comes with another role;
and the uploader's sign-in page is its page -- `--role action,page` is the
uploader, with a note. The `.gitignore` it writes names only that language's
build output. `run` loads your plugin as the app does -- same sandbox, same
limits, same cooldown and titles -- and prints a line for every clip the app
would save:

| flag | |
|---|---|
| `--set key=value` | a setting's value (JSON, or else text); an action's own as `--set upload.privacy=public` |
| `--feed lines.txt` | appends these lines, after the first check, to a scratch log your plugin's `path` setting points at |
| `--for 30` | stop after 30 s |
| `--json` | one JSON object per clip on stdout, and nothing else |
| `--fresh` | empty your plugin's state folder (`.achievehaus/state/<id>/`) first, as a fresh install has it |

`run` drives the detector, else the resolver. The other roles need something
handed to them, each by its flag:

| flag | |
|---|---|
| `--sighting <folder>` | the **screen role**: each frame of the folder handed to `seen`, a line for what it came to. A frame is a name: `001.png` is the game window as captured, cut to the watch's region as the app cuts it (and handed as the crop, fitted, when the watch asks for one), and `001.txt` is what the app's OCR read there, a line each. The kit has no OCR and no matcher: every frame is one the watch fired on, the frames as far apart as the watch can fire (its period, or its own `cooldown_secs` when that is longer) so the method's cooldown is the app's, and the app's empty gate holds back a frame that reads nothing and whose crop has not changed. `--watch <id>` picks the watch (default the first), `--every <s>` the spacing |
| `--clip <video>` | the **action role**: `run` on that file, its outcome printed as one line (`{"done": "https://..."}`, `{"skipped": true}`, `{"trim": {...}}`, or `{"failed": "the plugin's words"}`, and `"secret": "set"` when it kept a sign-in -- never the value). `--action <id>` (default the first), `--title`, `--game`, `--duration <s>` (30) and `--moment <s>` (10 s before its end) are the clip's facts, which the app's library would know. A link on no host `source.json` grants, or a `trim` from an action without `"may_trim": true`, is reported: the app would drop or refuse it |
| `--page [id]` | the **page role**: the page (default the first) as the app draws it, as JSON -- the manifest's sections, in its words, over what `view` answered; `--press <action>` presses one of its buttons after (repeatable). A session's panel is asked for the last hour |

A secret is `ACHIEVEHAUS_SECRET_<NAME>` in the environment, a writable one by
its name too; the kit keeps none, and writes none anywhere.

`check` says whether the app would load the folder; `pack` writes the folder
that ships (`dist/<id>/`) and the release file (`dist/<id>-<version>.zip`,
which unzips into a plugins folder); `install --to <plugins folder>` copies it
into an app, keeping the person's settings and saying whether it updated or
downgraded what was there.

`check` and `run` prepare the built plugin on every core and keep what they
prepared in `.achievehaus/cache/` (it ignores itself in git), so `check` then
`run --no-build` of one build prepares it once; every build empties it. A
12 MiB JavaScript plugin:
`check` 2.0 s, the `run` after it 0.15 s (they were 16.7 s and 15.7 s).

## Testing your plugin

`achievehaus-plugin test` holds your plugin to its cases: every
`tests/*.case.json` beside `source.json`, each one what your plugin is handed
and what it must say back. It builds first (`--no-build` skips that), runs each
case through the same loader and loop as `run` -- the app's sandbox, cooldown,
kind switches, filters and titles -- and prints one line per case, with the
difference when one fails; it exits non-zero when any does. `test log` runs one
case by name. Every project `new` makes starts with a case, and its
`plugin.yml` runs `test` after `check` on every push, so your CI and your
machine run the same thing.

A log detector's case (the `log` template's own):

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

| key | |
|---|---|
| `expect` | required: what your plugin must say. A detector's or screen role's case: the events, exactly as `run --json` prints them (`at` included when your plugin says when it happened), in order. A resolver's: installs, `{ "dir", "name", "id", "icon" }`, `null` for what it leaves out. An action's: its one outcome, as `run --clip` prints it. A page's: the drawn page's `sections`, as `run --page --json` prints them, or `[{ "error": "..." }]` when `view` refuses |
| `about` | a sentence: what the case holds your plugin to. Said when it fails |
| `role` | which role the case is for: `detector`, `screen`, `action`, `resolver` or `page`. Default: the one its input says (`sighting` the screen, `clip` the action, `page`/`press` the page), else the detector, else the resolver. Each role's case takes only its own inputs and refuses another's in words |
| `settings` | the method's settings, as `run --set` takes them: `{ "port": 2999 }`; an action's own under its id, `{ "upload": { "privacy": "public" } }`. A key `source.json` does not declare is refused. In a screen, action or page case, a `path` setting left unset points at an empty scratch file, so a log the detector reads does not keep the other roles from loading |
| `feed` | a detector's: lines appended to a scratch log after the first check -- the first `path` setting the case does not set points at it. Or one list of lines per check: `[["a"], ["b", "c"]]` is appended after checks 1 and 2 |
| `http` | a detector's, an action's or a page's: canned answers per URL, which the kit serves on loopback: `{ "http://127.0.0.1:2999/events": { "json": [...] } }`, or a list of answers served in order, the last one repeated. An answer is `{ "json": ... }` or `{ "body": "..." }`, with `status` (200) and `headers` if need be. The URL's authority must be one `source.json` grants, on this machine (`127.0.0.1`, `localhost`, `[::1]`); the kit serves an `https://` one with a certificate nobody signed, so its grant must say `"insecure": true`. A URL the case does not answer is a 404, named when the case fails |
| `checks` | how many times `check` runs. Default: one more than the feed's steps, or the longest list of answers, or 1 |
| `cooldown`, `game` | as `run --cooldown` and `run --game`; an action's `game` is the clip's |
| `secrets` | a `secret` need's value by name, before `ACHIEVEHAUS_SECRET_<NAME>`: fine for a key a loopback fake never checks, never a real one |
| `library` | a resolver's folders: `{ "Launcher/installed.json": "..." }`. Each top-level folder is granted in place of the folders `source.json` grants, and an install under it reads `{library}/Launcher/...` on every machine. The registry is this machine's, as `run`'s is |
| `sighting`, `watch`, `every` | the screen role's: a folder of frames beside the case (`"kill-feed"` is `tests/kill-feed/`), as `run --sighting`, `--watch` and `--every` take them |
| `clip`, `action`, `title`, `duration`, `moment` | the action role's: a video beside the case, as `run --clip` and its flags take it. The file need not be a real video: the action reads its bytes |
| `page`, `press` | the page role's: the page (`""` or absent: the first) and the buttons pressed after drawing it, as `run --page` and `--press` |

The screen role's case of the template:

```json
{
  "about": "Your kill in the feed is a clip; one where you died is not, and a feed with nothing read is not handed in at all.",
  "sighting": "kill-feed",
  "settings": { "me": "Ana" },
  "expect": [
    { "title": "You killed Yuumi", "event": "kill", "chain": null,
      "vars": { "kind": "kill", "title": "You killed Yuumi", "victim": "Yuumi" } }
  ]
}
```

with `tests/kill-feed/001.txt` reading `KILL FEED`, `Ana`, `Yuumi`, a line each,
`002.txt` empty and `003.txt` `KILL FEED`, `Bo`, `Ana`.

Each case starts with an empty `/state`, as a fresh install has it (never
`run`'s, which is kept across runs), so no case depends on the one before it.
A case runs in real time: `check` every `every_secs`, as in the app, so a case
of two checks takes about one period -- the cooldown is the app's own clock, and
a faster one would let through what the app drops. A canned answer stands in
for the API only where your plugin asks a loopback address it was granted; a
public API (`api.example.com`) cannot be answered by a case yet. `pack` ships
`tests/` inside `dist/<id>/` (the app never loads it), so a release's own cases
can be run against a newer app: `achievehaus-plugin test --no-build --path
dist/<id>` (and `check --no-build dist/<id>`) runs a release folder as it
stands -- no project file, the built plugin beside `source.json` -- which
is how the app's CI holds a released plugin to its cases
(`publishing.md`, "The app's CI and the plugins' releases").

## Versions and releases

Your plugin's version is `source.version` in `source.json` -- semver, required
once your plugin ships code, and the only one that counts: `check` warns when
Cargo.toml, package.json or a `.csproj` says something else. The app shows it
on your plugin's page.

Every project has a GitHub Actions workflow (`.github/workflows/plugin.yml`)
that builds, checks and packs your plugin on each push -- on Linux, which is
also where a C# plugin can be built -- and keeps `dist/<id>/` as an
artifact. Plugins ship on the Steam Workshop. To release:

```sh
# set "version": "0.2.0" in source.json, commit, then
git tag v0.2.0 && git push --tags
```

The workflow refuses a tag that is not `v` + source.json's version
(`achievehaus-plugin version --tag v0.2.0` says `release`, or why not), and
uploads `dist/<id>/` -- your `tests/` folder included, which the app never
loads -- as a new version of your plugin's Workshop item. It needs, once: the
item, made by hand **signed in to the account that will own it** (Steam
cannot move an item to another owner; CI only updates it -- an upload with no
item id would make a new item every release), its number in the repository
variable `WORKSHOP_ITEM_ID`, and the secrets `STEAM_USERNAME` and
`STEAM_CONFIG_VDF` (the project's README, "Publishing").

A **pre-release** -- `"version": "0.2.0-pre.1"`, tag `v0.2.0-pre.1` -- goes
to a second, unlisted item that testers subscribe to, numbered in
`WORKSHOP_PREVIEW_ITEM_ID`; any other pre-release part (`-rc.1`) is refused.

Each upload also sets the item's **Workshop tags**, which is how people find a
plugin for the game they play. `achievehaus-plugin tags` prints them, from
source.json alone: `game:<provider>:<id>` for each `applies_to.game`,
`provider:<id>` for each launcher it is about, `role:<role>` for each role
it plays as the app counts them (`detector`, `screen`, `action`, `resolver`,
`page`: a source that watches the screen is `role:screen`, not a detector),
and `api:<n>`. `check` lists them and refuses what Steam
would not take (a comma in a game id, a tag over 255 characters, over 1024
bytes in all). Setting them needs the secret `STEAM_TAGS_KEY`, a publisher key
of the app's that only the `achievehaus` organization's own repositories
have; without it the release still goes out and warns, listing the tags.

**How a person finds your item.** The app's *Find plugins* page (the Detectors
hub's last card, and the couch's settings sidebar) asks the Workshop through
the Steam client, never the web: first for items tagged with the games the
person plays (`game:<provider>:<id>` -- the current game, then the ones
plugins have named while played), ranked by votes; then everything, trending,
or Steam's own search of what they type. A row shows your item's title,
preview, your Steam name, its votes and subscribers, and its `role:` tags in
words. So an item with no `game:` tag (a manifest with no `applies_to.game`)
is found only by search; the preview and title you set on Steam are what the
row draws. What the item asks to read is not in its tags: the approval card
says it once Steam has installed the item (an item the app's own accounts
own runs without one).

The workflow takes the kit (`uses: achievehaus/plugin-kit@v<version>`) and the
Workshop upload (`uses: achievehaus/plugin-kit/workshop@v<version>`) from the
kit's public repository, at the version of the kit that wrote it. To change the
kit version, change those two lines and the SDK dependency to the same number.

## Languages

| | SDK | needs | built plugin |
|---|---|---|---|
| **Rust** (recommended) | [`achievehaus-sdk`](https://crates.io/crates/achievehaus-sdk) | Rust's target for plugins: `rustup target add wasm32-wasip2` | ~100--250 KiB, compiles in 0.3 s |
| **TypeScript**, **JavaScript** | [`@achievehaus/plugin`](https://www.npmjs.com/package/@achievehaus/plugin) | Node.js 22.20+ or 24.12+ | ~12.5 MiB (it embeds a JS engine; every role at once is 35 KiB more than one); `check` compiles it in ~2 s, the app in ~15 s on one core, once per release, in the background when Steam installs it, and loads it from its cache in 0.1 s after that |
| **C#** | [`Achievehaus.Plugin`](https://www.nuget.org/packages/Achievehaus.Plugin) | .NET 10 SDK | ~3--7 MiB (a role it does not play costs nothing); built on Windows and Linux only (below) |
| **C** | [`sdk/c`](https://github.com/achievehaus/plugin-kit/releases/latest) | CMake 3.24+ (and Ninja on Windows), [wasi-sdk](https://github.com/WebAssembly/wasi-sdk/releases), the C compiler for plugins | ~400--470 KiB (wasi-sdk 29) |

Every language has a log detector, an API detector and a resolver template.
A built plugin runs on every OS the app does.

**C#.** One class is your plugin: mark it `[Plugin]`, derive it from
`PluginBase`, and override the method of each role it plays -- `Check` is the
detector, `Seen` the screen, `Run` the action, `Discover` the resolver,
`View` (and `Act`) the page; `Start(settings, context)` runs once per
instance, and `context.Role` says which role that instance is for. The SDK's
generator finds the class when it compiles, so no `[Plugin]` class, two of
them, or one the app cannot make (abstract, generic, no public constructor
taking nothing) is a build error in words (`AH0001`--`AH0003`), and one that
overrides no role a warning (`AH0004`). It reads `source.json` too: a role it
declares that the class does not override is an error (`AH0005`: "source.json
declares the page role (pages) and Matches does not override View or Act
..."), a role overridden that it does not declare a warning (`AH0006`).
`Http.Get`/`Post`/`Send` make
web requests through the app, since `System.Net.Http` does not reach it from
your plugin: blocking, the whole answer in a `Response`, an `HttpException` (with
the request's error code, `HTTP-request-denied` for a host not granted) when
there is none, and `Http.GetJson` null for any failure.
`Status`/`Notes` are status notes, `Registry` the registry and `State` the
state folder, below. `sdk/csharp/examples/` has a plugin for each role the
templates do not cover (screen, action, page) and one playing every role,
each built and held to `check` (and `test`) in CI.

```csharp
[Plugin]
public sealed class Unlocks : PluginBase
{
    LogTail log = null!;

    public override void Start(Settings settings, Context context) =>
        log = LogTail.Open(settings.GetString("log_path"));

    public override void Check(ClipEvents events)
    {
        foreach (var line in log.NewLines())
            if (line.StartsWith("Achievement unlocked: "))
                events.Emit(new ClipEvent().Var("name", line[22..]));
    }
}
```

**C# on macOS.** The C# compiles and type-checks there (the generator's errors
included), and then the build stops with an explanation: NativeAOT-LLVM, the
compiler that builds the plugin from C#, has no macOS build
(dotnet/runtimelab#2119; measured on the experimental feed, September 2026).
Build C# plugins on Windows or Linux, or in CI.

## A detector

One interface, in every language: **`start`** once, with the settings already
parsed, and **`check`** every `every_secs`, which emits whatever happened. What
`check` looks at is yours -- nothing in the interface assumes a file, a URL or
a rhythm.

```rust
use achievehaus_sdk::prelude::*;

#[derive(Deserialize)]
struct Settings { log_path: String }

struct Unlocks { log: LogTail }

impl Detector for Unlocks {
    type Settings = Settings;

    fn start(settings: Settings, _ctx: &Context) -> Result<Self> {
        Ok(Unlocks { log: LogTail::open(&settings.log_path)? })
    }

    fn check(&mut self, out: &mut ClipEvents) -> Result<()> {
        for line in self.log.new_lines()? {
            if let Some(name) = line.strip_prefix("Achievement unlocked: ") {
                out.emit(ClipEvent::new().var("name", name));
            }
        }
        Ok(())
    }
}

export_plugin!(Unlocks: Detector);
```

The same in TypeScript:

```ts
import { clipEvent, plugin } from "@achievehaus/plugin";
import { LogTail } from "@achievehaus/plugin/log";

interface Settings { log_path: string }

export default plugin({
  detector: {
    start: (settings: Settings) => LogTail.open(settings.log_path),
    check(log, out) {
      for (const line of log.newLines()) {
        const name = line.match(/^Achievement unlocked: (.+)$/)?.[1];
        if (name) out.emit(clipEvent({ name }));
      }
    },
  },
});
```

In TypeScript and JavaScript, `plugin({...})` is the file's one default
export, naming the roles it plays (`detector`, `resolver`); a role's `start`
may be left out, and then its `check` or `discover` is handed the settings.
`check` and `discover` may be `async`.

And in C, where `AH_EXPORT_PLUGIN` names the roles the plugin plays, each a
`start` (NULL when there is nothing to start) and its call:

```c
#include <achievehaus.h>
#include <stdlib.h>
#include <string.h>

static bool start(const ah_settings *settings, void **state, ah_error *err) {
    ah_log_tail *log = ah_log_tail_open(ah_settings_string(settings, "log_path"), err);
    if (!log) return false;
    *state = log;
    return true;
}

static bool check(void *state, ah_events *out, ah_error *err) {
    char *line;
    while ((line = ah_log_tail_next_line(state)) != NULL) {
        if (strncmp(line, "Achievement unlocked: ", 22) == 0) {
            ah_event *e = ah_event_new(NULL);
            ah_event_var(e, "name", line + 22);
            ah_emit(out, e);
        }
        free(line);
    }
    return ah_log_tail_ok(state, err);
}

AH_EXPORT_PLUGIN(.detector = {start, check})
```

An error from `start` refuses the settings; from `check` it stops your plugin.
The message is what the app shows on your plugin's row.

Each call has a budget: instructions (`fuel`, counted as the code runs) and
wall-clock time (counted from the call, the waits on requests and files
included), with 64 MiB of memory. A call past either stops with an error --
"`check` took longer than 60 s" -- and the source stops, as for any other
error. The budgets are the app's, the same for every plugin, and
`achievehaus-plugin run` enforces the same ones. A role's start -- your
`start`, with whatever your language's runtime does before it -- has a budget
of its own, the same for every role, apart from its calls': a C# plugin
spends about 52M fuel starting .NET, more than a screen role's `seen` may.

<!-- budgets: host::budget_table, held equal by a test -->
| role | call | fuel | wall clock |
|---|---|---|---|
| every role, once a load | instantiation and `configure` | 2B | 10 s |
| detector | `check` | 2B | 60 s |
| screen | `seen` | 50M | 250 ms |
| action | `run` | 5B | 15 min |
| resolver | `discover` | 5B | 30 s |
| page | `view` | 2B | 5 s |
<!-- /budgets -->

The app's log says what each check spent (`fuel`) and how long it took, and
warns when one spent most of either. For scale: the Deadlock plugin decoding
a match's 222 KB record in its check spends 52M fuel and a few milliseconds,
261M if the record is bzip2 (`docs/plugins/findings.md`, "What a check
costs"). To read your own check's numbers, run it with
`RUST_LOG=achievehaus_plugins=debug achievehaus-plugin run`: each check's
`fuel` and `took` are on its line. The clock is checked
between your instructions, not inside a call to the app: a request your check
makes waits 10 s to connect and 30 s for an answer unless you set timeouts of
your own -- a server that never answers costs the check seconds, not the
session -- and a sleep past the call's deadline is cut to it: the call ends there
and counts as having taken longer than the deadline.

### The toolbox

Helpers for the usual jobs, each taken from one of the organization's plugins.
Use them or not:

| | |
|---|---|
| `LogTail` | follows a log across rotation, truncation and relaunch; `open` skips what the file already holds, `from_start` reads it |
| `http` (Rust), `fetch` (JS), `Http` (C#), `ah_http_get`/`ah_http_post` (C) | requests, to the hosts `source.json` grants; C reads the answer with `ah_json_parse` |
| `Seen` | only the items newer than last time, for an API that answers with its whole history |
| `Every` | something less often than every check |
| `status` (Rust), `@achievehaus/plugin/status` (JS), `Status` and `Notes` (C#), `ah_status_report` (C) | says what your detector is waiting for, beside the session the person is looking at |

### Saying what it is doing, and its log

The app knows by itself when your detector last checked, when it checks
next, and why a check failed. What it cannot know is what you are waiting
for -- "a match the API does not have yet". Your detector says that with a
**status note** (`achievehaus_sdk::status` in Rust, `@achievehaus/plugin/status` in JS,
`Status` and `Notes` in C#): one plain
sentence under a key of your choosing, working, waiting or gave up, with an
optional instant it is `about` (when the match was played) and when you will
try `next`. The app shows a note `about` an instant beside the session that
instant fell in -- which is where the person looks for the clips you will
bring -- and every note is on your plugin's page. `Status::show` takes the
notes that are true now and takes down the rest, so your detector can work them
out afresh each check:

```rust
self.status.show([Note::waiting(format!("match:{id}"), "Waiting for the match's record")
    .about(played_at_ms)
    .next(next_ask_ms)]);
```

The same in TypeScript, where `about` and `next` take a `Date` or Unix
milliseconds:

```ts
import { Status, note } from "@achievehaus/plugin/status";

const status = new Status();
status.show([note.waiting(`match:${id}`, "Waiting for the match's record").about(playedAt).next(nextAsk)]);
```

In C you build a note and hand it over, and you take it down by its key:

```c
ah_note *n = ah_note_new("match:124846130", AH_WAITING, "Waiting for the match's record");
ah_note_about(n, played_at_ms);
ah_note_next(n, next_ask_ms);
ah_status_report(n); /* takes the note */
ah_status_clear("match:124846129");
```


**A note's detail** is what the app words and marks itself, in the person's
language -- say it there, not only in the sentence:

| | Rust | TS | C | what the app shows |
|---|---|---|---|---|
| why | `.reason(Reason::RateLimited)` | `.reason("rate-limited")` | `ah_note_reason(n, AH_REASON_RATE_LIMITED)` | the kind in words; `other` (the default) adds nothing, `not-yet-available` is the clock, and the app says its sentence ("Not available yet") in the person's language, so your own text for it is not shown. The kinds: `other`, `not-yet-available`, `rate-limited`, `not-signed-in`, `not-installed`, `not-found`, `refused` |
| steps | `.progress(4, Some(10))` | `.progress(4, 10)` | `ah_note_progress(n, 4, 10)` (`-1`: no total) | "4 of 10" as text, never a bar; no total: "4 so far" |
| clips coming | `.coming(3)` | `.coming(3)` | `ah_note_coming(n, 3)` | "3 clips coming" on the note's line, never as cards (only a clip the app owes is drawn as one). Leave it out when you do not know: a guess is a promise |
| usually in by | `.expected(ms)` | `.expected(when)` | `ah_note_expected(n, ms)` | "usually in about a minute", then "later than usual" once it is past. Not `next`, which is when you ask again |
| what to do | `.setting("ingest_dir")` | `.setting("ingest_dir")` | `ah_note_setting(n, "ingest_dir")` | a link to that setting's row on your page. Only a key your method declares; anything else -- a URL among them -- is dropped (a link to open belongs on your page) |

```rust
Note::waiting(format!("match:{id}"), format!("Waiting for match {id}'s record"))
    .reason(Reason::NotYetAvailable)
    .expected(ended_ms + 90_000)
```

In C# the same are `Note` methods: `.Because(Reason.RateLimited)`,
`.Steps(4, 10)`, `.Brings(3)`, `.Expected(when)` and `.Setting("ingest_dir")`.

The SDKs send a note's detail with it each time (`status.describe` after
`report`), so a note said again without one takes the old one down.

Notes are plain text (one line, no markup, cut at 200 characters), at most 16,
and come down when your plugin stops. What your plugin writes to stdout or
stderr (`eprintln!`, `console.error`, `Console.Error`, `fprintf(stderr, ...)`)
is its **log**: the app keeps the last 500 lines on your plugin's page and
writes them to its own log file. Neither ever leaves the person's machine.

### Clip events, titles and chains

A clip event names one of `source.json`'s `events` and carries the facts its
title uses. With `"title": "You killed {victim}"`,
`ClipEvent::named("kill").var("victim", "Yuumi")` is a clip titled "You killed
Yuumi". The words live in `source.json`, so the person can change them, and if
your plugin has one event it does not name it (`ClipEvent::new()`). Anything else
worth keeping goes in `.detail(...)`, which the clip's sidecar holds.

**Chains.** Some moments grow: a double kill, then a triple four seconds later.
Give them the same `.chain("multikill:<player>")`: while the first clip is still
waiting to be saved, the later event *replaces* it, and the result is one clip
titled by the last. The earlier event must be within the pre-roll of the later
one (it is then in its clip); a clip already saved is never touched; an event
nothing follows is saved as usual, with no extra wait. The sidecar lists what
was replaced under `replaced`.

**Saying what is played.** If your plugin knows which game is running -- an
emulator's log names the disc it loaded -- it says so with an event that is
never a clip, which you declare at the top of `source.json`:

```json
"playing": { "event": "game", "provider": "retroachievements" }
```

`ClipEvent::named("game").var("game", title).var("game_id", id)` then files
the game under that provider and id (`name` and `id` are templates, `{game}`
and `{game_id}` by default), and the same event with an empty `game_id` says
nothing is played any more. The app remembers each game named (it is listed on
the provider's "Game recognition" page), and for a `"game": { "host": true }`
source the clip is named after it instead of the window title -- never while
the host is at an `idle_title`. Say it when it changes and on any check after a
gap: the app forgets it whenever your source stops applying. The event may not
also be one of `events`.

**After the match.** When a game says what happened only once a match is over
(Deadlock's record, a mission summary), your plugin reports each moment with
when it happened: `ClipEvent::named("kill").var(...).at(when)` (`.at_unix_millis(ms)`;
`.at(date)` in JS, `.At(...)` in C#, `ah_event_at` in C). Such an event is not
a request for a clip *now*: the app files it on the timeline of the session it
fell in and cuts its clip from the session recording, or links it to a clip that
already holds it -- so the person needs the session recording on for the clip.
It skips the cooldown and the chain. Give `.detail(...)` a `"key"` that names
the moment the same way each time it is read (a match id and a game time): a
match reported again after a restart is then filed once. Add `"linger_secs"`
beside `every_secs` to keep checking that long after the game has gone -- a
match's record usually arrives after the game is closed -- and as long after
the app starts without the game, for a match that ended before a restart.
The Deadlock plugin (`achievehaus/plugin-deadlock`) is the worked example.

**How a moment is drawn.** On the session timeline (RFC 0002) every moment is a
chip in its lane, a flag on the strip and a card on hover. A few var names are
read by the app for that, not for a title; they need no declaration in
`source.json`, and the clip event carries them like any other var (the
interface is unchanged: detector 2.0 and 2.1 alike). They are read off the
moments the timeline keeps as events -- today, those reported after the match
(`at`); a clip saved live is drawn with its lane's mark and colour.

| var | what the app does with it |
|---|---|
| `victim_icon`, `killer_icon`, `icon`, `image` | the moment's picture, a web address on a host your `needs` grant, fetched once into your source's cache (the first of them that is one wins) |
| `mark` | the name of one of the marks your `source.json` declares in `marks` (below), drawn in the app's line style on the chip and the flag instead of the lane's generic one (and instead of a picture, which is the card's then). A name you did not declare is ignored; the app has no marks of its own to offer |
| `accent` | the moment's own colour, the edge of its chip, its flag and its card: a tag palette name (`gray`, `blue`, `sky`, `indigo`, `violet`, `magenta`, `pink`, `lime` -- retuned with the app's palette) or a game's own colour as `#RRGGBB`. Anything else (a CSS colour name, `#RGB`, an alpha, `rgb(...)`) is ignored, and the moment wears its lane's colour, as it does with no `accent` |

Name a palette colour when the colour is yours to choose; give a hex value only
when it is the game's own and a player would recognise it -- Deadlock's lanes
are York `#F1CC30`, Broadway `#29B1CC` and Greenwich `#59B247`, the colours
the game paints them, so an objective is edged in the lane it stood in. The app
does not judge a hex value: avoid one that reads as a status (the app's teal, amber
or red). The rule is `accentOf` / `markOf` in
`crates/ui/src/lib/sessionEvents.ts`.

**Which lane a kind goes in.** Name it on the event: `"lane": "kills"` (or
`achievements`, `objectives`, `progress`: the app's four lanes, drawn with its
own mark and colour). A kind that names none goes in a lane of its own, named
for your source; the app holds no list of any game's kinds, so a `kill` you do
not mark as `kills` is not in the kills lane. A TOML `[[method.triggers]]`
entry takes `lane` the same way. A `match` kind is the match row, in no lane.

**Marks.** `"marks": { "walker": "marks/walker.svg" }` at the top of
`source.json` (beside `api`): a name to an SVG in your folder, at most 8 KiB, in
a 24-unit box. The app draws only its shapes (`path`, `circle`, `ellipse`,
`rect`, `line`, `polyline`, `polygon`, `g`) in its own line style --
`currentColor`, no fill, round caps -- so any `fill`, `stroke`, `style` or
`class` in the file is dropped, and a file holding anything else (a script, a
link, an image, text, an animation) is refused and its moments draw the lane's
mark. A plugin page's list row names one the same way (`image` = the mark's
name). The reading is `lib/markSvg.ts`; the load rules are in
`crates/plugins/src/manifest.rs`.

### A card: drawing a moment yourself

A moment can be drawn by your own HTML instead of its title: a kill as the
game's kill feed draws it, a callout with the champions' portraits. Name the
file in `source.json`, on the method (every event it reports) or on one event
(that event alone; the others keep their titles):

```json
"events": {
  "kill":  { "label": "When you get a kill", "title": "You killed {victim_hero}", "card": "card.html" },
  "death": { "label": "When you die", "title": "{killer_hero} killed you", "card": "card.html" },
  "objective": { "label": "When an objective falls", "title": "{objective} {side}" }
}
```

The app draws it wherever the moment is shown: on the session timeline's card
(hovered on the desktop, focused on the couch), on the clip's peek, and over the
poster of the clip's tile on the Clips screen (never into `thumb.jpg`). Nothing in the app is written for your
plugin: the card is the whole of it, and a new version of the file redraws
every past moment.

**The template.** The file is an HTML fragment -- a `<style>` and markup --
rendered by the app over the moment's variables, with the same `{name}`
placeholders as a title, plus sections for the little logic a card needs:

| | |
|---|---|
| `{victim}` | the variable, as text. Every value is escaped: a player named `<b>` is drawn as those characters, never as markup |
| `{#game_time}...{/game_time}` | kept when `game_time` has a value that is not blank |
| `{^victim_name}...{/victim_name}` | kept when it has none (a nameless player named by their hero) |
| `{#kind=kill}...{/kind}` | kept when `kind` is exactly `kill`; `{^kind=kill}` when it is not |
| `{kind}` | the event's name, always there: one file can draw a kill and a death |
| `{lang}`, `{#lang=pt}` | the app's language, as its locale code (`en`, `pt`): **reserved**, given by the app to every card (a moment's own `lang` is replaced). Say a word in the app's language with a section per language and the one you write the card in as `{^lang=pt}`; **an older app gives none**, so that side is what an older app shows, and a card that never mentions it is drawn as it always was |
| `{{`, `}}` | a literal brace |

A placeholder with no value stays as written, which is how a typo shows; wrap
what depends on an optional variable in `{#name}`. Sections nest.

**Pictures.** `{asset:img/{hero}.png}` is a file in your folder.
`{cache:{hero_icon}}` is a picture on the web: the app fetches it once, through
your manifest's `http` grant, into your source's cache, and draws it from
there -- offline after the first time. A host you were not granted, or a value
that is not an address, gives an empty `src`; so does a picture that could not
be fetched. Hide those with `img[src=""] { display: none }`, or leave the
`<img>` out with `{#hero_icon}...{/hero_icon}`. The page itself never asks
anyone for anything.

**Styles.** Your card is mounted in a box of its own (a shadow root): your CSS
reaches nothing else, and the app's reaches nothing in your card but what is
inherited. So set what you rely on (`box-sizing`, fonts). `:host` is the box,
as wide as its slot on the timeline (300 to 440 px; your height is yours).
`:host([data-surface="couch"])` is the same card on the couch, read from a
sofa: draw it larger there. On a clip's tile the box is 283 wide and is zoomed down to the
width of the tile's body (about 0.74 on the usual 234 px tile, 0.46 on the smallest, 1 on a wide
one), drawn under the picture and above the title: keep what it says big and short.

The app's design tokens are inherited, so a card can follow the app's palette
and type instead of copying them: `--ah-bg`, `--ah-panel`, `--ah-panel-2`,
`--ah-chip`, `--ah-track`, `--ah-text`, `--ah-dim`, `--ah-border`,
`--ah-accent`, `--ah-bg-rgb`, `--ah-text-rgb`, `--ah-accent-rgb`,
`--ah-feed-ally-rgb`, `--ah-feed-enemy-rgb` (a game's team colours: yours and
the enemy's), `--ah-font`, `--ah-display`, `--ah-mono`. The `-rgb` ones are
triplets, for `rgb(var(--ah-text-rgb) / 0.7)`. Give each a fallback
(`var(--ah-bg, #0e1517)`) and the card draws anywhere. Only these are
promised; any other `--ah-` name may change under you. What they mean is
`docs/ui/system.md`, "A plugin's card".

**What is taken out.** A card is drawn, never run. The app removes scripts,
`on...` handlers, frames, objects, forms and inputs, links, `<meta>` and
`<base>`, media elements, SVG animation of attributes, and every address but
your files, your cached pictures, `data:image/...` and the card's own
fragments (`url(#gradient)`, `<use href="#shape">`) -- in attributes and in
CSS alike, `@import` and `image-set()` included. It does so silently: what
it took out is simply not there.

**Language.** The app tells the engine its language (the UI's switch, and at start), and every card is
drawn in it: `{lang}` is `en` or `pt` as the app's own locale. A card that has words of its own (a
"Victory", a name the game spells per language) says each in a section:
`{#lang=pt}Vitória{/lang}{^lang=pt}Victory{/lang}`, the last section being the fallback for every
language it does not name. The card is drawn again when the language changes. It reaches the card in the
app, the kit and the clip's viewer alike; the words of a title, a row and a page are still `messages/`.
`achievehaus-plugin card --lang pt` tries it (English by default, and `check` draws in English).

**Seeing it.** `achievehaus-plugin card` draws every card your `source.json`
names, without the app and without a real moment: each event's card rendered
by the app's own renderer over your variables' `example` values, sanitized by
the app's own sanitizer, with the app's tokens, in a clip's 283x70 thumbnail,
on the desktop timeline (300 px) and on the couch (360 px). It writes
`.achievehaus/card/index.html` (a folder git ignores) and opens it in your
browser. `card kill` draws one event; `--var victim_name=Someone` tries
another value; `--offline` fetches no pictures. It also says what the
template keeps as written: a section with nothing to close it, a placeholder
with no value, a picture from a host you were not granted. `check` says the
same of every card, over the examples. Only the fonts are your browser's.

The Deadlock plugin's `card.html` (a kill and a death in one file, its
teams in the app's tokens) and the League plugin's (a callout with up to
four assists) are worked examples (`achievehaus/plugin-deadlock`,
`achievehaus/plugin-league-of-legends`; the host's copies are in
`crates/plugins/fixtures/org-plugins/`).

## One plugin, its roles

You build your plugin's code into one file, the one `plugin.component` names in
`source.json`, against Achievehaus's plugin API 3 (the SDK at the kit's
version is that API; RFC 0003). Your code can play several **roles**, and
`source.json` says which:

| role | declared by | what it does |
|---|---|---|
| detector | a `method` without a `template` | `check`, every `every_secs`: what happened |
| action | an `actions` list | `run`, once per clip it is asked for: an upload, a post |
| resolver | a `resolver` table | `discover`, at load and on a rescan (and on a change, if asked): a launcher's installed games |
| page | a `pages` list | `view`, while a page is open: its variables (below, "A page of your own") |

The app runs each role in an instance of its own -- its own memory, fuel and
grants -- so a resolver's long discovery never holds a detector's check, and
a role that traps stops only itself. The roles share the folder and the
settings, nothing at run time.

In Rust, name the roles your type plays: `export_plugin!(MyPlugin: Detector,
Resolver)`, `export_plugin!(Uploader: Action)`, or another type's:
`export_plugin!(Live: Detector, Page = Matches)`. Every role you do not name
answers `not-implemented` (the other
SDKs do the same), and `achievehaus-plugin check` refuses a `source.json` that
declares a role the code does not implement. In C# the roles are the
`PluginBase` methods the `[Plugin]` class overrides (above) -- `Check(events)`,
`Seen(sighting, events)`, `Run(action, clip)`, `Discover(followed)`,
`View(page, scope)` and `Act(page, action)` -- and the build refuses a
`source.json` role the class does not override (`AH0005`). An export of a role
the class does not play compiles to its `not-implemented` answer alone: a C#
resolver is 2.9 MiB, one class playing every role 6.8 MiB. In C it is
`AH_EXPORT_PLUGIN(.detector = {start, check}, .page = {NULL, view, NULL})`,
naming any of `.detector`, `.screen`, `.action`, `.resolver` and `.page`: a
role left out answers `not-implemented` the same way. Each role's `start`
may be NULL, and each has its own `*state` (its own instance).

In TypeScript and JavaScript, the roles are the keys of the one export:
`export default plugin({ detector, screen, action, resolver, page })`, each
optional. A key left out is a role not played, answering `not-implemented`;
`achievehaus-build` reads the roles off `source.json` by the app's own rule
and refuses one the export lacks ("source.json declares the page role, and
the plugin in src/plugin.ts has no page"), and builds the plugin without
`fetch` when `source.json` grants no `http` need. Every role's functions
take what its `start` returned first (the settings, without a `start`):
`check(state, out)`, `seen(state, sighting, out)`, `run(state, action,
clip)`, `discover(state, followed)`, `view(state, page, scope)`, and may be
`async`. `sdk/js/examples/` has one plugin per role, each built and held to
`check` (and `test`) in CI.

A **resolver** (`--role resolver`) lists a launcher's installed games: an
executable under a game's folder is that game, and it is this launcher's, so
sources can say `"applies_to": { "provider": ["my-launcher"] }`. It reads what
`source.json` grants -- files, and the Windows registry -- and never the
network. The walk-through is [A resolver, step by step](#a-resolver-step-by-step).

### A resolver, step by step

`achievehaus-plugin new my-launcher --lang rust --role resolver` writes one.
What the app does with it, in order:

1. **The app calls `discover`** at load, with `followed` empty. Your answer is a
   `Discovery`: the `installs` (each a `dir`, a `name`, and optionally the
   launcher's `id` and an `icon` file under a granted folder), the folders to
   `follow`, and the launcher's own programs, `clients`. In Rust:

   ```rust
   fn discover(&mut self, followed: &[String]) -> Result<Discovery> {
       let mut installs = read_installs_under(GRANTED_DIR);
       for lib in followed {
           installs.extend(read_installs_under(lib));
       }
       Ok(Discovery::new(installs)
           .follow(r"D:\MyLauncher Library") // found in the launcher's own list
           .client("MyLauncher")             // MyLauncher.exe is never the game
           .client("MyLauncherHelper"))
   }
   ```

   In JavaScript and TypeScript, `discover(state, followed)` returns either
   the installs or `{ installs, follow, clients }`. In C#:

   ```csharp
   public override Discovery Discover(IReadOnlyList<string> followed)
   {
       var found = new Discovery(ReadInstallsUnder(GrantedDir));
       foreach (var lib in followed) foreach (var i in ReadInstallsUnder(lib)) found.Add(i);
       return found
           .Following(@"D:\MyLauncher Library") // found in the launcher's own list
           .Client("MyLauncher");               // MyLauncher.exe is never the game
   }
   ```


   In C, `followed` comes
   counted (and NULL-terminated), and the answer is built into `out`:

   ```c
   static bool discover(void *state, const char *const *followed, size_t nfollowed,
                        ah_discovery *out, ah_error *err) {
       read_installs_under(GRANTED_DIR, out);           /* ah_install(out, dir, name, id, icon) */
       for (size_t i = 0; i < nfollowed; i++) read_installs_under(followed[i], out);
       ah_follow(out, "D:\\MyLauncher Library");       /* found in the launcher's own list */
       ah_client(out, "MyLauncher");                    /* MyLauncher.exe is never the game */
       return true;
   }
   AH_EXPORT_PLUGIN(.resolver = {NULL, discover})
   ```

2. **`follow`: a second library.** A launcher keeps games on more than one
   drive and lists where in a file you were granted (Steam's
   `libraryfolders.vdf` is the shape). Name those folders in `follow`: the app
   grants each one that is an absolute, existing folder on this machine's own
   drives -- never a drive root, a network share, or one already granted, at
   most 16 -- read-only, and calls `discover` once more, in a fresh instance,
   with them in `followed`. The second answer is the one kept (its `follow`
   is ignored: two calls at most); `clients` are both answers'. This is safe
   to grant without asking per folder because **a resolver has no network**:
   a source with a `resolver` may not need `http` or a `secret` (refused at
   load), so what it reads leaves only as the installs it names. The
   approval card says "Read the folders its launcher keeps games in" once.
3. **`clients`: the launcher is not the game.** A window of a program named
   in `clients` (by file stem, no `.exe`, any case) is never taken for the
   game being played -- the same rule Steam's own client and web helper are
   held to (#86). An install's own executable still resolves first: a game
   that happens to share a name with a client is still the game.
4. **Art, by template.** Your resolver never returns a URL. You declare in
   `source.json` where the web keeps the art, with `{id}` the only variable:

   ```json
   "resolver": {
     "provider": "my-launcher",
     "art": {
       "icon": "https://cdn.mylauncher.example/games/{id}/icon.png",
       "banner": "https://cdn.mylauncher.example/games/{id}/header.jpg",
       "cover": "https://cdn.mylauncher.example/games/{id}/cover.jpg"
     },
     "rediscover": "on-change"
   }
   ```

   Each is `https://` on a host written out (no `*`, no user, no `{` in the
   host). The app fills `{id}` itself, and only for an install `id` that is a
   plain token (`[A-Za-z0-9._-]`, 1 to 64 characters, not `.` or `..`);
   fetches only when the person turned game art on (`[classification]
   fetch_artwork`); and asks only the hosts the templates name, whatever the
   URL -- the approval card says "Fetch game art from cdn.mylauncher.example".
   A launcher's own cache on disk (an `icon` under a granted folder) is
   always preferred to a fetch.
5. **Rediscovery.** `"rediscover": "boot"` (the default) asks again only on
   the hub's Rescan. `"on-change"` also asks again when a folder it reads or
   follows changes -- the app looks at each folder's entries (names, sizes,
   times; nothing is read) once a minute -- so a game installed while the app
   runs is a game without a restart. (A method's own early check on a change
   is a different thing -- `"wake": true` on a filesystem need, below; this
   look is still the minute's.)
6. **What stays the app's:** the game id namespace (`game:<provider>:<id>`),
   the foreground decision (`classify`), and the art cache.
   A provider a shipped launcher resolves (`steam`, `epic`, `gog`) is
   refused.

`achievehaus-plugin run` asks it as the app would and prints each install,
the art URLs its templates fill for it, the folders followed and the
clients.

### An action: an uploader, step by step

`achievehaus-plugin new my-uploader --role action` writes a whole one, in
every language: "Upload to YouTube", the video sent with YouTube's resumable
upload a 4 MiB chunk at a time, and its own page, "YouTube account", where
the person signs in with Google's device flow (the page shows the code to
enter at google.com/device; the next upload trades it for a token and keeps it
with `secrets.set`). Its cases hold the signed-out path -- the upload's
refusal, the page's offer to sign in -- which needs no Google account; put
your OAuth client's id and secret where the code says to sign in for real.
Google's tokens last an hour and the template keeps only that: a refresh token
would have to go in a request's body, and a secret the app injects goes only in
its `Authorization` header. The steps below are a smaller one, for Streamable.

An **action** does something with a clip once it is filed and will not
change again (after the lead trim): send it to Streamable, post it to a
Discord webhook, drop it on your own server. It needs no app code.

1. **Declare it** in `source.json`, with the hosts it sends to:

   ```json
   "actions": [{
     "id": "upload",
     "label": "Upload to Streamable",
     "settings": [{ "key": "title_from", "kind": "choice", "label": "Video title",
                    "default": "clip", "options": [{ "value": "clip", "label": "The clip's title" },
                                                   { "value": "game", "label": "The game" }] }]
   }],
   "plugin": { "component": "uploader.wasm",
     "needs": [{ "wasi": "http", "authority": ["api.streamable.com"] },
               { "secret": "streamable", "inject": "api.streamable.com" }] }
   ```

   A source may be only actions (no `method`). `when` is `"asked"` -- the only
   word a manifest may give: the action is an item in the clip's menu ("Upload
   to Streamable", the picture's right-click menu and the couch screen's △ / Y
   menu) and nothing runs until it is picked. Running on every clip is the
   person's to turn on, on your plugin's page, with a filter (which source
   saved it, which kind of moment, which game, which tag) and a confirm that
   says where clips will go. A source with an action may not declare
   `insecure`, nor (when they arrive, #292) a screen watch. Its approval card
   asks every `http` host as a destination -- "Can send your clips to
   api.streamable.com" -- so adding an action to a published plugin asks the
   person again.

2. **Implement `run`** (Rust shown; `run`'s budget is 5B fuel and 15 minutes):

   ```rust
   use achievehaus_sdk::prelude::*;

   #[derive(Deserialize)]
   struct Settings { upload: UploadSettings }
   #[derive(Deserialize)]
   struct UploadSettings { title_from: String }

   struct Uploader(Settings);

   impl Action for Uploader {
       type Settings = Settings;
       fn start(s: Settings, _: &Context) -> Result<Self> { Ok(Uploader(s)) }
       fn run(&mut self, _action: &str, clip: &Clip) -> Result<Outcome> {
           let video = clip.video().ok_or_else(|| Error::msg("no video"))?;
           let mut body = Vec::with_capacity(video.size() as usize);
           video.for_each_chunk(4 << 20, |chunk| { body.extend_from_slice(chunk); Ok(()) })?;
           // POST `body` (video.content_type()) to api.streamable.com ...
           Ok(Outcome::Done(Some("https://api.streamable.com/v/abc".into())))
       }
   }
   export_plugin!(Uploader: Action);
   ```

   In TypeScript and JavaScript, `run` may be `async`, and a file streams
   straight into `fetch` -- read 4 MiB at a time as the request is sent,
   never held whole (measured: a 10 MiB video reached a loopback server
   whole, chunked, in about 0.1 s):

   ```ts
   import { Outcome, plugin } from "@achievehaus/plugin";

   interface Settings { upload: { title_from: string } }

   export default plugin({
     action: {
       start: (s: Settings) => s.upload,
       async run(upload, _action, clip) {
         const video = clip.video;
         if (!video) return Outcome.skipped();
         // PUT the video to api.streamable.com ...
         const r = await fetch("https://api.streamable.com/...", {
           method: "PUT",
           body: video.stream(),
           duplex: "half",
           headers: { "content-type": video.contentType },
         });
         if (!r.ok) throw new Error(`Streamable said ${r.status}`);
         return Outcome.done(r.headers.get("location") ?? undefined);
       },
     },
   });
   ```

   A `ClipFile` has `name`, `size`, `contentType`, `read(offset, len)`,
   `chunks(size)`, `stream(size)` and `bytes()`; `bytes()` is for
   `thumb.jpg` -- a 10 MiB video sent whole ran the run out of memory where
   its `stream()` did not. Returning nothing is `Outcome.done()`;
   `Outcome.trim(fromMs, toMs)` and `Outcome.skipped()` are the others.

   In C#, `Run` returns an `Outcome`, and `ClipFile.OpenRead()` is a
   read-only, seekable `Stream` over the handle, 4 MiB at most a read; given
   as a request's `BodyStream` it is sent as it is read, with its
   `content-length` (measured through the app's host: every byte of a 9 MiB
   video read back in order):

   ```csharp
   public override Outcome Run(string action, Clip clip)
   {
       if (clip.Video is not { } video) return Outcome.Skipped;
       using var body = video.OpenRead();
       var r = Http.Send(new Request("PUT", "https://api.streamable.com/...") { BodyStream = body }
           .Header("content-type", video.ContentType));
       if (!r.Ok) throw new InvalidOperationException($"Streamable said {r.Status}");
       return Outcome.Done(r.Headers.FirstOrDefault(h => h.Name == "location").Value);
   }
   ```

   `Outcome.Trim(from, to)` (milliseconds or `TimeSpan`s into the clip) and
   `Outcome.Skipped` are the others; `clip.MomentOffset` and `clip.Duration`
   say where the moment is. `ClipFile.FromBytes(...)` makes one for a test
   that calls `Run` itself.

   In C, read the video into a buffer of your own (or stream it to your
   request with `ah_clip_file_each_chunk`) and say the outcome into `out`:

   ```c
   static bool keep(void *ctx, const uint8_t *bytes, size_t len, ah_error *err) {
       body *b = ctx;                       /* your own buffer, sized from ah_clip_file_size */
       memcpy(b->bytes + b->len, bytes, len);
       b->len += len;
       return true;
   }

   static bool run(void *state, const char *action, const ah_clip *clip, ah_outcome *out,
                   ah_error *err) {
       const ah_clip_file *video = ah_clip_video(clip);
       if (!video) return ah_fail(err, "no video");
       body b = {malloc(ah_clip_file_size(video)), 0};
       if (!ah_clip_file_each_chunk(video, AH_CLIP_READ_MAX, keep, &b, err)) return false;
       /* ah_http_post(..., ah_clip_file_content_type(video), b.bytes, b.len, err) ... */
       ah_done(out, "https://api.streamable.com/v/abc"); /* or ah_trim, ah_skipped */
       return true;
   }
   AH_EXPORT_PLUGIN(.action = {NULL, run})
   ```

   `clip`, its files and its strings are borrowed for the call; the link is
   copied. `ah_clip_file_read(f, offset, buf, len, err)` reads one chunk
   (at most `AH_CLIP_READ_MAX`) and says how many bytes it put in `buf`.

   `configure` gets every action's settings under its id. The clip comes with
   its title, game, the moment's kind and when it is in the video, and its
   files -- the video and `thumb.jpg` -- as **read handles**, never paths:
   `read(offset, len)` hands at most 4 MiB a call, and a handle reads nothing
   once the `run` it came with returned. The moment's `vars` are filled in
   only when your own plugin saved the clip. The sidecar and the session's
   journal are never handed over.

3. **Answer.** `Done(link)` -- the link must be on a host your grants name
   (`https://api.streamable.com/...` here), or the app drops it; the viewer
   shows "Upload to Streamable: done · Copy link". `Skipped`: not this clip.
   An error is the run's failure: the viewer says "Upload to Streamable
   failed: <your message> · Try again", and the app never retries on its own --
   "Try again" is the person's press. `Trim{from_ms, to_ms}` asks the app to
   shorten the clip to that stretch of it -- only for an action whose
   `source.json` says `"may_trim": true` (the card says "May shorten your
   clips"; without it the answer is refused). **Your plugin never writes the
   clip: the app cuts it.** The range must be inside the video
   (`duration_ms`), at least 3 s long, and hold the moment
   (`moment_offset_ms`), or the run fails with a sentence saying which and the
   clip is untouched. The cut lands on keyframes, never re-encoded, so it keeps
   at least what you asked for: from the last keyframe at or before `from_ms`
   to before the first at or after `to_ms`. The viewer says "trimmed". The app
   shortens a clip the person is watching when they close it.

**A key the source can do without.** `"optional": true` on a `secret` need: without the key
entered the source still starts, and the requests to the `inject` hosts go with nothing added, so
the service answers as it answers anyone with no key (a `401` from RetroAchievements' web API). A
source that uses the key to do more, never to run, says so; without `optional` a missing key makes
the source unavailable ("needs the '<name>' key, which has not been entered in settings"). Not with
`writable`. The approval card is the same: it tells the person the key is sent to those hosts.

**A key in the query.** Some APIs take their key as a query parameter and
have no `Authorization` header (RetroAchievements' web API wants `y=<key>`).
Say `"param": "y"` on the `secret` need (letters, digits, `_`, `-`, `.`;
64 at most) and the app appends `y=<key>` to every request to the `inject`
hosts, in place of the bearer header. Write your URLs **without** it: a `y`
you write yourself (in any spelling of the name, upper or lower case) is dropped and the app's is
the only one sent, and so is an `Authorization` header you set. It is still
host-only: `https://` only (the same host over plain `http://` goes without
it), only to the `inject` hosts (a redirect to another host is a new request
and carries nothing), the key percent-encoded, and you never read it back --
a `Location` that echoes it reaches you with `***` in its place. Every URL
the app logs or puts in an error shows the key as `***`. The approval card
adds a line of its own, "Put your key in the web address of its requests".
`achievehaus-plugin run` reads the key as it does any secret. **Not as safe as the
bearer form.** A key in a URL can reach your plugin if the host you
granted echoes the URL back: an error page that quotes the query, a
`Content-Location` or `Link` header, a body with the request's address in
it. The app scrubs only what it checks (`Location`, its own logs and
errors), not a response's body or its other headers, so use `param` only for
a host you trust not to do that, and prefer the bearer form whenever the
API takes it. **Needs an app
and a kit that carry `param`**: an older app or kit refuses a manifest that
has it (unknown field), so do not ship one before both do.

**Signing in yourself.** A service whose keys expire (YouTube's OAuth
bearer) cannot be a pasted key. Say `"writable": true` on the `secret` need
and keep what you got with `achievehaus_sdk::action::secrets::set(token)`
(`ah_secrets_set(token, err)` in C, `set(token)` from `@achievehaus/plugin/secrets` in JS,
`Secrets.Set(token)` in C#):
the app stores it in the system's credential store under your source's own
name, sends it to every authority `inject` names (`inject` may be a list:
the refresh host and the API host), and never hands it back. `set("")` signs
out. The card says "Can sign you in itself". Only the action role may call
it today. Tell the person what to do (a device code) with a status note.

**Letting the app refresh it.** A refresh token goes in a request's *body*, which
`inject` never touches. Add a `refresh` section to the writable secret and the
app does the exchange itself:

```json
{ "secret": "youtube", "inject": "www.googleapis.com", "writable": true,
  "refresh": { "endpoint": "https://oauth2.googleapis.com/token", "client_id": "…" } }
```

What you `set` is then the **refresh token**. The app sends a `refresh_token`
grant (`client_id` in the form body, no client secret: a public client) to the
endpoint when a request to an `inject` authority needs an access token, and
sends the access token as that request's bearer. A refresh token the provider
rotates is written to the credential store, never to you; you hold neither token
after `set`. The endpoint must be `https://` and one of your http `needs` (the
person approves it with the rest), the source must declare an action (only that
role can keep a rotated token), and a source that watches the screen or has a
resolver is already refused any secret. The card adds "Can renew its sign-in with
{host}". Refused: a client secret, a plain-http endpoint, an endpoint not in
`needs`. A failed exchange sends the request with no key and waits 30 seconds
before asking again. Needs an app and a kit that know the field: an older one
refuses the manifest.

`achievehaus-plugin run` drives detectors and resolvers, not
actions -- try an action from the clip's menu in the app.

The popup **reader** of plugin API 2 (`template.reader`) is gone with that
API: a template pack reads its popup with its `read` table until the screen
role arrives (RFC 0003, extension 2).

**Built for another plugin API.** If you build your plugin against another
version of the plugin API, the app refuses it before it runs, in one sentence on its row: "built
for Achievehaus's plugin API 2; this app has 3 -- rebuild it with the plugin
kit 0.3 or later", or "... -- update Achievehaus" when it is the newer one.
`source.json`'s `"api"` is the same number, and the app refuses it the same way.

## `source.json`

```json
{
  "$schema": "./.achievehaus/source.schema.json",
  "api": 3,
  "source": {
    "id": "my-plugin",
    "name": "My Plugin",
    "family": "game_data",
    "applies_to": { "exe": ["MyGame"] }
  },
  "method": [{
    "id": "main",
    "name": "Asks the game",
    "every_secs": 1.0,
    "cooldown_secs": 5.0,
    "events": {
      "kill": {
        "label": "When you get a kill",
        "title": "You killed {victim}",
        "vars": { "victim": { "hint": "Who died", "example": "Yuumi" } }
      }
    },
    "settings": [{ "key": "port", "kind": "number", "label": "API port", "default": 2999 }]
  }],
  "plugin": {
    "component": "my_plugin.wasm",
    "needs": [{ "wasi": "http", "authority": ["127.0.0.1:2999"] }]
  }
}
```

An event's variables are the `{names}` in its title; `vars` only describes
them. The app also reads `source.toml`, the older spelling of the same thing; a
folder holds one or the other. Every source in this repository is JSON.

### A `path` setting's default

A `path` setting's `default` may be one text or a table per OS
(`{ "windows": "...", "macos": "...", "linux": "..." }`; an OS left out has no
default). The app works it out once, when the manifest loads, and the kit's
`run` and `test` do the same, through the same code. It may start from:

| placeholder | is |
|---|---|
| `${HOME}`, `${DOCUMENTS}`, `${CONFIG}`, `${LOCAL_DATA}` | the person's folders, where this machine has them (Documents redirected into OneDrive included) |
| `${CLIENT:steam}` | where the launcher's own program is installed (Steam's folder) |
| `${INSTALL:steam:1422450}` | where that launcher put that game (Steam's app id), in whichever of its libraries -- on another drive too -- holds it. Only if it is installed and the folder is there |

Never write the folder the launcher installs to by default (`C:/Program Files
(x86)/Steam/...`): the app would show a person who put Steam on `D:` or
`C:\Games` a folder that does not exist. A placeholder this machine cannot answer (Steam or
the game is not installed) leaves **no default**, never a guessed one, so the
setting is simply empty until the person fills it in. The launcher word is
`steam` for now; `${CLIENT:...}` and `${INSTALL:...}` with anything else, or in
the wrong shape, are refused at load. `${CLIENT:steam}/appcache/httpcache` and
`${INSTALL:steam:1422450}/game/citadel` are the Deadlock plugin's two. The same
placeholders work in a resolver's file grants. A value the person types is
theirs: it is saved only when they change the field, and then always wins; a
default is never written to their `settings.json`.

### Renaming a plugin: `formerly`

A source's `id` is what every clip and moment it saves is filed under, in the
person's own files, for good. Rename it and those keep the old id -- and since
nothing installed has that id any more, they lose their card, their pictures,
their name and their lane. Say what it was called before:

```json
"source": {
  "id": "deadlock",
  "formerly": ["deadlock-api"],
  ...
}
```

The app then treats everything filed under `deadlock-api` as `deadlock`'s: its
cards are drawn, its pictures fetched, it is called "Deadlock", it shares a lane
and a "Fired by" with the new clips. Nothing the person filed is rewritten.
Keep an old id in the list for as long as anyone may have clips from it.

A former id may not be the plugin's own, an app trigger's (`toast`, `hotkey`,
`stdin`, `ui`: `check` refuses it), or the id of a source installed now -- a
built-in or another plugin. The app refuses a plugin that claims one, and one
claiming an id another plugin already says it was, and says why on its row.
An older copy of the plugin still installed under its old id is that case:
remove one of the two.

An app older than `formerly` refuses the field (unknown field `formerly`), so
publish a manifest with it only once the app your players run understands it.

### When it runs: `applies_to`

Absent, the plugin runs with any game. With no game up, no plugin runs: the
app records nothing then, so there is nothing to find. Each list narrows it:

| key | runs while |
|---|---|
| `"game": [{ "provider": "steam", "id": "730", "name": "Counter-Strike 2" }]` | that game is played, by its launcher's id -- the same on every platform and install folder. Steam's app id, Epic's app name, GOG's product id. `name` is what the app shows while waiting. |
| `"exe": ["MyGame"]` | that executable (no `.exe`) is the game up |
| `"provider": ["steam"]` | any game from that launcher |

A game no launcher could identify runs every `provider` and `game` rule: the
app never rules a game out on a guess. So a game bought outside a launcher, or
one whose launcher the app does not know, still runs the plugin; add its `exe`
too if it has one you know. `achievehaus-plugin run` pretends the first game
the rule names is up.

### What a plugin may reach

Your plugin reaches nothing unless `plugin.needs` asks. The person installing
it sees these in plain words.

A Workshop item that asks for any of them waits for the person's OK (the
approval card) before it runs, and waits again when an update asks for more.
The one exception is the **verified tier**: an item whose owner on Steam is one
of Achievehaus's own accounts runs without the card and is shown as *Verified ·
by Achievehaus* -- with its grants listed, and with exactly the sandbox, the
refusals and the budgets of any other item. The app asks Steam for the owner each
time it starts; until Steam answers (or without Steam) an item is not
verified and waits for the card. A folder in `plugins/` or an unpacked zip is
never verified: it is already yours, and runs without a card anyway.

The `"wasi"` key names what the need reaches (`http`, `filesystem`): the
name is the sandbox's, kept as written so every published `source.json`
still loads.

| need | grants |
|---|---|
| `{ "wasi": "http", "authority": ["host:port"] }` | outgoing requests to these authorities only; `"insecure": true` accepts a self-signed certificate, loopback only. A grant reaches its authorities over `https://` only; the host's case and the scheme's default port (`:443`) do not matter, so `api.example.com`, `API.example.com` and `api.example.com:443` are one grant. `"scheme": "http"` also lets your plugin reach them over plain `http://` (Valve's replay servers are): the approval card says "without encryption", anything received that way can be read or changed on the way and is unauthenticated input, a secret is never sent over it, and it is refused with `insecure` and for a source with an action. Loopback (`127.0.0.1`, `localhost`) needs no scheme. The app now refuses a source that used plain `http://` to a host without saying so. One `*` in the host's first label stands for a server's number and nothing else: `replay*.valve.net` reaches `replay241.valve.net`, never `replay.valve.net`, `replayx.valve.net` or another domain; you write the domain after it out to at least two labels (`*.valve.net` and `replay*.net` are refused at load) |
| `{ "wasi": "filesystem", "read": ["${log_path}"] }` | these paths, read-only; `${key}` is a setting's value. `"wake": true` also has the app run `check` early when something in them changes ([below](#waking-a-method-when-a-folder-it-reads-changes)) |
| `{ "registry": ["HKLM\\SOFTWARE\\..."] }` | these keys and below, read-only, Windows only; for a resolver, and for a detector (`achievehaus_sdk::registry` in Rust, `@achievehaus/plugin/registry` in JS, `ah_registry_*` in C) |
| `{ "secret": "name", "inject": "host" }` | the app adds the person's key for `name` to requests to `host`, over `https://` only -- a request to the same host over plain `http://` goes without it; your plugin never sees it (`run` reads it from `ACHIEVEHAUS_SECRET_NAME`). `"inject"` may list several hosts; `"writable": true` lets your plugin keep its own sign-in (`secrets.set`, above); `"param": "y"` sends it as that query parameter instead of an `Authorization` header (see "A key in the query", below); with `"refresh": { "endpoint", "client_id" }` the app exchanges that refresh token itself ("Letting the app refresh it", above) -- a `refresh` and a `param` together are refused at load, the access token going out as the bearer header only |

### Waking a method when a folder it reads changes

A detector's `check` runs every `every_secs`. If your method reads a folder
another program writes to (a log, Steam's `httpcache`, an ingest tool's
output), you can ask for it to be checked **as soon as something there
changes** instead of waiting out the period:

```json
{ "wasi": "filesystem", "read": ["${ingest_dir}"], "wake": true }
```

A wake is only an earlier `check`: the same call, in the same role, under the
same budget and the same `cooldown_secs`, and nothing about your plugin, the
WIT or the SDK changes. It grants nothing, and the approval card is the same
with or without it: the app watches only the paths this same need reads,
never any other. What to rely on:

- **The timed check stays.** The OS can miss a change (a network drive, a
  filter driver), so keep `every_secs` at the cadence you would want without
  the flag -- a minute is right for a folder that changes now and then. A
  log-tail method that checks every 0.5 s keeps doing so; the wake adds early
  checks, it never slows the period.
- **Batched, not per change.** After a quiet spell the first change runs a
  check at once. Changes that come while the method is checking, or within
  3 seconds after its last check ended (any check, timed or early), are
  folded into one check at the end of that time; a check that takes longer
  than a second is left alone for four times its own duration instead, so a
  slow `check` on a busy folder is idle at least four fifths of the time.
  The 3 seconds is fixed, not a setting. The timed check restarts from each
  early one. A method with `every_secs = 60` on a folder that changes
  constantly is therefore checked about every 3 seconds, not every minute:
  give it a folder that changes when something worth reading happened.
- **A folder is watched with everything under it.** A file is watched through
  its folder, for that file's changes only (it need not exist yet). Reads of
  the folder, including your own `check`'s, are not changes.
- **A change before the watch is live** (the source has just started, and the
  OS is still being asked) is not seen by the OS; the app runs one catch-up
  check as soon as the watch is up, so it is covered, not left to the timer.
- **Only while it is checking.** The watch is open while the method's game is
  up (or `linger_secs` is running) and closed otherwise.
- **If the watch cannot be made** (the folder is on a drive that gives no
  notifications, the OS is out of handles) the app says so once in its log,
  without the path, and the method checks on its timer alone. Your plugin has
  nothing to handle. A watch that could not be made, or that dies later (the
  folder was removed), is not remade until the method next starts checking
  (its game starts again); the timer carries on meanwhile.

An app and a kit from before it refuse a manifest with `"wake"` (unknown
field), so you may use it only once the app and kit your plugin targets carry
it. `achievehaus-plugin run` does not watch: it still checks every
`every_secs`.

### What a plugin keeps: `/state`

Every role of your plugin gets one folder it may write, `/state`, with nothing
in `source.json` to ask for it (the approval card does not list it: it is
the app's folder). It is the only place your plugin writes. The roles run in
instances of their own, so it is also how one role tells another what it
worked out: the detector writes `state/matches.json`, the page reads it.

What belongs there: a cursor into a log (so a restart does not report the
whole log again), what an API last answered, a small cache, the rows a page
shows. What does not: **a secret** -- a key or a token belongs to the app's
credential store (`{ "secret": ... }` above); this is a plain folder on the
person's disk -- nor anything the person would want to keep if they removed
the plugin.

- **8 MiB, and 4096 files and folders.** Past that a write fails with "no
  space" (`insufficient-space`); the call it was made in goes on and its
  answer stands, the app's log says the folder is full once, and every write
  after fails the same way until your plugin removes something. Overwriting a
  file is not growth: only bytes past a file's end count.
- **Kept across updates.** It is the app's folder for your plugin
  (`<data folder>/<id>/state/`), never the folder Steam installs, so an
  update keeps it. A folder you placed in `plugins/` with the same id as a
  published item shares the item's state.
- **Deleted with the plugin.** Removing a subscribed plugin removes its
  settings, cache and state together.
- **Under `achievehaus-plugin run`** it is the project's
  `.achievehaus/state/<id>/`, which ignores itself, kept between runs;
  `--fresh` empties it.

In Rust: `achievehaus_sdk::state::path("matches.json")` is a `std::fs` path
inside it, and `state::read_json` / `state::write_json` keep a JSON value
there (written whole or not at all). Natively -- `cargo test` -- it is
`$ACHIEVEHAUS_STATE_DIR`. In C, `ah_state_read_json(name, &json, err)` and
`ah_state_write_json(name, text, err)` do the same (a missing file is `true`
with `json` NULL; `ah_json_quote` helps write the text), `ah_state_read` /
`ah_state_write` keep bytes, and `ah_state_path(name)` is a path for any
stdio call; built natively (a test), the folder is `$ACHIEVEHAUS_STATE_DIR`
too.

In TypeScript and JavaScript, `@achievehaus/plugin/state` has `readJson`,
`writeJson`, `read` / `readText` / `write` (bytes or text), `remove`, and
`path(name)`; every write goes to `name.partial` and is renamed into place,
and a write makes the folders it needs. A missing file reads as
`undefined`. It reads through the folders the app gives your plugin, so it runs inside
the app and the kit, not in a plain Node test.

```ts
import { readJson, writeJson } from "@achievehaus/plugin/state";

const seen = readJson<number>("cursor.json") ?? 0;
writeJson("cursor.json", seen + 1);
```

In C#, `State` has `Dir`, `Path(name)`, `ReadText` / `WriteText`, and
`ReadJson` / `WriteJson` -- every write to `name.partial`, renamed into place
-- either over `JsonNode` or through a `JsonTypeInfo<T>` from a
`JsonSerializerContext` of your own: a built plugin is trimmed, and
System.Text.Json's reflection is off in it. A missing file reads as null.
Outside the app (your plugin's own tests) it is `$ACHIEVEHAUS_STATE_DIR`,
else `achievehaus-state` in the temporary folder. A context costs size: the
same page plugin was 8.1 MiB with one, against 6.8 MiB for a plugin playing
every role over `JsonNode`.

```csharp
var seen = State.ReadJson("cursor.json")?["n"]?.GetValue<int>() ?? 0;
State.WriteJson("cursor.json", new JsonObject { ["n"] = seen + 1 });
// or, typed: State.WriteJson("matches.json", matches, MyJson.Default.ListMatch);
```

### Watching the screen: `watches`

Your source may ask the app to watch part of the game's screen for it -- a game's
own "boss defeated" banner, a kill feed -- with no code at all:

```json
"watches": [{
  "id": "boss",
  "region": { "rect": [0.30, 0.38, 0.70, 0.52], "anchor": "center" },
  "hz": 2,
  "trigger": { "match": ["positive/banner.png"], "threshold": 0.72 },
  "read": true,
  "min_consecutive": 2,
  "cooldown_secs": 8
}, {
  "id": "killfeed",
  "region": { "rect": [0.78, 0.04, 0.99, 0.22], "anchor": "top-right" },
  "hz": 4,
  "trigger": { "change": 0.12 },
  "read": { "lines": ["line*"], "drop": ["Assist"] },
  "title": "Kill feed: {line}"
}]
```

| key | what |
|---|---|
| `region.rect` | `[x0, y0, x1, y1]`, fractions of the window as drawn on a 16:9 screen; at most a quarter of it |
| `region.anchor` | `left`, `center`, `right` (or a corner): on a window that is not 16:9 the region keeps its shape and its distance from that side. Absent: it stretches with the window |
| `hz` | checks a second, 0.25 to 4. The app looks on the frames it already grabs |
| `trigger.match` | pictures in the folder, cropped to the region, with your `threshold` (and optional `negatives`, `weights`: `plate` or `content`) |
| `trigger.change` | the fraction (0..1) the region must change by; sighted once it has held still for two checks. **No default**: measure it on your frames |
| `read` | `true` reads the region's lines as `name`, then `description`; a table gives `lines` (the last may end in `*`) and `drop` |
| `title` | the clip's title over the read's variables. Absent: `{name}` when it reads, else the source's name |
| `crop.max` | for a screen role: hand it the region's pixels, shrunk to fit `[w, h]` (at most 640x360), as RGBA |
| `min_consecutive`, `cooldown_secs` | as a method's; the cooldown is at least 2 s |

In a pack -- no code -- each sighting is one clip, an event named after the
watch. At most four watches a source. **A source that watches the screen may not use the network**: a
manifest with a watch and an `http` or `secret` need is refused at load. A
Workshop item that watches asks first: the approval card draws the region on
the screen's outline, and an update that moves or grows it asks again.

A threshold is a calibration (`docs/detection/calibration.md`): try it on
labelled frames before you publish it.

### Reading the screen: the screen role

With code, a watch's sighting is not a clip by itself: the app hands it
to your plugin's screen role, which says what it was -- a kill or a death,
whose, which boss -- or nothing. Your source needs a method, whose `events`,
filters and cooldown are what `seen` answers; it is not polled, and it plays
no detector role. `new --role screen` writes a kill-feed reader; `run
--sighting tests/kill-feed` hands it the case's frames.

```rust
use achievehaus_sdk::prelude::*;
use achievehaus_sdk::screen::Read;

struct Feed { me: String }

#[derive(Deserialize)]
struct Settings { me: String }

impl Screen for Feed {
    type Settings = Settings;
    fn start(s: Settings, _: &Context) -> Result<Self> { Ok(Feed { me: s.me }) }
    fn seen(&mut self, s: &Sighting, out: &mut ClipEvents) -> Result<()> {
        let vars = Read::lines(["killer", "victim"]).drop(["KILL FEED"]).vars(&s.lines);
        let get = |k: &str| vars.iter().find(|(n, _)| n == k).map(|(_, v)| v.clone());
        if get("killer").as_deref() == Some(self.me.as_str()) {
            out.emit(ClipEvent::named("kill").var("victim", get("victim").unwrap_or_default()));
        }
        Ok(())
    }
}

achievehaus_sdk::export_plugin!(Feed: Screen);
```

In TypeScript and JavaScript, `Read.vars` answers an object:

```ts
import { Read, clipEvent, plugin } from "@achievehaus/plugin";

const feed = Read.lines(["killer", "victim"]).drop(["KILL FEED"]);

export default plugin({
  screen: {
    start: (s: { me: string }) => s.me,
    seen(me, sighting, out) {
      const { killer, victim } = feed.vars(sighting.lines);
      if (killer === me && victim) out.emit(clipEvent("kill", { victim }));
    },
  },
});
```

In C#, override `Seen`; `Read.Vars` answers the pairs in order, `Read.Map` a
dictionary:

```csharp
[Plugin]
public sealed class Feed : PluginBase
{
    static readonly Read Lines = Read.Lines("killer", "victim").Drop("KILL FEED");
    string me = "";

    public override void Start(Settings settings, Context context) => me = settings.GetString("me") ?? "";

    public override void Seen(Sighting sighting, ClipEvents events)
    {
        var v = Lines.Map(sighting.Lines);
        if (v.GetValueOrDefault("killer") == me && v.TryGetValue("victim", out var victim))
            events.Emit(new ClipEvent("kill").Var("victim", victim));
    }
}
```

Your C# plugin's start, which starts .NET's runtime, costs about 52M fuel; it
runs under the start budget (above), not the screen role's 50M a sighting.
`seen` itself costs 19k--154k fuel a sighting (measured through the app's
host).

In C, the sighting and every pointer in it are borrowed for the call;
`ah_read_*` is `Read`:

```c
static bool start(const ah_settings *s, void **state, ah_error *err) {
    feed *f = calloc(1, sizeof *f);
    snprintf(f->me, sizeof f->me, "%s", ah_settings_string(s, "me"));
    f->read = ah_read_new();
    ah_read_line(f->read, "killer");
    ah_read_line(f->read, "victim");
    ah_read_drop(f->read, "KILL FEED");
    *state = f;
    return true;
}

static bool seen(void *state, const ah_sighting *s, ah_events *out, ah_error *err) {
    feed *f = state;
    ah_vars *v = ah_read_vars(f->read, s->lines, s->nlines);
    const char *killer = ah_vars_get(v, "killer");
    if (killer && strcmp(killer, f->me) == 0) {
        ah_event *e = ah_event_new("kill");
        ah_event_var(e, "victim", ah_vars_get(v, "victim"));
        ah_emit(out, e);
    }
    ah_vars_free(v);
    return true;
}

AH_EXPORT_PLUGIN(.screen = {start, seen})
```

A `Sighting` carries the watch's `id`, when the frame was grabbed, a `match`
watch's `score` (and its picture, when it has only one), the region's `lines`
when the watch reads -- each with its box as fractions of the region -- and
its `crop` when the watch asks for one. `Read` is what the old readers
did: lines in order, or regions of the area, into your title's
variables, with the game's own words dropped. In C the same fields are
`s->watch`, `s->at`, `s->has_score`/`s->score`, `s->exemplar` (or NULL),
`s->lines`/`s->nlines` and `s->crop` (or NULL; `ah_image_pixel`).

- **Live moments.** The events go through the method's events, filters and
  cooldown as a detector's do; an `at` is ignored -- the sighting is now.
- **Nothing new, no call.** A sighting with no line read and a crop the same
  as the last one handed in is not handed in.
- **No network, whatever your plugin asks.** Your manifest may not name an
  `http` or `secret` need, and the role is linked with no authority: every
  request is refused before it leaves the machine.
- **Its budget**: 50M fuel and 250 ms a call (the table above). The app also
  counts everything it does for a source's watches -- the crop, the trigger,
  the OCR and `seen` -- and pauses a source over a tenth of a core across a
  minute: its row says "Paused: it used N% of a core..." and its page carries
  a note saying it used too much CPU while you played. Switching it on again
  resumes it.

`achievehaus-plugin run --sighting <frames/>` hands a folder of frames to the
screen role as the app's watch would (Start, above); a case's `sighting` holds
it to what it must say. Test `seen` natively too with
`Sighting::new("killfeed").with_lines([...])` (`new
Sighting("killfeed").withLines([...])` in JS, with a `new ClipEvents()`;
`new Sighting("killfeed").WithLines(...)` and `new ClipEvents()` in C#;
in C, a plain `ah_sighting` with an array of `ah_line`s, handed to `seen`
yourself).

## A page of your own

Your plugin may have pages of its own: a tab on its screen beside its settings
(the hub's row opens the first), drawn by the app with its own controls. You
declare a page in `source.json` as a list of **sections**, each one of the
app's views, with every word as a template; your plugin's **page role**
supplies only the variables. `new --role detector,page` (or any role beside a
page) writes one, and `achievehaus-plugin run --page [id] [--press <action>]`
prints it as the app draws it. Nothing of yours runs in the page, so it looks
like the app, follows its theme and language, and no page can do what the
app's controls cannot.

```json
"pages": [{
  "id": "matches",
  "label": "Matches",
  "sections": [
    { "view": "stats", "id": "tonight", "label": "The last 12 hours", "items": [
      { "label": "Matches", "value": "{matches}", "format": "number" },
      { "label": "Waiting for", "value": "{waiting}", "format": "number", "hint": "Records not in yet" } ] },
    { "view": "list", "id": "recent", "label": "Matches filed",
      "row": { "title": "{hero}{#result} · {result}{/result}", "detail": "{kills} kills · {deaths} deaths",
               "trailing": "{played_at}", "trailing_format": "relative",
               "image": "{hero_icon}", "opens": "session" },
      "empty": "No match filed yet" },
    { "view": "notes" },
    { "view": "settings", "keys": ["ingest_dir"] },
    { "view": "actions", "items": [{ "id": "refresh", "label": "Ask again now", "primary": true }] }
  ]
}]
```

| view | the app draws | your role supplies |
|---|---|---|
| `stats` | a row of tiles: a label, a value, a hint | one set of vars |
| `list` | rows: a picture, a title, a detail, a trailing value; a row may open the session its `at` (ms) fell in | one set of vars a row, at most 200 |
| `progress` | a labelled bar and "4 of 10" (`done`, `expected` templates, `{done}` and `{expected}` by default) | one set of vars |
| `notes` | your status notes, as the activity lines draw them | nothing |
| `settings` | some of your method's settings, by key, as the settings tab draws them | nothing |
| `actions` | buttons; at most one `primary` | nothing: a press calls `act`, then your detector's check early |
| `banner` | a sentence, `info` or `warn` (never an error: a failed source is its row's state); nothing when it renders empty | one set of vars |

- **Values are text, formatted by the app.** A var value is cleaned like a
  note (one line, no control or invisible characters) and cut at 200
  characters; markup is shown as the characters it is. A `format` --
  `number`, `percent` (out of 100), `duration` (ms), `time` and `relative`
  (an instant, ms since the Unix epoch or RFC 3339) -- is applied in the
  person's language; a value that is not what its format says is shown as
  written. A placeholder your role does not fill is empty, not `{kills}`.
- **Pictures** are `{asset:icons/haze.png}` (a file in your folder),
  `{cache:https://...}` or a URL var (a host `source.json` grants, fetched
  once by the app into your cache, never by the page), or one of the app's
  mark names (`guardian`, `walker`, `mid-boss`, ...). Anything else is no
  picture.
- **Every literal is a `messages/` key**, translated like the rest of your
  words: `page.<page>.label`, `page.<page>.section.<id>.label`, `.empty`,
  `.text`, `.row.title`, `.row.detail`, `.row.trailing`,
  `.item.<n>.label` / `.value` / `.hint`, and `page.<page>.action.<id>.label`.
  A catalog naming a key the pages do not have is refused by name.
- **Refused at load**, in words on the row: a view not in the table; a page
  with no sections; a page or section id twice; more than 8 pages, 16
  sections a page or 12 items a section; a `place` other than `plugin` and
  `session` (below), or a `session` page with `actions` or `settings`; an
  action id that is not
  lowercase letters, digits and dashes; a `settings` key no method declares;
  an `{asset:}` outside the folder or a `{cache:}` URL off your grants; pages
  without code.
- **At run time**, a section your role names that the manifest does not
  declare is dropped (the app's log says so at debug), one it leaves out is
  drawn empty, and an error -- your refusal, a trap, `view` past its 5 s --
  is the page's error state, in your words, with "Try again". A page shows
  each section's skeleton, in its shape, until the first answer.

The page role runs in **an instance of its own**: it cannot see what your
detector holds in memory. What a page shows is what it can read -- above all
what the detector keeps in `/state` (above). After the detector writes there,
it says so with `pages.changed("matches")`, and the app asks `view` again
while that page is on screen, at most once a second.

### A panel beside a session

A page with `"place": "session"` is not a tab: it is a panel under a
session's head, on Clips and in the couch's sitting, about that session
alone -- League's "Match 1 · Victory · 7/2/11" beside the sitting it was
played in. Deadlock's:

```json
{ "id": "match", "place": "session", "sections": [
  { "view": "stats", "id": "session", "items": [
    { "label": "Matches", "value": "{matches}", "format": "number" },
    { "label": "Kills", "value": "{kills}", "format": "number" } ] },
  { "view": "list", "id": "matches",
    "row": { "title": "{hero}{#result} · {result}{/result}", "detail": "{kills} kills · {deaths} deaths",
             "trailing": "{duration_ms}", "trailing_format": "duration", "opens": "moment" },
    "empty": "No match of this session has its record yet." } ] }
```

- **Where it shows.** Under each session of a game your `applies_to` names
  outright -- the launcher and id of the session's clips, or an executable
  -- and under any session you filed a moment in. Never on doubt: a game no
  launcher resolved is not yours for a panel, though your detector may run
  there. A source that is off has no panels.
- **Closed until opened.** The panel's head is the page's `label` when it
  has one, else your source's name, with a chevron; nothing is asked of your
  role until the person opens it. Open, it is drawn as a page is: each
  section's skeleton until your answer, your refusal as its error state with
  "Try again", the same views and words.
- **Your role is asked with the session's span**: `view(page, Some(span))`,
  `span.from` and `span.to` in ms since the Unix epoch -- the sitting as its
  head says it, its end *now* while it is still being played. A `plugin`
  page is asked with `None`. Answer only what happened in the span.
- **`pages.changed("match")` redraws every open panel of that page**, each
  asked again with its own session's span, at most once a second. Say it
  when what you keep changes, beside the `plugin` page's.
- **No `actions`, no `settings`**: a press calls `act`, which is asked
  without a span, and a setting is your source's, not one session's. Both
  are refused at load.

In Rust, implement `Page` and build the answer with `PageData` and `Vars`:

```rust
use achievehaus_sdk::page::{self, Page, PageData, Span, Vars};
use achievehaus_sdk::{state, Context, NoSettings, Result};

struct Matches;

impl Page for Matches {
    type Settings = NoSettings;
    fn start(_: NoSettings, _: &Context) -> Result<Self> {
        Ok(Matches)
    }
    fn view(&mut self, _page: &str, _scope: Option<Span>) -> Result<PageData> {
        let kept: Vec<(String, u32)> = state::read_json("matches.json")?.unwrap_or_default();
        Ok(PageData::new()
            .vars("tonight", Vars::new().var("matches", kept.len()))
            .rows("recent", kept.iter().map(|(hero, kills)| {
                Vars::new().var("hero", hero).var("kills", kills)
            })))
    }
    // `act` defaults to the page again; the app then runs the check early.
}

// In the detector, after it writes the file:
// page::changed("matches");
```

In TypeScript and JavaScript, the role is `page: { view, act }` (`act`
optional, the page again by default), the answer a `PageData` -- or the
same as a plain object, a section's id to its vars or to an array of rows.
A value is any number, string or boolean, and a `Date` is its Unix
milliseconds (what `time` and `relative` read):

```ts
import { PageData, plugin } from "@achievehaus/plugin";
import { changed } from "@achievehaus/plugin/pages";
import { readJson, writeJson } from "@achievehaus/plugin/state";

interface Match { hero: string; kills: number }

export default plugin({
  detector: {
    check() {
      // ... after it keeps a match:
      // writeJson("matches.json", matches); changed("matches");
    },
  },
  page: {
    view() {
      const kept = readJson<Match[]>("matches.json") ?? [];
      return new PageData()
        .vars("tonight", { matches: kept.length })
        .rows("recent", kept.map((m) => ({ hero: m.hero, kills: m.kills })));
    },
  },
});
```

In C#, override `View` (and `Act`, which is the page again by default), with
`PageData` and `Vars`; a value is formatted in the invariant culture, so a
`time` is the Unix milliseconds you give it. `Pages.Changed("matches")` from
any role says the page changed:

```csharp
public override PageData View(string page, Span? scope)
{
    var kept = State.ReadJson("matches.json") as JsonArray ?? new JsonArray();
    return new PageData()
        .Vars("tonight", new Vars().Var("matches", kept.Count))
        .Rows("recent", kept.Select(m => new Vars().Var("hero", (string)m!["hero"]!).Var("kills", (int)m["kills"]!)));
}
```

`scope` is the session's `Span` for a `session` page (`scope.Holds(at)`),
null for a `plugin` page. `sdk/csharp/examples/tally` is a detector and its
page sharing `/state`, measured through the app's host.

In C, `view` fills `out` section by section: `ah_sections_vars` is a
`stats`, `progress` or `banner` section's one set (replacing what it held),
`ah_sections_row` a new `list` row; both are borrowed from `out`, and every
value is copied. `act` may be NULL: a press then answers the page as `view`
draws it.

```c
static bool view(void *state, const char *page, const ah_span *scope, ah_sections *out,
                 ah_error *err) {
    ah_json *kept;                                       /* [{"hero": ..., "kills": ...}] */
    if (!ah_state_read_json("matches.json", &kept, err)) return false;
    ah_vars_set_int(ah_sections_vars(out, "tonight"), "matches", (long long)ah_json_len(kept));
    for (size_t i = 0; i < ah_json_len(kept); i++) {
        const ah_json *m = ah_json_at(kept, i);
        ah_vars *row = ah_sections_row(out, "recent");
        ah_vars_set(row, "hero", ah_json_string(ah_json_get(m, "hero")));
        ah_vars_set_int(row, "kills", (long long)ah_json_number(ah_json_get(m, "kills"), 0));
    }
    ah_json_free(kept);
    return true;
}

AH_EXPORT_PLUGIN(.detector = {start, check}, .page = {NULL, view, NULL})
/* and in check, after ah_state_write_json("matches.json", ...): ah_pages_changed("matches"); */
```

`achievehaus-plugin check` names the pages it found and probes the page role
like any other. The Deadlock plugin (`achievehaus/plugin-deadlock`) is the worked example: its
detector keeps the matches it filed in `/state/matches.json`, its page lists
them, in English and Portuguese (`messages/`); `sdk/js/examples/match-log` is
the same shape in TypeScript, `sdk/csharp/examples/tally` in C#, and
`sdk/c/test/roles/page` a small one in C.
