# AGENTS.md

Guidance for coding agents working on GZDoom Portable. Read this before changing
anything. This file is repository guidance and is **not** copied into the player
builds.

## What this project is

A portable, offline Doom launcher that runs from a `file://` page on a USB stick
or a normal folder. It ships three single-threaded WebAssembly engines:

| id | Engine | Boot path |
| --- | --- | --- |
| `gzdoom` | GZDoom 4.11.3 | Web Worker + OffscreenCanvas |
| `gzdoom414` | GZDoom 4.14.2 (Experimental) | on the page, own canvas + AudioContext |
| `uzdoom` | UZDoom 4.14.3 (Experimental) | Web Worker + OffscreenCanvas |

This repository is the launcher's source. `tools/build.py` generates the two
player folders in `builds/` (ignored by git); players only ever open
`index.html`.

No game data, server, installation, account, telemetry or network request is
part of the runtime. The player supplies an IWAD at runtime.

The worker engines need Web Workers, OffscreenCanvas, WebGL2 and JSPI; UZDoom's
bundle also needs `DecompressionStream`. GZDoom 4.14.2 needs WebAssembly and
WebGL2, not JSPI. IndexedDB is needed for saves that survive a tab close.

## Hard constraints

- **`file://` must keep working.** A page opened from disk may not `fetch()` its
  own files, use ES module imports in the boot path, or start a worker from a
  `file://` URL. Engine payloads arrive as classic `<script>` files and are
  turned into Blob workers. Do not add a network request, `fetch()`, XHR, module
  import or server dependency to boot.
- **No threads.** These builds are single-threaded; no `SharedArrayBuffer`, no
  pthreads, no COOP/COEP headers. The worker engines need JSPI; 4.14.2 needs
  only WebGL2.
- **Never commit game data or player data.** No `.wad`, `.pk3`, `.ipk3`, `.zip`
  game files, no save archives, no `builds/`, no extracted engine inputs. See
  `.gitignore`; CI also rejects game-data extensions.
- **Keep saves compatible.** IndexedDB database `gzdoom-portable` (version 2)
  and its stores (`files`, `meta`, `games`, `gamedata`), the profile folder
  layout and the save-name prefixes are user data. Migrate, do not reset. A
  change that renames a key must read the old keys and move them.
- **Stay offline.** No analytics, tracking, remote assets, CDN fonts or update
  checks. Everything needed at runtime is in the folder.
- **No unverified claims.** Frame rate, memory, load time, browser support and
  feature claims must be measured or directly observed. Put historical
  measurements in `docs/CHANGELOG.md`, not the player docs.
- **No key-binding lists in documentation.** Binds live in Settings → Input and
  in the generated config; docs may mention that bindings exist, not enumerate
  them.
- **Do not present a closed browser list.** Say "most modern browsers" and state
  the actual requirements (WebGL2; JSPI for the two worker engines). The project
  is tested on current Chromium, which is a testing note, not the support set.

## User preferences

- **Plain, friendly language, readable by a school kid.** Short sentences, no
  jargon where a normal word works. The README is the model.
- **Honesty over polish.** If something is untested or limited, say so. Never
  describe the browser as writing to the USB; it cannot.
- **Monochrome UI.** Black/white/grey, compact cards, engine badges. Do not
  introduce a colour theme, gradients, illustrations or a redesign.
- **Smallest complete change.** Delete dead code before adding abstraction. No
  framework, package manager, dependency, build daemon or config layer unless
  the task truly needs it. Keep existing structure and naming.
- **Player docs stay current; history stays in the changelog.** Do not grow the
  README into an engineering notebook.
- **Generated output is not source.** Change the source and regenerate; do not
  hand-edit `builds/` or the packed engine files.
- Commit only when asked. Push only when asked. Do not add a commit footer if
  the repository/user asks for no attribution.

## Repository layout

