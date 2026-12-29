# AGENTS.md: Privacy Panel

## What this project is

A GTK4/libadwaita app in Rust that finds the privacy settings of the apps on a Linux computer
(desktop, browsers, apps, portal/Flatpak/Snap permissions and system services), shows them in one
place and lets the user change them one by one, per app or all at once. Every change is recorded
and can be undone. Cargo workspace: `crates/core`, `crates/gui`, `crates/helper` (the root helper
run with `pkexec`). App definitions in `data/apps/*.toml`. The repo is public on GitHub; licence
GPL-3.0-or-later.

## Build and test

Needs Rust 1.87 or newer, GTK 4.14+ and libadwaita 1.6+.

```sh
cargo build --release                          # ./target/release/privacy-panel
cargo test                                     # backends, helper whitelist, fake-home end to end
./target/debug/privacy-panel --dump-json       # what it finds on this computer (read only)
PRIVACY_PANEL_ADMIN_DRY_RUN=1 ./target/debug/privacy-panel   # system changes only logged
./install.sh                                   # system-wide install (sudo); ./install.sh uninstall
tools/build-appimage.sh                        # AppImage in dist/ (needs Docker)
tools/test-appimage.sh                         # start the AppImage on old distributions
```

Headless screenshots: `GDK_BACKEND=broadway` with `gtk4-broadwayd`, then
`privacy-panel --selftest-screenshot DIR`.

## Conventions

- **Test without changing real settings:** use `cargo test` (fake home), `--dump-json` (read only)
  and `PRIVACY_PANEL_ADMIN_DRY_RUN=1`. Don't apply changes to a real user's settings or the system
  while testing.
- **Never guess.** When the app knows no settings for an app, it says so.
- **Edit in place:** only the one line or value concerned changes; comments, order and formatting
  elsewhere are kept. Symbolic links are written through, not replaced. Firefox prefs go into a
  marked block in `user.js` plus `prefs.js`.
- **Every change is undoable:** back up a file to `~/.local/state/privacy-panel/backups/` before
  changing it, and record before/after values in `history.jsonl`.
- **Settings the running app overwrites** (browsers, VLC, LibreOffice, Transmission and so on)
  stay locked with "Close ... first" until that app is closed.
- **The root helper only accepts the exact settings and values listed in
  `crates/core/src/admin.rs`.** It never takes a file path or command from the request. Keep it
  that way; the tests check the whitelist.
- **AppImage:** the root helper is copied to `$XDG_RUNTIME_DIR/privacy-panel/` before `pkexec`
  runs it, because root cannot read inside a running AppImage.
- Built-in `data/apps/*.toml` files are compiled in; rebuild after editing them.

## Shared rules (all of the owner's projects)

- **Do it now:** do what is asked for now. Do not move it to later, to the next release or to TODO.md unless the request says so; writing it in TODO.md is not doing it. If something really stops it, say so at once, in the first line of the reply, with the reason and one question. A guess about battery, time, cost or risk is not a reason: ask. A reported fault is a request to fix it. This lifts no other rule. Before saying "done", go through everything that was asked for and list first what is not done.
- **Git:** commit after each logical step and push straight after every commit.
- **No long dashes,** in any language: no em dash (U+2014), en dash (U+2013), figure dash (U+2012) or horizontal bar (U+2015). This covers code comments, commit messages, docs, game and UI text, letters and chat. Use a comma, colon, full stop or brackets instead, an ordinary hyphen (-) in compound words, and "to" / «til» or a hyphen in ranges (1990-1995). Only text that must match a real source exactly (real program output, a quoted title) keeps its dashes.
- **Words:** never use the Norwegian word «ærlig» in anything written in the owner's name.
- **Privacy:** never put the owner's name or e-mail address in a User-Agent or any request to an outside service; use a generic User-Agent. Secrets and test-account files are never printed, copied or committed.
- **Texts for the owner or sent in the owner's name:** everything in writing. No phone numbers or "call me" in letters, and never ask for a written reply (the recipients have no other way to reach the owner, so it is not mentioned at all). Only when a contact form demands a phone number, say that all contact is by e-mail only.
- **Writing for the owner:** short sentences, bullet lists, bold lead-ins.
- **Clean builds:** clean the build tree (old outputs and intermediate folders for that target) before every build that someone will run or test, and check that what you hand over is fresh, the expected version and the right variant. Never remove anything the build does not recreate (keystores, downloaded SDKs, third_party/).
- **Databases:** never write directly to a live database and never point a test suite at one. Live changes go only through owner-approved migrations and the project's scripts. One connection per script, no tight query loops.

## Shared rules for projects that ship builds

- **Stripped releases:** every release build is stripped: every ELF, .exe, .dll and .so shipped (bundled libraries and the APK's lib/*/*.so included), enforced by a check in the release script that stops the release.
- **Android signing keys** live in the project under android/ (release *.jks with keystore.properties, and debug.keystore). Debug builds are signed with android/debug.keystore, never the shared ~/.android/debug.keystore. Keys are git-ignored and never committed.
