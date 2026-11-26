# Tauri as a GUI toolkit — findings

**Status:** a first look, 2026-11-26. Not a decision and not a plan.
Nothing was built, linked or run. Every claim below carries its basis in
the last section; where there is none, it says so.

**The question:** is Tauri free, and can it carry the next generation of
the desktop GUI?

**The short answer:** it is free, and it can — but as a *replacement* of
the Win32 GUI, not an upgrade of it. It earns its cost only if a GUI on
Linux or macOS is the goal. If the goal is better plots and maps on
Windows, there is a much smaller step (§5).

## 1. What Tauri is

A framework for desktop and mobile applications in which the window
holds the operating system's own webview and the user interface is
HTML/CSS/JavaScript. The application shell and everything behind it is
Rust.

- Windows: WebView2. Linux: WebKitGTK (4.1 for Tauri v2). macOS: WebKit.
- v2 has been stable since 2 October 2024 and adds Android and iOS.
- It came up here because Ratspeak
  (<https://github.com/ratspeak/Ratspeak>) is built on it: a
  `src-tauri` directory, `cargo tauri dev` / `cargo tauri build`, a Rust
  workspace and a web frontend in `dashboard/`.

## 2. Is it free?

Yes.

- Licence: MIT or Apache 2.0, at the user's choice. No fee, no paid tier.
- Governance: the Tauri Programme within The Commons Conservancy, a
  Dutch non-profit.
- Both licences are permissive, so no conflict is expected with this
  project's Apache 2.0 + Commons Clause. **Not checked:** the licences of
  Tauri's full Rust and npm dependency tree. That needs a real
  inventory (`cargo deny` or equivalent) before anything ships, the same
  way `third_party`/`NOTICE` obligations are handled for mbedTLS.
- The Tauri **logo** is CC-BY-NC-ND. It stays out of this project's
  branding and store listings.

## 3. What it would mean here

### 3.1 It replaces the GUI

`gui/` is 19 `.c` files and 14 headers, about 554 KB of C source;
`gui_events.c` alone is 175 KB. It is Win32 with GDI/GDI+ drawing. None
of it carries over. Every window — Station Check (§13), Stability (§14),
thresholds (§15), self-position (§16), the sky, signal, iono, VRS and
histogram windows — would be redrawn in HTML/CSS/JS.

### 3.2 It reverses a stated goal

`gui-design.md` §1.1: *"Zero external GUI dependencies — only Win32 API
+ standard C library."* §1.2 lists a cross-platform GUI as a non-goal.
Tauri adds:

- a Rust toolchain and Cargo, next to `CMakeLists.txt` as the one
  desktop source list;
- Node and an npm dependency tree for the frontend;
- the WebView2 runtime on the user's machine.

Whether §1.1 and §1.2 still stand is the author's call. They were
written for the first GUI and the project has moved since.

### 3.3 The core can stay, behind a marshalling layer

`src/core`, `src/net` and `src/session` are plain C99 with no platform
headers in the core. They would be compiled as a static library and
called from the Rust shell through FFI, driving `ns_open` / `ns_pump` /
`ns_stats` as every other frontend does.

This is the Android pattern again: `ntrip_bridge.c` holds the logic,
`jni_glue.c` only marshals. The Rust side should be held to the same
rule — marshal, nothing else — because a second language is a second
place for logic to settle.

### 3.4 The hard constraints get harder to keep

- **No threshold, verdict or measurement rule in a frontend.** A
  JavaScript frontend makes it very easy to compute, round or grade in
  the UI. Everything shown must arrive already decided from `kpi.c`,
  `vrs_check.c`, `iono.c` and `station_report.c`.
- **Text from outside is escaped once, in the core.** Today that is true
  for the mountpoint map (`sourcetable_map.c`). With the whole UI in a
  webview, *every* string from a caster — sourcetable fields, mountpoint
  names, failure text — lands in an HTML context. The crossing point
  would need to be designed, not inherited.
- **Verify against a live caster.** A Tauri GUI is a fifth program. A
  change in `src/core` would mean rebuilding and re-running five.

### 3.5 It runs alongside, not instead, for a long time

The Win32 GUI would have to stay until the new one shows the same
verdicts on the same streams. That is two desktop GUIs to keep in step
for the duration.

## 4. What it would buy

- **A GUI on Linux and macOS.** The one gain nothing else here gives.
- **Easier plots, maps and layout.** The mountpoint map and the location
  picker are already browser pages opened in the default browser; in a
  webview they would be panes of the application.
- **Possibly a GUI that CI can build.** `ci.yml` does not build the
  Win32 GUI. **Not checked** whether a Tauri build fits the existing
  workflow.
- **Not a gain: mobile.** Tauri v2 targets Android, but the Android app
  exists, in two editions, in Compose, with its own design documents.
  Replacing it is not on the table.

## 5. A smaller step

If "next level" means better plots and maps rather than other
platforms: host a WebView2 pane inside the existing Win32 application
for the views that are already web pages (mountpoint map, location
picker) and perhaps the self-position plot. Everything else stays as
built, and no Rust or Node enters the build.

**Not checked:** how WebView2 is consumed from C with the CodeBlocks
MinGW toolchain. Its SDK is COM-based and aimed at MSVC; this needs a
spike before it can be called feasible.

## 6. Open questions

These decide the direction; none can be answered from the code.

1. What does "next level" mean — more platforms, a better-looking UI, or
   specific features the Win32 GUI makes hard?
2. Is a Rust toolchain acceptable in this project? It is a learning
   project, so learning Rust may be a reason *for*; it is also a second
   language in a codebase whose rule is one measurement core in C99.
3. Is the WebView2 runtime an acceptable requirement on the user's
   machine?

## 7. If it goes further

A spike, before any design document:

1. Build `src/core` + `src/net` + `src/session` as a static library and
   link it into an empty Tauri v2 shell on Windows.
2. Open one stream against a live caster and show `ns_stats` output in
   the webview, unformatted.
3. Record: installer size, start-up time, the toolchain steps a fresh
   machine needs, and whether the build runs on Linux unchanged.

Only then is there something to compare against the Win32 GUI.

## 8. Basis

**Read:**

- `gui/` directory listing (file names and sizes) — the counts in §3.1.
- `design/gui-design.md` §1, §2 and §11–12, and its table of contents.
- `design/guiV2rollout.md`, `guiV3rollout.md`, `guiV3spec.md`,
  `design/todo.md`, `design/architecture.md`, `memory/MEMORY.md` —
  searched for any earlier toolkit decision (Tauri, WebView, Electron,
  Qt, GTK, cross-platform). None found; the v2/v3 documents are about
  the Android app.
- The Ratspeak repository's front page only, not its code.

**Looked up (2026-11-26):**

- Licence, governance, v2 release date and platforms: Wikipedia, *Tauri
  (software framework)*; the `tauri-apps/tauri` README and
  `ARCHITECTURE.md` as carried by forks. **The upstream `LICENSE_*`
  files at <https://github.com/tauri-apps/tauri> were not opened
  directly** — do that before relying on §2.
- Logo licence (CC-BY-NC-ND): the same README.

**Not checked, and said so above:**

- Tauri's dependency-tree licences.
- Any build, link or run — of Tauri, of the C core under Rust FFI, or of
  WebView2 under MinGW.
- The GUI's drawing code; "GDI/GDI+" rests on `gui-design.md` (the GDI+
  snapshot helper, the `-lgdiplus` link flag), not on reading the
  windows.
- Whether the WebView2 runtime is present on the Windows versions this
  project supports.