```
index.html                  launcher markup, help, settings, modals
launcher.js                 UI, storage, profiles, ZIP import/export, boot paths
engines.js                  engine registry; the picker and requirements read it
engine/
  engine.worker.js          shared worker runtime for 4.11.3 and UZDoom
  gzdoom/portable-engine.js generated: worker + loader + wasm (GZP_ENGINE)
  gzdoom/portable-data.js   generated: support PK3s (GZP_DATA)
  gzdoom414/glue.js         upstream Emscripten glue for 4.14.2
  gzdoom414/driver.js       local driver: file:// byte hooks, start, save export
  gzdoom414/wasm-b64.js     wasm as a classic script
  gzdoom414/data-b64.js     engine data as a classic script
  gzdoom414/README.txt      provenance/behaviour notes for this build
  uzdoom/bundle.js          generated GZ_ENGINE_BUNDLE (gzip + base64)
  uzdoom/README.txt         provenance/behaviour notes for this build
tools/
  build.py                  writes builds/normal and builds/lite
  make-portable.py          repacks the 4.11.3 bundle from its raw inputs
  make-uzdoom-bundle.py     repacks the UZDoom bundle from uzdoom-src
  verify.py                 release checks (worker parity, version, registry)
dev/
  cdp.py                    stdlib Chrome DevTools Protocol test client
  AUDIO_PERFORMANCE_REPORT.md  engineering record for the audio/pacing work
docs/                       contributor/engine/compatibility/changelog docs
backups/ saves/ config/     player-facing placeholder folders and READMEs
licenses/                   GPLv3 and third-party notices
PROVENANCE.md               upstream tags, commits, build sources, verification
README.md                   the main player documentation shipped
```

`docs/` is **not** shipped in `builds/`; the README links to it with full GitHub
URLs. `AGENTS.md`, `dev/` and the per-engine `README.txt` notes are not shipped
either; the release folders carry `PROVENANCE.md` and `licenses/` instead.

## How it works

### Startup

1. `engines.js` defines the registry and browser capability checks.
2. `launcher.js` detects capabilities (WebGL2 with retries, worker,
   OffscreenCanvas, JSPI, IndexedDB), opens the database, loads settings and the
   remembered engine (`localStorage` key `gzportable.engine`, default
   `gzdoom`). If that engine is gone, fall back to the first runnable one.
3. Engine cards are built from the registry; per-engine settings are stored as
   `settings:<id>` in the `meta` store. The shared `settings` record remains for
   older builds.
4. The player adds one IWAD plus optional add-ons by picker or drag/drop. WAD
   headers are inspected: exactly one IWAD is required; PWADs/PK3/IPK3/ZIP files
   are load-order add-ons.
5. Launch validates that engine's requirements, builds arguments, computes the
   save profile, restores only that profile, caches the game bytes for Recent
   games when allowed, then boots. Bundled archive names are reserved: a user
   file called `gzdoom.pk3` is renamed instead of replacing the engine's own.
   Worker launch transfers (and detaches) the byte buffers, so the cache is
   written **before** boot and a retry re-reads the picked `File`; never assume
   `entry.bytes` still holds data after a launch attempt.

### Boot paths

`engines.js` `boot` selects the path; `launcher.js` must branch on boot type,
never on engine id.

**`worker` + `binaries.bundle`** (UZDoom): a classic script defines
`window.GZ_ENGINE_BUNDLE = { loader, worker, wasm, gzip, archives }`. The
launcher gunzips/base64-decodes it, builds
`self.__GZP_LOADER_SRC = ...;` + the worker source into a Blob, transfers the
canvas and engine bytes, and sends a `boot` message.

**`worker` without a bundle** (4.11.3): `binaries.loader` and `binaries.data`
load the `GZP_ENGINE` / `GZP_DATA` globals. Those global names are specific to
this build; a new worker engine should ship a bundle instead.

**`inline`** (4.14.2): the launcher creates a real canvas and loads
`binaries.wasm`, `binaries.data`, then `binaries.driver`. The driver's
`GZ414.start()` receives the canvas, files, stateFiles, optional config, args,
the `uncapped`/`capFps` pacing flags and the `onLog`/`onReady`/`onAbort`
callbacks; it hooks Emscripten's `getPreloadedPackage` and `wasmBinary` so the
glue never fetches anything. `uncapped`/`capFps` select rAF pacing for VSync
versus the driver's own limiter. It runs one session per page load; leaving the
game reloads the launcher.

