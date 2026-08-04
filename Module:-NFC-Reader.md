Allows you to use an PC/SC compatible NFC reader to watch videos associated to NFC Cards/Tags.

We've tested with both `PN532 USB` and `ACS ACR122U` NFC readers specifically.  If you have a reader that is PC/SC compatible but it isn't being recognized, please let us know.

Contributors: [jmcerrejon](https://github.com/jmcerrejon), [anthonycaccese](https://github.com/anthonycaccese/)

<img src="https://github.com/user-attachments/assets/6461b6a7-cfcf-4caf-818e-3061ef9862f9" />

## Features

- Start video playback via NFC cards
- Maps cards to videos via per-card text files in an nfc_tags data directory. The filename is the display title, line 1 the card UID and line 2 the video path or URL
- Path supports relative or absolute paths along with remote URLs and YouTube video/playlist URLs
- Resume playback supports playlist position as well as timecode so you can create "boxset" cards that contain a reference to a playlist for things like a full season of a given show or a YouTube playlist.
- Tapping an unknown card will auto-create a stub tag file for it; simply rename that generated file and add a path to map the card

## Settings

| Option | Values | Info |
| --- | --- | --- |
| Enabled | On/Off | Sets if the module should display in the main module list when you start 240-MP. |
| Tags Directory | Default or User Selected | Allows you to choose where the module will look for tag mapping files |
| Resume Playback | Ask/Always/Never | 'Ask' will present you with an option to restart playback or resume, 'Always' will resume without asking and 'Never' will restart playback from the beginning without asking |
| YouTube Video Resolution | 480p (Default), 720p, 1080p | Set the resolution of the video to request from YouTube for playback.  I recommend to keep this on 480p for the Raspberry Pi on a CRT for best performance |
| Auto Show Subtitles | On/Off/Forced Only | Sets your preference for subtitle display when starting playback.  On means if a subtitle is available then it will be set to display be default (based on your language preference).  Forced only means it will attempt to find a subtitle track with a forced flag based on your language preference and if not default to off.  Off will default to off =).  All options still allow you toggle during playback. |
| Subtitle Language | [Language] | Sets your preferred language for subtitles and works in conjunction with the `Auto Show Subtitles` setting |

## To Enable

1. Connect a compatible NFC Reader (we use and recommend `PN532 USB` or `ACS ACR122U` reader variants)
2. Make sure the necessary drivers are installed
    - On Raspberry Pi:
        - Run the nfc reader set up script via:
            ```
            bash <(curl -fsSL https://github.com/anthonycaccese/240-mp/releases/latest/download/setup-nfc-reader.sh)
            ``` 
        - This will set up the needed drivers on Raspberry Pi, you should see your reader is detected when it completes
    - On macOS:
        - The PC/SC drivers are included by default on MacOS so plugging in a compatible NFC reader should just work
    - On SteamOS:
        - PN532 USB readers work out of the box typically.  however if you find your PN532 reader is not connecting then run the nfc reader setup script via: 
            ```
            bash <(curl -fsSL https://github.com/anthonycaccese/240-mp/releases/latest/download/setup-nfc-reader.sh)
            ```
3. Create a .txt file for each card/tag you'd like to map inside the `/nfc_tags/` directory located in 240-MP's data directory
    - Where:
        - On Raspberry Pi / SteamOS: `~/.local/share/240-MP/nfc_tags/`
        - On macOS: `~/Library/Application Support/240-MP/nfc_tags/`
    - Note: When you tap an un-mapped card with the module active... it will create a starting .txt for you in the same directory so you can simply change it's filename and add a video path the second line (the card ID will already be added on the first line for you).  So if you'd like to wait until the module is running you can do this step later.
    - For each .txt file you add:
        - The filename will be used as the `Title` of the card in the UI
        - The first line of the .txt file should be the `ID` of the Card you'd like to map
        - The second line of the .txt file should be the `Path` of the video you'd like to play
        - Example: `Contact (1997) Trailer.txt`
            ```
            04:23:58:DF:3F:02:89
            https://www.youtube.com/watch?v=SRoj3jK37Vc
            ```
        - Paths can be absolute, relative, direct media URLs, or YouTube page URLs (YouTube playback requires `yt-dlp` to be installed).
        - Relative paths are resolved from the app/data roots at runtime.
5. Then go to `Settings > NFC Reader` and set `Enabled` to `On`
6. Open NFC Reader from the module list
7. Present a mapped card to start playback

## YouTube URL support

Make sure the latest version of yt-dlp is installed (mpv requires this to resolve YouTube URLs at playback time):
- On Raspberry Pi:
    - run the following (this will install the latest direct from yt-dlp and place it directly in your path)
        ```
        sudo wget https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp -O /usr/local/bin/yt-dlp && sudo chmod a+rx /usr/local/bin/yt-dlp
        ```
- On macOS: `brew install yt-dlp`
- On SteamOS: follow [these steps](https://github.com/anthonycaccese/240-MP/blob/main/INSTALL.md#youtube-yt-dlp)

## Additional Notes
- This is the `PN532 USB` reader we built and tested with: https://www.amazon.com/dp/B0DKTK9VS9
- This is the `ACS ACR122U` reader we built and tested with: https://www.amazon.com/dp/B07KRKPWYC
- Here is a 3D printed sleeve I made for that `ACS ACR122U` reader: https://makerworld.com/en/models/3062671-acs-acr122u-sleeve
- If you would like to print labels for your NFC cards, I've had good luck with using 2"x3" sized labels ([Avery Template 5619](https://www.avery.com/templates/5619) is a good model to work from)