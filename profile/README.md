<div align="center">

<img src="noctorium-112.png" width="112" alt="Noctorium">

# Noctorium

**All your music. One player.**

YouTube Music, SoundCloud, Bandcamp, Spotify, Apple Music, Deezer and Tidal in one library: on Windows, macOS, Linux, Android and the iPhone, in the car, on the TV, in a terminal, and in any browser.

[Website](https://noctorium.xyz) · [Play in the browser](https://music.noctorium.xyz) · [Your account](https://account.noctorium.xyz) · [Your statistics](https://stats.noctorium.xyz) · [Download](https://github.com/Noctorium/Noctorium-Installer/releases/latest) · [Guides](https://noctorium.xyz/docs) · [What's new](https://noctorium.xyz/#whats-new) · [Release notes](https://github.com/Noctorium/Noctorium-Installer/tree/main/notes) · [Discord](https://discord.gg/TfePG6mzhM) · [Telegram](https://t.me/noctoriumismusic)

[![Latest release](https://img.shields.io/github/v/release/Noctorium/Noctorium-Installer?label=release&color=b47cff)](https://github.com/Noctorium/Noctorium-Installer/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Noctorium/Noctorium-Installer/total?color=b47cff)](https://github.com/Noctorium/Noctorium-Installer/releases)
[![Licence](https://img.shields.io/badge/licence-GPL--3.0-b47cff)](https://github.com/Noctorium/Noctorium-Base/blob/main/LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-b47cff?logo=discord&logoColor=white)](https://discord.gg/TfePG6mzhM)
[![Telegram](https://img.shields.io/badge/telegram-follow-b47cff?logo=telegram&logoColor=white)](https://t.me/noctoriumismusic)

</div>

Noctorium is a music player with one home, one search, one library, one queue and one player for all of
them. It uses your own accounts. When you like a song or edit a playlist in Noctorium, the change is made on
the service itself, not kept in a copy here. Open that service tomorrow on any other device and it is there.

## What it does

- **Every service side by side.** One search shows results from all of them, or from the one you pick.
  Playlists and liked songs from each sit in the same library, and a queue can mix songs from any of them.
  Search for music, radio stations, artists or playlists.
- **Artist pages that are whole pages.** A banner, their popular songs, then albums, singles, videos,
  playlists and artists like them, from YouTube Music and SoundCloud. In the library, your liked songs come
  first, in a card of their own.
- **Pull down to search.** On the phone, pull down at the top of Home and the search bar appears, with two
  menus beside it: which service — all of them at once, YouTube Music, SoundCloud and the rest — and what to
  look for: Music, Radio, Artists or Playlists.
- **Set up in a minute, or not at all.** The first time Noctorium opens, on every platform, a few quick
  steps: a theme, where to search, autoplay, and your accounts. Skip it whenever you like. It shows once —
  not after an update or a restart, and never to anyone who used Noctorium before it.
- **Your real accounts.** Likes, and playlists you can create, rename, make public or private — or unlisted,
  with a description, on YouTube Music — or delete, from the computer or the phone, all live on the service.
  On YouTube Music you can also reorder your playlists and follow artists, and your plays go into your
  history there, so its own recommendations learn from what you play here. A heart saves to Liked Songs on
  Spotify.
- **Signing in on their page.** Your password goes to the service's own page — Google's, SoundCloud's,
  Spotify's, Apple's or Tidal's — and never to a form of ours. Only the session is kept, and it stays on your device.
  The desktop can also be signed in by scanning a QR code with the phone.
- **Spotify, with or without a sign-in.** Signed in: your playlists and Liked Songs in the library, Spotify
  in search with its albums and artists, your top songs and what you played lately on Home. Spotify serves
  no audio to other players, so each song is matched to the same recording on YouTube Music when it plays.
  With Premium, Spotify songs play on Spotify itself instead, in your own Spotify app — on the computer, the
  phone or a speaker — while Noctorium tells it what to play and follows along. Noctorium never decodes
  Spotify's audio. Spotify answers that sign-in only while the owner of Noctorium's Spotify app has Premium,
  so two ways need none: follow public playlists by their links, kept in step with Spotify (only their
  first 100 songs, as that is all Spotify's public page shows), and import every playlist you made and
  your Liked Songs from Spotify's own data download.
- **Bandcamp, with nothing to sign in to.** Search it, open its albums and artists, and get its
  best-sellers and new releases on Home, in the genres you pick. Give your Bandcamp name and your
  collection and wishlist are in the library. Bandcamp songs are bought there, not downloaded.
- **Apple Music, Deezer and Tidal.** Search them, open their albums, artists and playlists, paste their
  links, and see your library from them. Deezer needs only your public profile; Apple Music is signed in on
  Apple's own page, reached the way its web player is, which its terms do not allow; Tidal needs a free
  developer app of your own, and Settings walks you through making one. None of them lets another app play
  its music, so, as with Spotify, each song is matched to the same recording on YouTube Music when it plays.
- **Beta, and said so.** Every service but YouTube Music, YouTube and SoundCloud is in beta, and its
  settings say so above the sign-in: it may not work as it should, and there is a small chance it gets your
  account blocked. Use those at your own risk.
- **Up next, from the same service.** When the queue is about to run out, what comes after it is lined up
  underneath, from the service of the song that ends it: YouTube Music's radio, SoundCloud's related
  tracks, more from a Bandcamp artist, Spotify's own autoplay. Play one, keep one or drop
  it, or switch autoplay on and off right there in the queue. A song picked on Home or from a search starts
  autoplay from it, rather than queueing everything around it. Clear the queue down to the song playing with
  one button, and Previous takes a song back to its start once it is five seconds in. Close Noctorium and
  the queue is there next time, with the song you were in picked up where you left it.
- **In a terminal, and in a browser.** `noctorium` is the whole player in a terminal — covers drawn in it,
  synced lyrics, every theme, by keyboard or mouse, and it keeps itself up to date. In a browser, [music.noctorium.xyz](https://music.noctorium.xyz)
  plays YouTube Music and SoundCloud with nothing to install, your likes and playlists kept in the browser,
  and your Noctorium account if you want your listening counted.
  With your own accounts, `noctorium web` serves the same player from your computer to every browser on
  your network: open the link, or scan its code with a phone, and the music plays out of that device, while
  your sessions never leave the computer.
- **Another window, if you like.** On the computer, **Settings › Front end** downloads Noctorium drawn another way:
  **Electron**, **Tauri**, **Rust** or **Slint** on Windows, macOS and Linux, **GTK** on Linux, or **WinUI** on Windows.
  Noctorium keeps playing; the front end shows it and controls it. Choose one to open with Noctorium every time. They
  keep themselves up to date.
- **Over your games.** **Noctorium Overlay** shows what is playing on top of borderless and windowed games. Alt+Shift+O
  opens the player, queue, search, lyrics and your library over the game, and closes them again. Nothing is put inside
  the game.
- **Noctorium Connect.** A tab of its own on the computer and the phone: every device on your network,
  what each is playing, and **Play here** or **Play on** any of them — the music moves at the same second,
  with the whole queue, even between two devices you are not holding. While it plays elsewhere, your own
  player is the remote: its song, seek bar, buttons and volume drive the device it is on, with "Playing on
  Desk" along the player bar. Every device's tab stays in step within a second. Both signed in to the same
  Noctorium account. A switch at the top of the tab turns it off, and then the device neither looks for your
  others nor can be seen by them.
- **Lyrics**, synced where a synced version exists, from LRCLIB, Musixmatch, Genius and others. Switch
  source right on the lyrics, and Noctorium remembers your pick. For songs in Japanese, Korean, Chinese, Russian, Greek
  and more, a button shows how each line is said in Latin letters.
- **In English and Russian.** On computers, phones, Android TV, in the car and on the TV page.
- **Scrobbling** to Last.fm, Libre.fm and ListenBrainz, and what you are playing shown on Discord. While a
  sign-in waits for you, its link is there to copy into any browser.
- **Last.fm and ListenBrainz, linked once.** Link them to your [Noctorium account](https://account.noctorium.xyz)
  — on its page, or by connecting them in any Noctorium while signed in — and every Noctorium you sign in to
  scrobbles there: the desktop, phone, TV and terminal connect them by themselves when you sign
  in, and Noctorium Lite, the iPhone and the web player scrobble through your account, by Last.fm's own rule. The
  session and the token are kept encrypted.
- **A history that stays home.** Every song you listen to, newest first and by day, on your profile on the
  computer and the phone, to play again or clear. It is kept on the device it was played on and sent nowhere,
  not even to your Noctorium account.
- **Sign in with Discord or Telegram.** The Noctorium account opens with either of them or with an email
  and password, and you can link them all to one account. Telegram signs you in inside the Telegram app: press
  Start, then Confirm, with no phone number typed anywhere. Every Noctorium has the button — the desktop, the
  phone, the TV, the terminal, Noctorium Lite, the iPhone and the web player: check the code it shows and press
  Allow in the browser — on a TV or in a terminal, do it on your phone.
- **Your account, inside Noctorium.** Your picture sits on Home — upload one, or use your Discord or Telegram
  picture — and tapping it opens your Noctorium account in the app: your name, email, password, or deleting the
  account, with your two-step code if it is on. The gear beside it opens Settings, or one setting puts Settings
  back in the sidebar or bottom bar; on the phone, Queue can leave the bottom bar too.
  On the desktop, choose which pages the sidebar keeps, and turn on your playlists there, scrolling on their own.
  In every Noctorium the picture opens your account or **Stats**: your listens and time listened, your streak of
  days in a row, a day-by-day chart, the hours and days you listen most, your top songs and artists, the split by
  service and what you played last, from every device on your account.
  **Noctorium Account**, an app of its own for Windows, macOS, Linux and Android, does all of the account page
  without a browser: picture, name, email, password, two-step verification, scrobbling, and deleting.
- **Two-step verification.** Turn it on at [account.noctorium.xyz](https://account.noctorium.xyz): a code from an
  authenticator app (with backup codes for a lost phone), a code the Noctorium bot sends you on Telegram, or both.
  With both on, pick either one at each sign-in, or turn on strict mode to need both. Every sign-in asks — email,
  Discord or Telegram — on the website and in every Noctorium.
- **Your listening, counted.** Sign in to a Noctorium account, if you want one, and the player counts what
  you play on your computer and your phone. Read it on [the statistics site](https://stats.noctorium.xyz),
  or in **Noctorium Stats**, an app of its own for Windows, macOS, Linux and Android: the last week, month or
  year or all of it, your top songs and artists, how the services share your listening, the hours and days
  you listen most, what you played last, and how many days in a row. Or in Telegram:
  [@StatsNoctoriumBot](https://t.me/StatsNoctoriumBot) answers /stats, /top, /recent and /now, opens the same
  page with charts, and shares your top songs in any chat.
- **Listen together.** Start a room and send its code or link: everybody hears the same song at the same moment, in
  Noctorium or at [listen.noctorium.xyz](https://listen.noctorium.xyz). At a party, friends scan a code and add songs
  from their phone's browser. Everybody needs a free Noctorium account.
- **People.** Find others by username and follow them; follow each other and you are friends. Your profile is public,
  or for friends only. On Home, see what your friends are playing, if they choose to show it.
- **The same everywhere.** Signed in to a Noctorium account, Jump back in on Home follows you between devices, and one
  switch keeps your settings the same on all of them. Or save your settings to a file, with no account.
- **Player mode: the phone as a music player.** On a spare phone, make Noctorium the home screen and the phone
  becomes a music player: the clock and battery, the song playing with big buttons, Search, Library, Queue, Wi-Fi
  and Bluetooth, and nothing else. *Settings → On this phone → Player mode*; hold the clock to leave. Not for the
  phone you use every day.
- **Which song is this?** **Noctorium Song Find**, an app of its own for Windows, macOS, Linux and
  Android, listens and tells you — through the microphone, or straight from what the computer or phone is
  playing, with nothing held up to a speaker. It asks Shazam, AudD, ACRCloud and (on the desktop) AcoustID,
  links the song on Spotify, YouTube Music, Apple Music, Deezer and SoundCloud, and keeps a history of what it
  found on the device only. On the phone, its notifications follow along: a countdown while it listens, the
  seconds it has been looking, then found or not found. Make it the phone's digital assistant and holding the
  power button finds the song over whatever is on the screen, while the video under it keeps playing.
- **In the car.** The phone app is Noctorium for **Android Auto** too: Home, your library, the queue, radio, search and
  voice on the car's screen. Cars with Google built in (Android Automotive) have **Noctorium for cars**, installed on
  the car itself.
- **On the TV.** **Android TV and Google TV** have **Noctorium for TV**, with pages made for the remote
  ([how to install it](https://noctorium.xyz/docs/tv)). **Samsung TVs** from 2020 on have
  [an app too](https://noctorium.xyz/docs/samsung-tv), put there from a computer; nobody has tried it on a real one yet.
  **[Noctorium TV OS](https://noctorium.xyz/docs/tv-os)**, in beta, turns a PC or a Raspberry Pi 4 or 5 into a TV that
  only plays Noctorium. Install it inside the PC, on a USB stick or on an SD card, sign in to your services with the
  remote, and let your phone work the music. A firewall keeps everybody else out.
- **Noctorium Lite, and Noctorium for iPhone and iPad.** **Noctorium Lite** is Noctorium for Android in under 200 KB,
  against the full app's twenty megabytes, for any phone from Android 5: Home, search on YouTube Music and
  SoundCloud, liked songs, playlists, a queue, autoplay, links and your Noctorium account, with nothing but what
  Android itself has inside.
  **Noctorium for iOS** brings Home, search, your liked songs and playlists of your own, synced lyrics, the queue,
  a sleep timer, your Noctorium account, and the lock screen and Control Center to the iPhone and iPad — not on
  the App Store, so it is
  installed with AltStore or SideStore.
- **Downloads.** Save songs for offline listening. On the desktop they are saved as MP3s with their covers.
  Bandcamp songs stay on Bandcamp.
- **Out of the way when you want it.** On the desktop, keep the music playing in the tray when you close
  the window (the menu bar on a Mac), and start Noctorium with the computer, in its window or straight into the tray. On the phone, it
  keeps playing with the screen locked, even on phones that like to close apps, and a song that will not
  start after the phone has slept starts itself again where it was. Turn on Keep Noctorium alive and it
  stays running in the background, and comes back by itself when the phone stops it anyway, carrying on with
  the song where it was, with a checklist of what that phone needs. And if the phone restricts Noctorium
  in the background, so that switching apps would stop the music, it says so and takes you to the switch. The song, its length and how far in it is are on the lock screen,
  in the notification and in OnePlus's Live Alerts bubble. The queue is a button away on Now playing.
- **Stream widgets.** On the desktop, show what is playing over your stream in OBS or Streamlabs: switch
  them on, copy a look's address into a Browser source, and the song, its cover and how far in it is appear
  on stream. Seven looks — Glass, Minimal, a turning Vinyl, Neon, a Ticker for the edge of the screen, a tall
  Afterglow card and a Windows 98 window — several at once if you like. Off until you switch them on, and
  only your own computer can open them unless you allow your network.
- **Make it yours.** Twenty-four themes, among them Catppuccin, Nord, Dracula, Gruvbox, Rosé Pine, Tokyo
  Night, three pure black crimson ones for OLED screens, and four Glow themes: near-black pages under a
  soft light, Afterglow's in the colour of the cover playing. Or make one of your own. Accent colours,
  including one taken from the artwork. Liquid glass for the buttons, the page behind them or both, and
  animations throughout that you can switch off. The app's own icon is the purple drawing with the
  headphones, or the classic winged one if you prefer: Settings › App icon, in every Noctorium, changes it on
  the home screen, the taskbar and the window. On the phone, the queue is a swipe up from anywhere on the player,
  and a song's menu opens as a sheet; the old player and the old menu are a setting away.
  Icons in six sets, from Material's to thin Line strokes, and each service's own logo on the badge that says
  where a song comes from, or its letters if you prefer. Twelve seek bars, from a hairline to a row of
  bars like SoundCloud's, a glowing neon line, a ruler or a slider. Twelve player bar layouts on the desktop
  — a floating dock, an island that opens when you point at it, a stereo's display, a taskbar, two toolbars —
  and eleven on the phone. Twelve layouts for the now playing screen on the desktop and seven on the phone: the
  cover filling the screen, Cover flow through the queue, the record on a turntable with its arm crossing as
  the song plays, the title set as a poster, lyrics that fill the screen. Playback speed from half to
  double, a volume booster up to 1000% that makes even loud masters clearly louder at every step, the
  moment you move it, an equaliser, a sleep timer that fades out, and Settings you can search: type
  "dark mode" or "louder" and it takes you there.
- **A desktop music player of the old school, too.** Pick the Toolbar and the Playlist layout: a row of flat
  buttons with play, pause and stop, the cover docked beside the queue as a table with the columns you
  choose and the lyrics a tab away, an info bar with a visualiser drawn from the sound itself, and a status
  bar with the stream's format and how far into the whole queue you are. Or Toolbar 2: the same flat buttons
  with play and pause as one, and like, lyrics, the queue, the sleep timer, Connect and the speed along the
  row as well — on the computer, the phone, in a terminal and in the browser.
- **From the keyboard.** On the desktop, Ctrl+F brings up a quick search over everything; start it with
  `!ytm`, `!sc`, `!sp`, `!bc`, `!am`, `!dz` or `!td` to search one service. Every shortcut can be changed, and global ones
  work from any program with Noctorium in the tray. In the terminal, keys of your own.
- **Windows 98 and XP, for real.** Pick 98 and Noctorium becomes that desktop: grey bevelled buttons,
  navy title bars, scroll bars with arrows, Settings as a Control Panel, and Now playing in windows on the
  teal desktop. Pick Noctorium 98 for the same 98 at night: violet title bars, black lists and fields, and a
  night sky behind the windows. Pick XP for Luna's blue title bars, Explorer's task pane and the green start
  button. Each has a taskbar whose clock you can put away, on the desktop, the phone, in a terminal and in
  the browser.

## Get it

In one line, from PowerShell on Windows or a terminal on macOS or Linux. It asks which of Noctorium, the
Noctorium CLI, Noctorium Stats and Noctorium Song Find you want, and checks what it downloads the release's checksums:

```powershell
irm https://noctorium.xyz/install | iex
```

```bash
curl -fsSL https://noctorium.xyz/install | sh
```

<details>
<summary>If the website is ever down: the same, straight from GitHub</summary>

```powershell
irm https://raw.githubusercontent.com/Noctorium/Noctorium-Installer/main/scripts/install.ps1 | iex
```

```bash
curl -fsSL https://raw.githubusercontent.com/Noctorium/Noctorium-Installer/main/scripts/install.sh | sh
```

</details>

Or nothing at all: [play in the browser](https://music.noctorium.xyz). Every file is also here:

| Platform | Download |
| --- | --- |
| Windows | [`Noctorium-Installer-windows-x64.exe`](https://github.com/Noctorium/Noctorium-Installer/releases/latest/download/Noctorium-Installer-windows-x64.exe), or the setup `.exe` or `.msi` from the [release](https://github.com/Noctorium/Noctorium-Installer/releases/latest) |
| macOS | The `.dmg` from the [release](https://github.com/Noctorium/Noctorium-Installer/releases/latest): `-macos-arm64` for Apple silicon, `-macos-x64` for Intel. Open it and drag Noctorium into Applications; it is not signed by Apple, so the first time choose Open Anyway in System Settings, Privacy & Security — or use the one line above, which skips that |
| Debian, Ubuntu, Mint | The `.deb` from the [release](https://github.com/Noctorium/Noctorium-Installer/releases/latest), or [`noctorium-installer-linux-x64`](https://github.com/Noctorium/Noctorium-Installer/releases/latest/download/noctorium-installer-linux-x64) |
| Fedora, RHEL, openSUSE | The `.rpm` from the [release](https://github.com/Noctorium/Noctorium-Installer/releases/latest), or the same Linux installer |
| Arch, Manjaro, EndeavourOS | The `.pkg.tar.zst` from the [release](https://github.com/Noctorium/Noctorium-Installer/releases/latest), or the same Linux installer. From a terminal it is `noctorium-desktop`; `noctorium` is the CLI |
| Any Linux | The `.AppImage`, or the `.flatpak` (which carries its own mpv), from the [release](https://github.com/Noctorium/Noctorium-Installer/releases/latest) |
| A terminal, and `noctorium web` | `noctorium-cli-<version>-windows-x64.zip`, `-linux-x64.tar.gz`, `-linux-arm64.tar.gz` (a Raspberry Pi and the like), `-macos-arm64.tar.gz` or `-macos-x64.tar.gz` from the [release](https://github.com/Noctorium/Noctorium-Installer/releases/latest), or the one line above |
| A browser | Nothing to download: [music.noctorium.xyz](https://music.noctorium.xyz) |
| Android | From the [release](https://github.com/Noctorium/Noctorium-Installer/releases/latest): `Noctorium-<version>.apk` for a phone (with Android Auto), `Noctorium-TV-<version>.apk` for Android TV, `Noctorium-Car-<version>.apk` for a car with Google built in. Or [`Noctorium-Installer-android.apk`](https://github.com/Noctorium/Noctorium-Installer/releases/latest/download/Noctorium-Installer-android.apk), which installs any of them, Noctorium Stats or Noctorium Song Find, or [Obtainium](#on-android-with-obtainium) |
| Samsung TV, 2020 or newer | From [noctorium-tv-samsung](https://github.com/Noctorium/noctorium-tv-samsung/releases/latest), with [this guide](https://noctorium.xyz/docs/samsung-tv) |
| A PC or Raspberry Pi as a TV | [Noctorium TV OS](https://github.com/Noctorium/noctorium-tv-os/releases/latest), in beta, with [this guide](https://noctorium.xyz/docs/tv-os) |
| Noctorium Lite | `Noctorium-Lite-<version>.apk` from the [release](https://github.com/Noctorium/Noctorium-Installer/releases/latest), or [Obtainium](#on-android-with-obtainium) |
| iPhone and iPad | `Noctorium-<version>-ios.ipa` from the [release](https://github.com/Noctorium/Noctorium-Installer/releases/latest), installed with [AltStore](https://altstore.io) or [SideStore](https://sidestore.io), which sign it with your own Apple ID |
| Noctorium Stats | `noctorium-stats-<version>-windows-x64.zip`, `-linux-x64.tar.gz`, `-macos-arm64.zip` or `-macos-x64.zip`, and `Noctorium-Stats-<version>.apk` for Android, from the [release](https://github.com/Noctorium/Noctorium-Installer/releases/latest), or the installers |
| Noctorium Song Find | `noctorium-song-find-<version>-windows-x64.zip`, `-linux-x64.tar.gz`, `-macos-arm64.zip` or `-macos-x64.zip`, and `Noctorium-Song-Find-<version>.apk` for Android, from the [release](https://github.com/Noctorium/Noctorium-Installer/releases/latest), or the installers |
| Noctorium Account | `noctorium-account-<version>-windows-x64.zip`, `-linux-x64.tar.gz`, `-macos-arm64.zip` or `-macos-x64.zip`, and `Noctorium-Account-<version>.apk` for Android, from the [release](https://github.com/Noctorium/Noctorium-Installer/releases/latest) |
| Front ends and Noctorium Overlay | Nothing to download here: Noctorium fetches them itself, in **Settings › Front end** and **Settings › Noctorium Overlay** |

The installers — a window, or `noctorium-installer-cli` in a terminal — are small programs that install
Noctorium, the Noctorium CLI, Noctorium Stats, Noctorium Song Find, or any of them together. They fetch the right files for your
machine, sixteen pieces at a time and all at once, and check them against the published checksums as they
arrive, before running anything. The desktop
packages carry everything they need, so nothing has to be installed first. After that, both update
themselves. On Windows, Noctorium asks once for permission, shows a progress bar with nothing to click
through, and opens again when it is done. The CLI looks every six hours.

### On Android, with Obtainium

[Obtainium](https://github.com/ImranR98/Obtainium) installs and updates Android apps straight from their
releases, and every Noctorium app works with it — Noctorium on a phone (with Android Auto), on a TV and in a car.
Tap a button on the phone or TV with Obtainium installed, and it opens with the app set up:

| | |
| --- | --- |
| **Noctorium** | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22app.noctorium%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FNoctorium%2FNoctorium-Installer%22%2C%22author%22%3A%22Noctorium%22%2C%22name%22%3A%22Noctorium%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5ENoctorium-%5B0-9%5D.%2A%5B.%5Dapk%24%5C%22%7D%22%7D"><img src="badge_obtainium.png" alt="Get it on Obtainium" height="48"></a> |
| **Noctorium for TV** | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22app.noctorium%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FNoctorium%2FNoctorium-Installer%22%2C%22author%22%3A%22Noctorium%22%2C%22name%22%3A%22Noctorium%20for%20TV%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5ENoctorium-TV-%5B0-9%5D.%2A%5B.%5Dapk%24%5C%22%7D%22%7D"><img src="badge_obtainium.png" alt="Get it on Obtainium" height="48"></a> |
| **Noctorium for cars** | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22app.noctorium%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FNoctorium%2FNoctorium-Installer%22%2C%22author%22%3A%22Noctorium%22%2C%22name%22%3A%22Noctorium%20for%20cars%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5ENoctorium-Car-%5B0-9%5D.%2A%5B.%5Dapk%24%5C%22%7D%22%7D"><img src="badge_obtainium.png" alt="Get it on Obtainium" height="48"></a> |
| **Noctorium Lite** | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22app.noctorium.lite%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FNoctorium%2FNoctorium-Installer%22%2C%22author%22%3A%22Noctorium%22%2C%22name%22%3A%22Noctorium%20Lite%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5ENoctorium-Lite-%5B0-9%5D.%2A%5B.%5Dapk%24%5C%22%7D%22%7D"><img src="badge_obtainium.png" alt="Get it on Obtainium" height="48"></a> |
| **Noctorium Stats** | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22app.noctorium.stats%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FNoctorium%2FNoctorium-Installer%22%2C%22author%22%3A%22Noctorium%22%2C%22name%22%3A%22Noctorium%20Stats%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5ENoctorium-Stats-%5B0-9%5D.%2A%5B.%5Dapk%24%5C%22%7D%22%7D"><img src="badge_obtainium.png" alt="Get it on Obtainium" height="48"></a> |
| **Noctorium Song Find** | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22app.noctorium.songfind%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FNoctorium%2FNoctorium-Installer%22%2C%22author%22%3A%22Noctorium%22%2C%22name%22%3A%22Noctorium%20Song%20Find%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5ENoctorium-Song-Find-%5B0-9%5D.%2A%5B.%5Dapk%24%5C%22%7D%22%7D"><img src="badge_obtainium.png" alt="Get it on Obtainium" height="48"></a> |
| **Noctorium Account** | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22app.noctorium.account%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FNoctorium%2FNoctorium-Installer%22%2C%22author%22%3A%22Noctorium%22%2C%22name%22%3A%22Noctorium%20Account%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5ENoctorium-Account-%5B0-9%5D.%2A%5B.%5Dapk%24%5C%22%7D%22%7D"><img src="badge_obtainium.png" alt="Get it on Obtainium" height="48"></a> |
| **Noctorium Installer** | <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22app.noctorium.installer%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FNoctorium%2FNoctorium-Installer%22%2C%22author%22%3A%22Noctorium%22%2C%22name%22%3A%22Noctorium%20Installer%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22%5ENoctorium-Installer-android%5B.%5Dapk%24%5C%22%7D%22%7D"><img src="badge_obtainium.png" alt="Get it on Obtainium" height="48"></a> |

Or add it by hand: **Add app**, the source `https://github.com/Noctorium/Noctorium-Installer`, and under
*Filter APKs by regular expression* `^Noctorium-[0-9].*[.]apk$` for Noctorium, `^Noctorium-Lite-[0-9].*[.]apk$` for Noctorium Lite,
`^Noctorium-Stats-[0-9].*[.]apk$` for Noctorium Stats, `^Noctorium-Song-Find-[0-9].*[.]apk$` for
Noctorium Song Find, `^Noctorium-Account-[0-9].*[.]apk$` for Noctorium Account or `^Noctorium-Installer-android[.]apk$` for the installer — every release carries all the APKs, and the filter picks the right one. Player mode is part of Noctorium itself, so the Noctorium entry keeps it up to date too. Obtainium
checks them against nothing but the release itself, so the certificate fingerprint below is how to be sure.

Every release has a `SHA256SUMS.txt` beside its files. The APK is signed with Noctorium's release key, and
its certificate SHA-256 fingerprint is
`46:CF:8B:96:C4:37:49:7A:93:AF:76:2B:91:94:AD:11:09:5D:D6:4A:B6:AB:EA:E9:60:C0:A5:98:C5:63:49:ED`.

## Problems, ideas and news

Tell us on [Noctorium's Discord](https://discord.gg/TfePG6mzhM): something that does not work, a service that
stopped playing, or something you wish Noctorium did. Say which Noctorium it is — the desktop, the phone, the
terminal or the browser — its version, and what happened. Issues here on GitHub are welcome too.

To hear about each new release as it comes out, follow [Noctorium on Telegram](https://t.me/noctoriumismusic).

## The repositories

| Repository | What it is |
| --- | --- |
| [Noctorium-Base](https://github.com/Noctorium/Noctorium-Base) | The shared Kotlin core: library, queue, providers, playlists, settings, scrobbling, lyrics, Connect. Every Noctorium is built on it, so they behave the same rather than nearly the same. Beside it, `jvm`: yt-dlp, mpv and the rest a computer shares. |
| [Noctorium-Desktop](https://github.com/Noctorium/Noctorium-Desktop) | Windows, macOS and Linux. Compose Desktop, mpv for audio, yt-dlp for the services, an embedded Chromium for sign-in. |
| [noctorium-frontends](https://github.com/Noctorium/noctorium-frontends) | The front ends, Noctorium in another window: Electron, Tauri, Rust, Slint, GTK and WinUI, and the client they share. [How to build your own](https://noctorium.xyz/docs/build-a-front-end). |
| [Noctorium-Overlay](https://github.com/Noctorium/Noctorium-Overlay) | Noctorium over borderless and windowed games, in Rust. |
| [Noctorium-cli](https://github.com/Noctorium/Noctorium-cli) | The terminal player, and `noctorium web`, which serves the web player to the browsers in the house. |
| [noctorium-web-player](https://github.com/Noctorium/noctorium-web-player) | The web player: the page `noctorium web` serves, and the hosted player at [music.noctorium.xyz](https://music.noctorium.xyz), whose music comes straight from the services to the browser. |
| [Noctorium-Mobile](https://github.com/Noctorium/Noctorium-Mobile) | Android. Compose, Media3 for audio, NewPipeExtractor for the services, the system WebView for sign-in. Builds three APKs: the phone (with Android Auto), Android TV, and cars with Google built in. |
| [Noctorium-Android-Auto](https://github.com/Noctorium/Noctorium-Android-Auto) | Noctorium for Android Auto: the car's menu, search and voice, over the phone app's Media3 session. |
| [Noctorium-Android-TV](https://github.com/Noctorium/Noctorium-Android-TV) | Noctorium for Android TV and Google TV: Compose for TV pages for the remote, over the phone app's state. |
| [noctorium-tv-samsung](https://github.com/Noctorium/noctorium-tv-samsung) | Noctorium for Samsung TVs from 2020 on: a small app round the web player's TV page. |
| [noctorium-tv-os](https://github.com/Noctorium/noctorium-tv-os) | Noctorium TV OS: a small system based on Debian that turns a PC or a Raspberry Pi into a Noctorium TV. |
| [Noctorium-Mp3-Like-Player-Android-Launcher-](https://github.com/Noctorium/Noctorium-Mp3-Like-Player-Android-Launcher-) | Player mode: the phone's home screen as a music player. Part of the phone app. |
| [Noctorium-Mobile-Lightweight](https://github.com/Noctorium/Noctorium-Mobile-Lightweight) | Noctorium Lite: Noctorium for Android in under 200 KB, with no library but Kotlin's own — Android's own views, MediaPlayer and media session. |
| [Noctorium-Mobile-Ios](https://github.com/Noctorium/Noctorium-Mobile-Ios) | Noctorium for iPhone and iPad, in SwiftUI with AVPlayer, built and tested in CI on a Mac. |
| [Noctorium-Engine](https://github.com/Noctorium/Noctorium-Engine) | Noctorium's own way of finding songs and their audio, a choice in the settings. |
| [noctorium-player](https://github.com/Noctorium/noctorium-player) | Noctorium's own player, a choice beside mpv and Media3, in Rust. |
| [Noctorium-Installer](https://github.com/Noctorium/Noctorium-Installer) | The release pipeline, the releases themselves, the small installers and the one-line install scripts. This is what the in-app updater watches. |
| [noctorium-account-server](https://github.com/Noctorium/noctorium-account-server) | The optional Noctorium account, at [account.noctorium.xyz](https://account.noctorium.xyz): signing in with an email, Discord or Telegram, two-step verification, and what the account is linked to. |
| [Noctorium-Listen-Together](https://github.com/Noctorium/Noctorium-Listen-Together) | The rooms and parties, at [listen.noctorium.xyz](https://listen.noctorium.xyz). |
| [Noctorium-Service](https://github.com/Noctorium/Noctorium-Service) | Your listening statistics, and [the statistics site](https://stats.noctorium.xyz) that shows them. |
| [noctorium-discord-rpc-server](https://github.com/Noctorium/noctorium-discord-rpc-server) | Your Discord status from a server, at discord.noctorium.xyz: "Listening to Noctorium" with no Discord app running. |
| [noctorium-telegram-rpc-server](https://github.com/Noctorium/noctorium-telegram-rpc-server) | The song you play in your Telegram bio, from a server, at telegram.noctorium.xyz. |
| [noctorium-tg-stats-tracker-server](https://github.com/Noctorium/noctorium-tg-stats-tracker-server) | Your statistics in Telegram: [@StatsNoctoriumBot](https://t.me/StatsNoctoriumBot) and its mini app, at [tgstats.noctorium.xyz](https://tgstats.noctorium.xyz). |
| [noctorium-account-client-desktop-rust](https://github.com/Noctorium/noctorium-account-client-desktop-rust) | Noctorium Account for Windows, macOS and Linux, in Rust. |
| [noctorium-account-client-mobile-dart](https://github.com/Noctorium/noctorium-account-client-mobile-dart) | Noctorium Account for Android, in Dart with Flutter. |
| [Noctorium-Stats-Desktop](https://github.com/Noctorium/Noctorium-Stats-Desktop) | Noctorium Stats for Windows, macOS and Linux, in Rust: your statistics from the account, in a window of their own. |
| [Noctorium-Stats-Mobile](https://github.com/Noctorium/Noctorium-Stats-Mobile) | Noctorium Stats for Android, in Dart with Flutter. |
| [Noctorium-song-find-desktop-rust](https://github.com/Noctorium/Noctorium-song-find-desktop-rust) | Noctorium Song Find for Windows, macOS and Linux, in Rust: which song is playing, from the microphone or the computer's own sound. |
| [Noctorium-song-find-mobile-dart](https://github.com/Noctorium/Noctorium-song-find-mobile-dart) | Noctorium Song Find for Android, in Dart with Flutter: from the microphone or what the phone is playing. |
| [Noctorium-Website](https://github.com/Noctorium/Noctorium-Website) | [noctorium.xyz](https://noctorium.xyz), with the latest release and the [guides](https://noctorium.xyz/docs). |

To build the desktop app you need JDK 21:

```bash
git clone --recursive https://github.com/Noctorium/Noctorium-Desktop.git
cd Noctorium-Desktop && ./gradlew run
```

---

<sub>Noctorium was called Spiceity before 0.4. It is an independent third-party client, free software
under the GPL-3.0, and not affiliated with Google, YouTube, SoundCloud, Bandcamp, Spotify, Apple,
Deezer, Tidal, Last.fm, Libre.fm, ListenBrainz or Discord.</sub>