**`external`**: not bundled; `blockedReason` is shown and Start stays disabled.

### Worker runtime

`engine/engine.worker.js` is shared by 4.11.3 and UZDoom. It:

- replaces `setTimeout(0)` with a `MessageChannel` task to avoid Chromium's
  4 ms clamp on the engine's per-frame `emscripten_sleep(0)`;
- provides the minimal `window`, `document`, `location` and `navigator` shims
  SDL2/Emscripten expects;
- installs a fake `AudioContext` and posts PCM chunks to the page, which owns
  the real context and plays them through BufferSourceNodes (stereo; positional
  panning is flattened);
- forwards keyboard, mouse, wheel, pointer-lock, visibility and focus events
  from the page;
- watches the engine's MEMFS save/config tree and posts changed files to the
  launcher;
- handles `fs-get-all`, `fs-write`, `fs-tree`, `release-gl`, logs, frame stats and
  shutdown (`engine-exit`).

Before terminating a worker, `endGame()` sends `release-gl` and waits for the
worker to hand its WebGL context back. Skipping that can leave the next engine
unable to obtain a context, which surfaces as a false "enable hardware
acceleration" error.

Editing the worker requires repacking **both** bundles; `tools/verify.py` fails
if their embedded worker differs from the source.

### Saves and storage

The IndexedDB database is `gzdoom-portable`, version 2:

- `files` (keyPath `key`) — every captured save/config/screenshot row.
- `meta` (keyPath `id`) — settings, `settings:<engine>`, `lastProfile`,
  `lastSaveAt`.
- `games` / `gamedata` (keyPath `id`) — recent-game metadata and cached game
  bytes, separate from saves. Up to 10 rows are kept; the UI shows 7. Caching is
  skipped above 96 MB or when the quota margin is tight.

If IndexedDB is unavailable the same interface falls back to in-memory maps and
the UI warns that saves only live in the tab.

Profiles isolate saves by engine **and exact game file set**:
`prof/<engine>-<slug>-<hash>/`. Rows look like
`prof/<profile>/saves/<game>/<prefix><slot>.zds`, with config under `config/`.
Only the current launch's profile is restored, otherwise GZDoom's Load Game menu
would list every engine's and every game's saves.

`toStoreKey` inserts the engine's `keyPrefix` after the folder (`uz-` for
UZDoom) and the profile folder in front; `fromStoreKey` reverses it and rejects
other profiles. `adoptUnprofiledSaves` migrates pre-profile rows and imported
archives (`prof/_imported/`) by matching the game identity/base name; rows with
add-on names are deliberately not adopted.

GZDoom 4.11.3 writes under `~/.config/gzdoom`, UZDoom under
`~/.local/share/games/uzdoom/savegames`, and 4.14.2 under `/Save` (HOME is unset
in that build). The worker polls its tree about every 1.5 s; the inline path
polls `GZ414.saveStats()` every 2 s and on page hide.

Export builds a ZIP in the page (`README.txt`,
`config/portable-settings.json`, profile rows). Import accepts current and old
layouts, validates paths, stores everything, and writes only the matching
profile into a live worker's MEMFS. The browser never writes the ZIP to disk
itself.

### UI and behaviour

- One game at a time; the launcher is hidden while playing.
- Start opens the engine's own title screen. There is deliberately **no
  `-warp`**; the player chooses New Game/difficulty/episode.
- `storesavepic 0` is passed to all engines because the screenshot pass breaks
  or loses the GPU context. Saves are complete; only the load-menu thumbnail is
  missing.
- GLES is the only backend; the 4.11.3 GL3+ path falls into software under wasm.
- Texture filtering is normalised across engines; frame rate is Uncapped by
  default, with VSync (monitor refresh) and Custom modes. Resolution, filtering,
  sensitivity, invert-Y and music apply on the next launch; fullscreen and the
  FPS counter apply live, and so does volume on the two worker engines (4.14.2
  owns its audio and takes the setting on the next launch).
