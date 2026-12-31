<p align="center">
  <img src="banner.svg" alt="Rustle. Your music, without the weight." width="100%">
</p>

<h3 align="center">Spotify on your desktop, without the Spotify app.</h3>

<p align="center">
  <a href="https://github.com/lowkeys777/Rustle/releases/latest/download/RustleSetup.exe"><img src="download.svg" alt="Download for Windows" width="330"></a>
</p>

<p align="center">
  <a href="https://github.com/lowkeys777/Rustle/releases"><img src="https://img.shields.io/github/downloads/lowkeys777/Rustle/total?style=flat&label=downloads&labelColor=070a08&color=2fd06e" alt="Number of downloads" width="164"></a>
</p>

<p align="center">
  <a href="#features"><img src="nav-features.svg" alt="Features" height="38"></a>
  <a href="#get-started"><img src="nav-start.svg" alt="Get started" height="38"></a>
  <a href="#shortcuts"><img src="nav-keys.svg" alt="Shortcuts" height="38"></a>
  <a href="https://github.com/lowkeys777/Rustle/releases/latest"><img src="nav-new.svg" alt="What is new in the latest version" height="38"></a>
</p>

<p align="center"><sub>About 10 MB. For Windows 11. No admin rights needed. Written in Rust.</sub></p>

<p align="center">
  <img src="shot-playing.svg" alt="Liked songs in Rustle: the library on the left, the songs in the middle, the playing song on the right" width="100%">
</p>

<h2 align="center" id="features">Features</h2>

<p align="center">
  <img src="card-library.svg" width="400" alt="A library that vanishes. One click and it is gone, without a leftover strip of icons. The same button brings it back.">
  <img src="card-search.svg" width="400" alt="Search, and keep listening. Results show up while you type. Play a song you found, and similar songs follow.">
  <img src="card-queue.svg" width="400" alt="A queue you control. Add songs, jump ahead, or throw one out with a single click.">
  <img src="card-equalizer.svg" width="400" alt="An equalizer. Eight bands and ready-made settings, from more bass to clearer voices.">
  <img src="card-output.svg" width="400" alt="Pick where it plays. Music on the headphones, and everything else stays on the speakers.">
  <img src="card-colours.svg" width="400" alt="Your colours. Nine ready-made sets, or your own accent and background.">
  <img src="card-light.svg" width="400" alt="Light on memory. About 140 to 190 MB while music plays with Premium, Spotify's player included.">
  <img src="card-keys.svg" width="400" alt="Media keys just work. Skip, pause and rewind from your keyboard, in any program, or from the taskbar.">
</p>

**And also:** the plus next to a song saves it to your Liked songs, and the menu adds it to a playlist. Rustle works with or without Premium. A new version shows up as a button, and one click installs it.

<p align="center">
  <img src="shot-hidden.svg" width="400" alt="The start page with the library gone">
  <img src="shot-sound.svg" width="400" alt="The equalizer in the settings">
</p>
<h2 align="center">Two views</h2>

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

<h2 align="center" id="get-started">Get started</h2>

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

<h2 align="center" id="shortcuts">Shortcuts</h2>

| Keys | What they do |
| --- | --- |
| `Ctrl` `B` | Show or hide the library |
| `Ctrl` `K` | Search |
| `Space` | Play or pause |
| `Ctrl` `←` / `Ctrl` `→` | Previous or next song |
| `Shift` `←` / `Shift` `→` | 10 seconds back or forward |
| Media keys | Play, pause, next and previous, from any program |
| `Alt` `←` / `Alt` `→` | Back or forward |
| Side buttons of the mouse | Back or forward |
| Right-click a song | Queue, playlists and album |

<p align="center">
  <img src="footer.svg" alt="" width="100%">
</p>

<p align="center">
  <sub>Made by <a href="https://github.com/lowkeys777">lowkeys777</a> with <a href="https://claude.com/claude-code">Claude</a>.<br>
  Rustle is an independent project. It is not made, approved or sponsored by Spotify.<br>
  Spotify is a trademark of Spotify AB.</sub>
</p>
