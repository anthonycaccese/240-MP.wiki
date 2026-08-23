A simple (list navigation focused) Plex client for browsing and playback of content on a CRT TV. 

Allows you to view content from any servers and libraries associated with your account.  It requires internet access as well as authentication via Plex to function.

Built using Plex's public API: https://developer.plex.tv/pms/

Contributors: [anthonycaccese](https://github.com/anthonycaccese/), [tmcleroy](https://github.com/tmcleroy), [Biduleman](https://github.com/Biduleman)

## Video Overview

[![Watch on Youtube](https://github.com/user-attachments/assets/0396026f-1893-4273-9830-3417c1a0eb5f)](https://www.youtube.com/watch?v=r-gylGDoELY&t=293s)

## Features

**Browse & Discover**
- Supports Movie, TV Show and Other Video Library types (Music and Photo are not currently supported)
- Library, collection, playlist, and category browsing
- Recommendation hubs: Continue Watching, Trending, and Dynamic Recommendations
- Alphabetical jump navigation
- Show/Season browsing
- Movie editions

**Playback (through MPV)**
- Direct Playback or Transcode options
- Wide codec support (HEVC, AV1, VP9, and more)
- Audio track selection and playback switching
- Subtitle track selection and playback switching 
- Progress sync and resume
- Custom MPV OSC/OSD designed for CRT usage
- Auto play next episode for TV Libraries

**NFC Cards**
- Write an NFC card for a movie, episode, season or show straight from its detail screen
- Show and season cards can play sequentially (next unwatched episode) or shuffled
- Shuffle cards play jukebox style and leave your watch history alone

**Account**
- Pin Auth via plex.tv/link
- Managed account user switch
- Server switching (both managed local and shared remote servers)
- Automatic server connection probing (local → remote → relay fallback) for both local and remote server access
- Library selection

## Settings

| Option | Values | Info |
| --- | --- | --- |
| Enabled | On/Off | Sets if the Plex module should display in the main module list when you start 240-MP. |
| Current User | Dynamic (based on your account's user list | Displays the list of managed users under your account and allows you to select which user to browse Plex as from that list. |
| Auto Sign In | On/Off | Sets if the browsing will require to select a user each time or to use the current user as its default. |
| Server | Dynamic (based on your account's server list | Displays the list of available servers associated with your plex account (both managed and servers that are shared with you). |
| Libraries | Dynamic (based on the selected server) | Allows you to select which libraries you would like to display when browsing the selected server. |
| Video Quality | Direct Playback and Transcoding Options | Direct playback will stream the video direct from plex to your device.  On a Raspberry Pi 4 I've had success with 1080p HEVC files but depending on bitrate your mileage may vary.  If you are trying to watch video that a Raspberry Pi can't natively decode then you can use this option to have your server transcode the content before sending to the Raspberry Pi for playback. |
| Resume Playback | Ask/Always | `Ask` will present you with an option to restart playback or resume and `Always` will resume without asking. |
| Auto Play Next Episode | On/Off | Defaults to off, if turned on it will auto play the next episode from a given season until the end of a season |
| Sign Out | -- | Signs you out of plex and deauthorizes 240-MP from your account.  When you open the Plex module you will be presented with Pin Auth again. |

## To Enable

Go to `Settings > Plex` and set `Enabled` to `On`

## NFC Cards

If you also use the [NFC Reader](https://github.com/anthonycaccese/240-MP/wiki/Module:-NFC-Reader) module, you can make a physical card that plays something from your Plex library.

Browse to a movie, show, season or episode and choose `Write NFC Card` (the option appears only when the NFC Reader module is enabled and a reader is plugged in). Tap a card when prompted, and for a show or season you can also pick how it should play:

| Mode | What it does |
| --- | --- |
| Sequential Episodes | Plays the next episode you haven't watched. Tap the card again another day and it carries on from where you left off |
| Shuffle Episodes | Plays a random episode, jukebox style. Plays through every episode once before repeating any |

Cards use your **currently selected server and user profile**. Tapping a card never switches servers or profiles so if the item isn't on the current server, or the current profile can't see it, you'll get a "not found on this server" message when you try playback.

Playback follows this module's own settings, so `Resume Playback`, `Video Quality` and `Auto Play Next Episode` all apply. Worth knowing: with `Auto Play Next Episode` off, a show card plays a single episode and stops, shuffle included.

`Shuffle Episodes` deliberately doesn't report progress back to Plex (this means a shuffle card won't mark episodes watched or add them to Continue Watching) so you can leave one running without losing your place in a show you're actually working through.

For the tag file format, hand-writing cards, and a note about libraries on Plex's older metadata agents, see [Plex cards](https://github.com/anthonycaccese/240-MP/wiki/Module:-NFC-Reader#plex-cards) on the NFC Reader page.

## Authentication Model

The Auth method implements Plex's JWT Authentication documented here: https://developer.plex.tv/pms/#section/API-Info/Authenticating-with-Plex

When you sign in to Plex, 240-MP receives an authentication token from Plex's servers and saves it to a file called plex_auth.json in the app's data directory. This token is what allows the app to recognize you and communicate with your Plex server without signing in again each time. The token is stored as-is (not additionally encrypted) and the file is created with owner-only read/write permissions (chmod 600) before the token is written to it.

**Why did I set it up this way?**

240-MP was built as a personal hobby project for what I thought was a pretty niche use case (i.e. running Plex on a Raspberry Pi through a CRT). I built it to run on a dedicated Pi on a secured local home network. It's not designed for large-scale deployment, multi-user or public network use.

Based on that, the main things that keep your token safe are:
1. You physically control the device, and
2. It lives on a network you trust.

The chmod 600 permission sits on top of those as an extra layer as it stops other user accounts on the same Pi from reading the file. File permissions don't protect against someone with physical access to the SD card or root on the machine, because they can read any file regardless. For a dedicated appliance you keep at home I thought that was an acceptable trade-off, and it's why I focused on points 1 and 2 most.

I went with OS-level file permissions instead of encryption because, on a headless Pi that boots straight into the app, there's nowhere genuinely "safe" to keep an encryption key.  Encryption would only help if the key lived somewhere more protected (a hardware security module, or a passphrase you type at each launch), and neither of those fit the "turn it on and it just works" experience I wanted. It's something I'm open to exploring later, but I chose to keep it simple for now.

It's also worth noting the JWT token has a limited lifetime and refreshes on a rolling basis, and you can revoke 240-MP's access at any time from Plex's authorized device list.  So even in a worst case, a token has a bounded life and a kill switch that you control.

**What does that mean for you?**

240-MP's Plex module only communicates to Plex directly - it has no other communication paths to any other service (the source code for the module is provided to help you validate this).  Your token stays protected as long as you keep the following in mind:

- Run your Pi with a real user account and a strong password (modern Raspberry Pi OS already makes you create one during imaging) and if you enable SSH, don't pair it with a weak password.
- Keep your Pi running 240-MP on your local home network.
- Don't share or copy the plex_auth.json file anywhere.
- Remember that SD card backups/images contain the token too — if you image or clone your card to troubleshoot or hand it off, treat that image as if it contains your Plex login.
- If you lose access to your Pi for any reason, de-authorize 240-MP from Plex's authorized device list.