- The wheel is replayed as weapon-cycle key input for 4.11.3 because its SDL2
  layer registers no wheel listener; 4.14.2 handles it natively.
- Pointer lock is requested by the launcher on every engine. 4.14.2 never asks
  for it itself.
- Gamepads are read directly by the engine; touch input is not implemented.
- Failure surfaces as the boot/fatal screen and the engine log (Settings →
  Engine log), not a silent console error.

## Where to make common changes

- **Player-facing text, help, settings layout:** `index.html` (and the shipped
  README). Rebuild so `builds/` gets the new page.
- **A new setting:** add it to `DEFAULT_SETTINGS`, add the control in
  `index.html` / wire it in `init()`, and, if the engine needs an argument,
  append it in `readSettingsArgs()`. Settings are per engine; keep the shared
  record working for older installs.
- **Engine metadata/requirements:** `engines.js`, then `docs/ENGINES.md`. Do not
  add a field the launcher does not read; `verify.py` enforces the allowlist.
- **A new boot path or engine-kind behaviour:** `bootWorker()` /
  `bootInline()` in `launcher.js`; branch on `boot`, never on an engine id.
- **Engine runtime behaviour:** `engine/engine.worker.js` for the worker
  engines, `engine/gzdoom414/driver.js` for 4.14.2. Repack affected bundles
  afterwards.
- **What ships / the lite build:** `tools/build.py` (`COPY`, and the three
  `lite_*` functions).
- **UI styling:** CSS at the top of `index.html`. Keep the monochrome look.

## Build and verify

Requirements: Python 3, Node only for syntax checks. No package manager.

```sh
python3 tools/build.py              # builds/normal + builds/lite
python3 tools/build.py --normal     # one folder
python3 tools/build.py --lite
python3 tools/build.py --check      # size report, writes nothing

python3 tools/verify.py             # bundles/version/registry; exit 1 on failure
python3 -m py_compile tools/*.py dev/*.py
node --check launcher.js
node --check engines.js
node --check engine/engine.worker.js
node --check engine/gzdoom414/driver.js
```

