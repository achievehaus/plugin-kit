# Publishing

Plugins ship on the Steam Workshop: people subscribe to your item in Steam,
and Achievehaus picks it up and keeps it up to date. You set this up once.
After that, a release is one `git tag`.

You need the project on GitHub with a green run ([the pipeline](ci.md)), and
a Steam account that owns Achievehaus.

## 1. Decide which Steam account owns the item

The account that creates a Workshop item owns it for good: Steam cannot move
an item to another owner. The same account uploads every release, so its
session ends up in a GitHub secret. Pick that account before you make
anything.

## 2. Make the Workshop item, once

The pipeline only ever updates an item that exists. You make it once, by
hand, with [SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD).

Build what ships:

```sh
achievehaus-plugin pack        # writes dist/<id>/
```

Write a file `item.vdf` anywhere outside the project, with absolute paths:

```
"workshopitem"
{
  "appid" "5406160"
  "publishedfileid" "0"
  "contentfolder" "C:\\path\\to\\my-plugin\\dist\\my-plugin"
  "previewfile" "C:\\path\\to\\preview.png"
  "visibility" "2"
  "title" "My plugin"
  "description" "What it clips, and for which game."
  "changenote" "First version"
}
```

`5406160` is Achievehaus. `"publishedfileid" "0"` asks Steam for a new item.
`"visibility" "2"` keeps it private while you try it; you change that on the
item's own page when it is ready (`0` is public, `3` is unlisted).

Upload it, signed in as the owner:

```sh
steamcmd +login <account> +workshop_build_item /absolute/path/to/item.vdf +quit
```

SteamCMD writes the new item's number back into `item.vdf`, as
`publishedfileid`. That number is what the pipeline needs; it is also the
number at the end of the item's URL on Steam.

The title, description, preview and visibility are yours to edit on the
item's page from here on. A release changes only the content, the change note
and the tags.

## 3. Give the pipeline a Steam session

A pipeline cannot type a Steam Guard code, so it reuses a session you create
once. Do it with a SteamCMD in a folder of its own, so the session holds this
account and nothing else.

**Windows** (PowerShell):

```powershell
New-Item -ItemType Directory -Force C:\steamcmd-ci | Out-Null
Invoke-WebRequest https://steamcdn-a.akamaihd.net/client/installer/steamcmd.zip -OutFile $env:TEMP\steamcmd.zip
Expand-Archive $env:TEMP\steamcmd.zip C:\steamcmd-ci -Force

# asks for the password and the Steam Guard code
C:\steamcmd-ci\steamcmd.exe +login <account> +quit

$vdf = 'C:\steamcmd-ci\config\config.vdf'
[Convert]::ToBase64String([IO.File]::ReadAllBytes($vdf)) | gh secret set STEAM_CONFIG_VDF
gh secret set STEAM_USERNAME --body <account>
```

**macOS** (SteamCMD is Intel-only: Apple silicon needs Rosetta):

```sh
mkdir -p ~/steamcmd-ci && curl -fsSL \
  https://steamcdn-a.akamaihd.net/client/installer/steamcmd_osx.tar.gz | tar -xz -C ~/steamcmd-ci

# asks for the password and the Steam Guard code
HOME=$HOME/steamcmd-ci/home ~/steamcmd-ci/steamcmd.sh +login <account> +quit

vdf="$HOME/steamcmd-ci/home/Library/Application Support/Steam/config/config.vdf"
base64 -i "$vdf" | gh secret set STEAM_CONFIG_VDF
gh secret set STEAM_USERNAME --body <account>
```

Run the `gh` lines from the project's folder, so they land on its repository.
Without `gh`, paste the two values in the repository's Settings, Secrets and
variables, Actions.

`<account>` is the name you sign in with, which is not always the name on
your profile. The secret is a login to that account: keep it in GitHub's
secrets and nowhere else. When uploads start failing with a login error, the
session has expired; run the login and the two `gh secret` lines again.

## 4. Tell the pipeline which item

```sh
gh variable set WORKSHOP_ITEM_ID --body <the item's number>
```

## 5. Release

```sh
# set "version": "0.2.0" in source.json, add a section to CHANGELOG.md, commit, then
git tag v0.2.0 && git push --tags
```

The tag's run builds, checks and tests as every push does, then uploads
`dist/<id>/` as your item's new version. Subscribers get it from Steam.

The tag must be `v` plus `source.json`'s version. Ask the kit before you
push:

```sh
achievehaus-plugin version --tag v0.2.0     # prints "release", or says why not
```

**What Steam shows as the change note** is the first of these that exists:
the tag's own message (`git tag -a v0.2.0 -m "Fixed kills with an assist"`),
the version's section in `CHANGELOG.md` (`## 0.2.0`), the body of a GitHub
release you wrote for the tag beforehand, or just the plugin's name and
version.

## Pre-releases

To let testers try a version before everyone gets it, make a second item the
same way (step 2) and set its visibility to unlisted. Then:

```sh
gh variable set WORKSHOP_PREVIEW_ITEM_ID --body <the second item's number>
# set "version": "0.2.0-pre.1" in source.json, commit, then
git tag v0.2.0-pre.1 && git push --tags
```

A `-pre.<n>` version goes to that item and never to the one everyone has.
Send your testers its link. Any other suffix (`-rc.1`, `-beta`) is refused.

## How people find your plugin

Achievehaus has a **Find plugins** page that searches the Workshop. It lists
the items made for the games a person plays first, and it knows which game
an item is for by the item's tags.

The kit derives the tags from `source.json`: the games in `applies_to`, the
launchers, the roles. See them with:

```sh
achievehaus-plugin tags
```

Setting tags on Steam takes a key that only Achievehaus's own repositories
hold. Your release goes out without it; the run warns and lists the tags it
did not set, and people find your plugin by searching for its title. So give
the item a title and a preview that say which game it is for.

## What the person installing it sees

A Workshop plugin runs only after the person approves it. Achievehaus shows
them, in plain words, everything your `source.json` asks for: each folder it
reads, each host it talks to. Ask for the narrowest thing that works, and
expect the question to come back when an update asks for more.

## Checklist

- [ ] `achievehaus-plugin test` passes and the pipeline is green
- [ ] the item exists, made by the account that owns it
- [ ] `STEAM_USERNAME` and `STEAM_CONFIG_VDF` are set as secrets
- [ ] `WORKSHOP_ITEM_ID` is set as a variable
- [ ] `source.json`'s version is the tag, without the `v`
