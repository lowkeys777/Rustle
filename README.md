<p align="center">
  <img src="banner.svg" alt="Rustle. Your music, without the weight." width="100%">
</p>

<p align="center">
  <a href="https://github.com/lowkeys777/Rustle/releases/latest"><img src="https://img.shields.io/github/v/release/lowkeys777/Rustle?style=for-the-badge&label=version&color=e8844a&labelColor=15110e&for=0.7.5" alt="Newest version"></a>
  <a href="https://github.com/lowkeys777/Rustle/releases"><img src="https://img.shields.io/github/downloads/lowkeys777/Rustle/total?style=for-the-badge&color=e8844a&labelColor=15110e" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-11-e8844a?style=for-the-badge&labelColor=15110e" alt="Windows 11">
  <img src="https://img.shields.io/badge/written%20in-Rust-e8844a?style=for-the-badge&labelColor=15110e" alt="Written in Rust">
</p>

<h3 align="center">Spotify on your desktop, without the Spotify app.</h3>

<p align="center">
  <a href="https://github.com/lowkeys777/Rustle/releases/latest/download/RustleSetup.exe"><b>Download for Windows</b></a>
  &nbsp;·&nbsp; about 10 MB &nbsp;·&nbsp; no admin rights needed
</p>

![Liked songs in Rustle](playing.png)

## Why Rustle

- **A library that really disappears.** One button in the top bar, or `Ctrl+B`, hides it completely. No leftover strip of icons.
- **Works the way you know it.** Library on the left, music in the middle, queue on the right and the player below.
- **Save songs.** The plus next to a song puts it into your Liked songs. The menu adds it to a playlist.
- **Search, and keep listening.** Find songs, artists, albums and playlists. Results show up while you type, and your recent searches are one click away. Play a song you found or played lately, and similar songs follow.
- **A queue you control.** Add songs, jump ahead, or remove one with a single click.
- **Light.** With Premium, Rustle plays music without a web view. It takes about 140 to 190 MB while playing, player included.
- **With or without Premium.** Full songs either way. Without Premium, you get Spotify's web player with its normal ads.
- **Equalizer.** Eight bands and ready-made settings, from more bass to clearer voices.
- **Choose your output.** Send the music to your headphones and leave everything else on the speakers.
- **Your colours.** Pick a ready-made set, or choose your own accent and background.
- **Controls in the taskbar.** Hover over Rustle in the taskbar to go back, pause or skip.
- **Updates itself.** A new version shows up as a button. One click and you have it.

| Library hidden | Equalizer |
| :---: | :---: |
| ![The start page with the library gone](hidden.png) | ![The equalizer](sound.png) |

## Two views

|  | Rustle's own view | Web player |
| --- | --- | --- |
| Who can use it | Premium, and on the guest list or with your own app ID | Everyone |
| Spotify app needed | Once, to pick Rustle on your phone or computer | No |
| Full songs | Yes | Yes |
| Ads | None | Without Premium, Spotify's normal ads |
| Equalizer and output | Yes | Yes |
| Web view | Only while the equalizer is on, about 100 MB more | Always, and it uses less memory while you do something else |
| Looks like | The pictures on this page | Spotify's web player in your colours |

**Log in with Spotify** opens Rustle's own view. **No Premium? Use Spotify's web player** opens Spotify's own page inside Rustle, which works for every account. Rustle never skips or mutes ads.

## Get started

1. Download [`RustleSetup.exe`](https://github.com/lowkeys777/Rustle/releases/latest/download/RustleSetup.exe), open it and choose **Install**.
2. With Premium, press **Log in with Spotify**. Without it, choose **No Premium? Use Spotify's web player** and you are done.
3. Pick a song. The first time, Rustle guides you through three steps:
   - **Download the player.** It is [Soloist](https://developer.spotify.com/documentation/soloist), Spotify's own small player.
   - **Make your key** on [Spotify's page](https://developer.spotify.com/dashboard/soloist). It needs Premium and is only for you, so never share it.
   - **Pick Rustle once** in the device list of the Spotify app on your phone, in the same Wi-Fi.

> [!NOTE]
> Spotify only allows a few people per small app, so lowkeys777 has to add you before you can log in to Rustle's own view. You can also create your own app at [developer.spotify.com](https://developer.spotify.com/dashboard) and use its ID.

<details>
<summary><b>Windows says it protected my PC</b></summary>

<br>

The installer is not signed with a paid certificate, so Windows does not know it yet. If you downloaded it from this page, choose **More info** and then **Run anyway**.

</details>

<details>
<summary><b>My phone does not show Rustle</b></summary>

<br>

Rustle must be waiting for your phone, and both must be in the same Wi-Fi. If Windows asks about network access for **soloist**, allow it. Turn off any VPN on the phone, close the Spotify app completely and open it again. On an iPhone, Spotify also needs permission under Settings, Privacy & Security, **Local Network**.

</details>

<details>
<summary><b>Rustle asks for permission when I save a song</b></summary>

<br>

If you logged in before version 0.7, Rustle could only read your library. Press **Allow it** and agree on Spotify's page. Rustle then saves the song, and you are not asked again.

</details>

<details>
<summary><b>How do I remove it?</b></summary>

<br>

Like any other app: Windows Settings, **Apps**, **Installed apps**, Rustle.

</details>

## Shortcuts

| Keys | What they do |
| --- | --- |
| `Ctrl` `B` | Show or hide the library |
| `Ctrl` `K` | Search |
| `Space` | Play or pause |
| `Ctrl` `←` / `Ctrl` `→` | Previous or next song |
| `Alt` `←` / `Alt` `→` | Back or forward |
| Side buttons of the mouse | Back or forward |
| Right-click a song | Queue, playlists and album |

---

<p align="center">
  <sub>Made by <a href="https://github.com/lowkeys777">lowkeys777</a> with <a href="https://claude.com/claude-code">Claude</a>.<br>
  Rustle is an independent project. It is not made, approved or sponsored by Spotify.<br>
  Spotify is a trademark of Spotify AB.</sub>
</p>