`builds/` is generated from the source tree and ignored. `builds/normal` is
about 82 MB in 18 files; `builds/lite` is about 61 MB and is produced by
stripping `game_widescreen_gfx.pk3` from all three containers (plus the
launcher's PK3 list), so status bars/menus use the classic 4:3 art. `build.py`
writes folders only; the release ZIP archives named in the README are packaged
outside these tools.

### Repacking generated engines

- 4.11.3: `python3 tools/make-portable.py` restores missing raw inputs from the
  current bundle, then rewrites `engine/gzdoom/portable-engine.js` and
  `portable-data.js`. `--from-bundle` rewrites every input.
- UZDoom: `python3 tools/make-uzdoom-bundle.py --from-bundle` unpacks the current
  bundle, rewrites it, and leaves inputs in ignored `engine/uzdoom-src/`.
  `--fetch` is a maintainer-only way to download the upstream port; never add a
  runtime network path.
- 4.14.2: `driver.js` is local source; `glue.js`, `wasm-b64.js` and
  `data-b64.js` are the upstream build repackaged. Do not regenerate them
  unless replacing the engine, and keep `PROVENANCE.md` accurate.

After repacking, run `tools/verify.py`, rebuild both folders, and boot the
affected engine. Commit generated bundles only when their source changed; do not
hand-edit them (`.gitattributes` marks them `-text`).

### CI

`.github/workflows/check.yml` runs on push/PR: `py_compile`, `node --check`,
rejects tracked `.wad/.pk3/.ipk3/.zip`, and runs `tools/verify.py`. It does not
build the release folders.

### Versioning

`APP_VERSION` in `launcher.js` and the `#version-chip` text in `index.html` must
match; `verify.py` checks this. A release bumps both, adds a player-facing
`docs/CHANGELOG.md` entry, and follows `docs/CONTRIBUTING.md`'s checklist.

## Testing

Minimum for a normal change: the smallest relevant compile/type check, plus
`tools/verify.py` and `tools/build.py`. Do not rebuild and boot all engines for
a text-only change.

For behaviour changes, test from `builds/normal` (not the source root, so the
shipped layout is exercised):

1. Open `builds/normal/index.html` from disk in a real browser window.
2. Pick an IWAD (Freedoom works), start each engine, wait for the title screen.
3. Save once, quit, confirm the Save data count rises; start again and confirm
   the save is listed/restored.
4. For UZDoom/4.14.2, verify the engine-specific save prefix/profile and the
   one-session-per-page-load reload.

On this development machine the test IWAD is
`wads/freedoom/freedoom1.wad` (ignored), and the local harness uses
`dev/cdp.py` with the Brave binary at `/opt/brave-origin-bin/brave` in a
separate `--user-data-dir`; adjust those paths on another host. Useful CDP
pattern: set files on `#file-input`, click `#btn-play`, select an engine card via
`#engine-list [data-id="…"]`, read `#game-fps`. Headless Chromium refuses
pointer lock, so mouse-look must be checked in a visible window. Kill test
browsers by PID, not by name pattern.

`?dev=1` enables the unfiltered engine log and richer per-frame telemetry
(`S.stats`); without it the FPS/hitch clock still runs. Measurements for docs
come from this harness or `dev/AUDIO_PERFORMANCE_REPORT.md`; do not invent
numbers.

## Documentation rules

- `README.md` — player-facing, plain, short. Explain picking files, starting,
  saving/exporting, settings, limits and troubleshooting. No implementation
  history, no measurement tables, no key-binding lists, no closed browser list.
- `docs/COMPATIBILITY.md` — current facts and limits only; measurements point to
  the changelog.
- `docs/ENGINES.md` — registry shape and boot paths; adding an engine should not
  require editing the boot code.
- `docs/CONTRIBUTING.md` — ground rules, regeneration commands, release
  checklist.
- `docs/CHANGELOG.md` — historical measurements and release notes; the release
  notes themselves are player-facing (what changed for them), with engineering
  detail below. Leave old entries alone except for factual corrections of
  packaging mistakes.
- `PROVENANCE.md` — canonical record of upstream tags/commits, port sources,
  local changes and verification. Keep it shipped and accurate; GPLv3 source
  availability depends on it.
- `engine/*/README.txt` — engine-specific provenance/behaviour; keep the same
  facts as the top-level docs, not older claims.
- Placeholder folder READMEs (`saves/`, `config/`, `backups/`) must match the
  actual UI labels and explain that the browser cannot write there.

When a documented claim changes, fix every current copy (README, COMPATIBILITY,
engine README, launcher UI/comments, driver text), then rebuild. Historical
entries in the changelog are the exception.

## Known limitations (current, verified)

- Audio is stereo; no positional panning. Music is synthesised on the engine
  thread.
- Save thumbnails are off; saves are complete.
- 4.14.2 runs one session per page load; leaving reloads the launcher and it
  starts again normally afterwards.
- 4.11.3 and UZDoom cap their own menus at 35 FPS; 4.14.2 and the launcher are
  not responsible for that.
- Browser storage is per browser profile; saves move only via export/import.
- No touch input. Gamepads are handled by the engine.
- UZDoom ships 4.14.3 because the single-threaded wasm port is pinned there;
  upstream stable is newer. See `PROVENANCE.md` §3.
- The engines are upstream-derived prebuilt wasm repackaged for `file://`, not
  compiled in this repository. A from-source rebuild is documented in
  `PROVENANCE.md` §6.
- A MAPINFO with a full map block can abort 4.11.3; newer engines were not seen
  doing it. Try another engine for that mod.

## Git

Remote: `https://github.com/marbiks/GZDOOM-portable.git`, branch `main`.
`builds/`, game data, engine inputs and `.freebuff/` are ignored. Do not commit
unrequested changes, and do not push unless the user asks. When a commit is
requested, review `git diff` and recent `git log`, stage only relevant files,
and use the repository's concise one-line style.
