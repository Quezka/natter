# Changelog

All notable changes to Natter. Versions follow [Semantic Versioning](https://semver.org):
patch for fixes, minor for new features, major for breaking changes (while below 1.0,
breaking changes bump the minor version).

## [0.14.0] - 2026-12-14

- **Settings and update windows have the suite's new look**, in light and dark: bigger text, higher-contrast hints, big tick boxes and clearer buttons.
- Setting names wrap instead of running off the side (Italian and Russian included), and you can click them to flip the switch. The Settings window no longer scrolls sideways.
- In the update offer only the main button stands out, and Enter picks it.

## [0.13.0] - 2026-12-10

- A startup screen on Linux: Natter's icon and name on a plain background while WhatsApp opens, instead of a blank white window.

## [0.12.0] - 2026-11-30

- **Messages show up during the desktop's Do Not Disturb.** On GNOME, WhatsApp messages now still pop up while the computer's own Do Not Disturb is on. A switch in Settings turns this off; Natter's own Do Not Disturb still silences everything.

## [0.11.0] - 2026-11-15

- **Calls work on Linux.** Natter now runs WhatsApp on Chromium (Ubuntu's Qt WebEngine, installed with Natter) instead of WebKitGTK: voice and video calls, screen sharing and every video format, like in Chrome.
- **About four times lighter:** around 280 MB of memory instead of over 1 GB. One page, one engine process, a capped cache, and a hidden window costs almost nothing.
- Settings is a small native window now.
- **New icon**, drawn like every other Quezka app.
- The first time, you may have to link your phone again (scan the QR code): it's a new engine.
- Without Qt WebEngine installed, Natter falls back to WebKitGTK (no calls); `NATTER_ENGINE=webkit` picks it on purpose.

## [0.10.0] - 2026-11-14

- **Desktop notifications stay on.** WhatsApp no longer asks to "Turn on desktop notifications" after every restart: Natter takes WhatsApp's notifications itself and shows them as its own (Do Not Disturb still silences them; clicking one opens the chat).
- **Calls:** WebRTC, media and encrypted media are switched on for WhatsApp Web calls. On Linux calls need GStreamer's WebRTC parts: `sudo apt install gstreamer1.0-plugins-bad gstreamer1.0-nice` (the .deb now recommends them).
- The Settings window opens at a size that fits the screen.
- The suite's new Material 3 tonal look, without glass.

## [0.9.3] - 2026-11-09

- Dropped files are read correctly on Windows paths too (0.9.2's release build stopped on that test).

## [0.9.2] - 2026-11-09

- Linux: files and pictures dragged in from Files or the desktop now land in the chat under the pointer, as
  in Chrome. WebKitGTK never passed them on to WhatsApp, so Natter now takes the drop itself and hands the files
  to the page.

## [0.9.1] - 2026-11-09

- Windows Settings window: the glass header floats inset over the cards, with the same corners and gaps as them, and is more see-through.

## [0.9.0] - 2026-11-09

### Added
- **On Windows too:** Do Not Disturb (tray and Settings: WhatsApp's pop-ups are held back while the unread count still shows), a Settings window, **Ctrl+Alt+W** to show and hide Natter from anywhere, and lighter memory use while Natter waits in the tray (Edge WebView2's low-memory mode). Spelling on Windows follows Windows' own typing languages.

### Changed
- Settings look plain and clear: no colour wash. On Windows the Settings header is real glass: the cards blur as they scroll under it.

## [0.8.2] - 2026-11-08

### Fixed
- The tray menu's Do Not Disturb tick (and the menu after any change in Settings) updates at once, not after a restart. (0.8.1 was never published: its build stopped on a test that needs a screen.)

## [0.8.1] - 2026-11-08

### Fixed
- The tray menu's Do Not Disturb tick (and the menu after any change in Settings) updates at once, not after a restart.

## [0.8.0] - 2026-11-08

### Added
- **Settings window** in the suite's glass look (Ctrl+, or the tray): notifications, start on login, spelling, memory, language, updates.
- **Do Not Disturb** in the tray and Settings: no pop-ups or sounds, the unread count still shows.
- Spell checking in English, Italian and Russian, chosen in Settings.
- **Ctrl+Alt+W** shows and hides Natter from anywhere (GNOME; switch it on in Settings), and `natter --toggle`.

### Changed
- Lighter on memory: a memory limit and a smaller cache for WhatsApp (Settings, "Save memory").

## [0.7.0] - 2026-10-05

### Added
- Italian translation (Language in the tray menu; Italian systems start in Italian).

## [0.6.0] - 2026-10-02

### Added
- **Updates from inside Natter.** About once a day (and whenever you choose "Check for updates…" in the tray menu) Natter looks for a new release on GitHub. When there is one you see what's new and can update now, wait, or skip that version. On Linux the new `.deb` is installed with the system's own password prompt and Natter restarts; on Windows the new setup runs silently and Natter comes back. A copy run from source just opens the download page. Turn the automatic check off in the tray menu ("Check for updates automatically").
- Russian translation of all of it.

## [0.5.0] - 2026-10-02

### Added
- Small screens: the window never opens bigger than the screen, and on a screen up to 800 pixels tall (like 1366x768) WhatsApp starts a little zoomed out (85%). Zoom as you like with Ctrl+plus, Ctrl+minus and Ctrl+0; once you do, your choice is kept.

## [0.4.1] - 2026-09-29

### Fixed
- The 0.4.0 downloads were never published: GitHub's build-file storage was full. Release
  builds now go straight into the release, so this can't happen again. The app is the same
  as 0.4.0 (Russian translation and a Language choice in the tray).

## [0.4.0] - 2026-09-29

### Added
- **Russian translation** of Natter's own text: the tray menu, the unread tooltip
  ("3 непрочитанных чата"), the login entry, `--help`, and the app's name and description in
  the app menu and software store.
- **Language** in the tray menu: System, English or Русский. It switches straight away, no
  restart needed. "System" picks Russian on a Russian desktop and English otherwise.
- WhatsApp itself isn't affected: it follows your system language, or the language you pick
  in WhatsApp's own settings.

## [0.3.2] - 2026-09-27

### Changed
- **Windows: a real installer** instead of a portable `.exe`.
  - `Natter-…-windows-x64-setup.exe` installs Natter for your user, with no admin needed.
  - It adds a Start menu entry, and a desktop shortcut if you want one.
  - Uninstall it from Settings → Apps; that also removes the "Start on login" entry.
  - Running a newer setup closes Natter, upgrades it in place without logging you out of
    WhatsApp, and starts it again.
  - It starts faster than the portable file did.

## [0.3.1] - 2026-09-25

### Fixed
- **Linux: slow startup and WhatsApp stuck loading.** The tray icon froze Natter for about
  a second every time the panel read it, about 12 seconds at startup, and again whenever
  the unread count changed. That held up WhatsApp, so it took ages to appear and could
  hang on "downloading messages". WhatsApp now starts loading in about 3 seconds.

## [0.3.0] - 2026-09-25

### Added
- **Runs in the background like Discord.**
  - A tray icon with Open, Start on login and Quit. It gets a red dot when chats are
    unread, and its tooltip shows how many.
  - Closing the window hides Natter to the tray, so WhatsApp keeps running and
    notifications keep coming. Quit from the tray menu (or Ctrl+Q on Linux).
  - Starts hidden in the tray when you log in. This is on by default; untick "Start on
    login" in the tray menu to turn it off.
  - Windows: launching Natter again shows the running window instead of opening a second
    copy (Linux already did this).
- Linux: the tray works on KDE, Ubuntu (AppIndicator extension), Cinnamon, XFCE and other
  StatusNotifier trays, without extra libraries. On GNOME without a tray extension there's
  no icon; launch Natter again to bring the window back.

## [0.2.1] - 2026-09-24

### Changed
- **Back to the WebKitGTK window on Linux**, as in 0.1.x.
  - Closing hides Natter in the background again, so notifications keep coming.
  - Your 0.1.x login is used again.
  - Calls stay unavailable on Linux; use WhatsApp Web in a Chromium browser for those.

## [0.2.0] - 2026-09-24

### Changed
- **Linux: voice and video calls work.** Natter now opens WhatsApp Web as an app window of
  a Chromium browser you already have, in its own profile so your everyday browser isn't
  touched. It picks the first installed of Chrome, Chromium, Edge and Brave.
  - Calls weren't possible before: WhatsApp only offers them in Chromium browsers, and
    WebKitGTK lacks the WebRTC pieces they need.
  - All video formats play and notifications work as in the browser.
  - The engine updates with your browser.
  - The first time, link your phone again: it's a new session.
  - Closing the window now quits WhatsApp; it no longer hides in the background.
  - No Chromium browser installed? Natter uses WebKitGTK as before (no calls).
  - Choose the browser with `NATTER_BROWSER=brave-browser`, or keep WebKitGTK with
    `NATTER_ENGINE=webkit`.

## [0.1.3] - 2026-09-23

### Changed
- New green app icon, so Natter is easy to spot as your messaging app.

## [0.1.2] - 2026-09-23

### Fixed
- Maintainer and contact email in the packages is now arsdom15@gmail.com.

## [0.1.1] - 2026-09-23

### Added
- Developer and publisher info in every build: the Windows `.exe` shows Quezka as the
  company, with copyright and version on the file's Details tab; the `.deb` lists Quezka as
  maintainer; app stores (GNOME Software, Ubuntu App Center) show Quezka as the developer
  with links to the homepage and issue tracker. `natter --version` names the developer too.

## [0.1.0] - 2026-09-23

### Added
- WhatsApp Web in a native window using the system webview: WebKitGTK on Linux, WebView2
  on Windows. No bundled browser.
- Stays logged in between runs; remembers window size and zoom.
- Desktop notifications (click one to bring the window back), unread count in the window
  title, and taskbar attention when a message arrives in the background.
- Links open in your default browser; downloads go to your Downloads folder without
  overwriting existing files.
- Voice notes, camera and pasting images work; right-click menu with spell-check.
- Linux: closing the window keeps Natter running for notifications. Launch it again to
  bring it back, or press Ctrl+Q to quit. Ctrl+R reloads, Ctrl+plus/minus/0 zoom.
