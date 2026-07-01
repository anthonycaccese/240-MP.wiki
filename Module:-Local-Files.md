Allows you to browse and view video and image content from a local or mounted directory.

Contributors: [anthonycaccese](https://github.com/anthonycaccese/), [danhunsaker](https://github.com/danhunsaker/)

## Video Overview

[![Watch on Youtube](https://github.com/user-attachments/assets/48e26812-3d92-407d-9dd1-270dcc39c67a)](https://www.youtube.com/watch?v=r-gylGDoELY&t=42s)

## Current Features

**Browse**
- Folder browsing (including symlinks)
- M3U playlist directory creation

**Playback (through MPV)**
- Supported video file types: `"mp4", "mkv", "avi", "mov", "m4v", "webm", "wmv", "flv", "f4v", "mpg", "mpeg", "vob"`
- Supported image file types: `"jpg", "jpeg", "png", "gif", "webp", "bmp", "tif", "tiff"`
- Playlist support using m3u and m3u8 files
- Loop playback support
- Shuffle playback support
- Progress save and resume
- Switch audio/subtitle tracks during playback
- Custom MPV OSC/OSD designed for CRT usage
- Subtitle preferences (auto subtitle and preferred language)

## Settings

| Option | Values | Info |
| --- | --- | --- |
| Enabled | On/Off | Sets if the Local Files module should display in the main module list when you start 240-MP. |
| Media Directory | Default or User Selected | Allows you to choose where the Local Files module will look for content |
| Loop Playback | On/Off | Defines if playback should loop or not |
| Shuffle Playback | On/Off | Defines if playback should shuffle its items or not.  When this is turned on Resume Playback will not activate for playlists. |
| Resume Playback | Ask/Always/Never | 'Ask' will present you with an option to restart playback or resume, 'Always' will resume without asking and 'Never' will restart playback from the beginning without asking |
| Auto Show Subtitles | On/Off/Forced Only | Sets your preference for subtitle display when starting playback.  On means if a subtitle is available then it will be set to display be default (based on your language preference).  Forced only means it will attempt to find a subtitle track with a forced flag based on your language preference and if not default to off.  Off will default to off =).  All options still allow you toggle during playback. |
| Subtitle Language | [Language] | Sets your preferred language for subtitles and works in conjunction with the `Auto Show Subtitles` setting |
| Image Duration | 5/10/30/60 | Sets the length of time that an image will be displayed for during playback (in seconds) |

## Adding content

Local Files will display and allow you to play any of the supported file types listed above as long as they exist in the local files media directory.

### Media Directory

The default media directory is located at:
- RaspberryPi: `~/.local/share/240-MP/media`
- MacOS: `~/Library/Application Support/240-MP/media`

And you can change that to any directory you like (a different local folder, usb, remote share, etc...) through the `Media Directory` option in settings.

Folder browsing is supported as well so feel free to organize your files in the media directory however you prefer.

### Playlists

Local Files also supports .m3u/.m3u8 playlists and you can use them to create playlists for things like a season of a given TV Show.  Combined with the `Resume Playback` setting, playlists can allow you to keep track of where you are in a given list of items.

Playlists can also mix videos and images together (example use case: https://github.com/anthonycaccese/240-MP/issues/50)

When creating a playlist make sure your line endings are LF.

Here is a working example that I use on my RPi right now to show how they can be structured:

Contents of `!Play All.m3u`
```
01x01 - The Ringer.mkv
01x02 - Cold Spells.mkv
01x03 - The Knight.mkv
01x04 - Kiss 'n Tell.mkv
01x05 - Sing for the Unicorn.mkv
01x06 - That Sinking Feeling.mkv
01x07 - Doppelganger.mkv
01x08 - Underworld Connections.mkv
01x09 - Stinging a Stinger.mkv
01x10 - Hitch in the Works.mkv
01x11 - Fairies in the Spring.mkv
01x12 - The Missing Link.mkv
01x13 - The Moblins Are Revolting.mkv
```

And that file sits in the same folder as the files it references like this:
```
LOZ (1989)\
├─ !Play All.m3u
├─ 01x01 - The Ringer.mkv 
├─ 01x02 - Cold Spells.mkv
├─ 01x03 - The Knight.mkv
├─ 01x04 - Kiss 'n Tell.mkv
├─ 01x05 - Sing for the Unicorn.mkv
├─ 01x06 - That Sinking Feeling.mkv
├─ 01x07 - Doppelganger.mkv
├─ 01x08 - Underworld Connections.mkv
├─ 01x09 - Stinging a Stinger.mkv
├─ 01x10 - Hitch in the Works.mkv
├─ 01x11 - Fairies in the Spring.mkv
├─ 01x12 - The Missing Link.mkv
└─ 01x13 - The Moblins Are Revolting.mkv
```

### How to use a remote share for your media directory

On a Raspberry Pi, CIFS Utilities can be used to map a remote share and then you can set that share to automount on boot through fstab.

Here are the steps:

1. Install CIFS utilities

    CIFS should be included as part of Raspberry Pi OS Lite but if it's not simply run the following to install it:
    ```bash
    sudo apt update
    sudo apt install cifs-utils
    ```

2. Create a mount point

    Create a directory on your Pi where your remote files will be accessible. A common location is inside the `/mnt` directory.  Change `[YOUR_FOLDER_NAME]` in the below command to the name you'd like to use.
    ```bash
    sudo mkdir -p /mnt/[YOUR_FOLDER_NAME]
    ```

3. Mount your share to that mount point

    Mount the network share replacing the placeholders with your server details and login credentials
    ```bash
    sudo mount -t cifs -o username=[YOUR_SHARE_USERNAME],password=[YOUR_SHARE_PASSWORD] //[YOUR_SHARE_IP]/[YOUR_SHARE_FOLDER] /mnt/[YOUR_FOLDER_NAME]
    ```
4. Mount the share automatically on boot

    To ensure the share reconnects automatically every time the Pi boots, add an entry to your `fstab` file:
    
    - Open the file in the nano editor:
        ```bash
        sudo nano /etc/fstab
        ```
    - Add the following line to the bottom of the file:
        ```bash
        //[YOUR_SHARE_IP]/[YOUR_SHARE_FOLDER] /mnt/[YOUR_FOLDER_NAME] cifs credentials=/home/[YOUR_PI_USERNAME]/.smbcredentials,uid=1000,gid=1000,nofail 0 0
        ```
    - Note: The `nofail` option ensures your Pi will still boot properly if the network share is offline and the `.smbcredentials` file is where you'll store your share's username/password in the next step
    - Save the file and exit

5. Store your remote share credentials in `.smbcredentials`

    When using `fstab`, it is best practice to store your credentials in a separate, hidden file so it isn't viewable by other users on the same pi:
    1. Create a credentials file: 
        ```bash
        nano /home/[YOUR_PI_USERNAME]/.smbcredentials
        ```
    2. Add your username and password to that file: 
        ```bash
        username=[YOUR_SHARE_USERNAME]
        password=[YOUR_SHARE_PASSWORD]
        ```
    3. Save the file and then restrict its permissions for security with:
        ```bash
        chmod 600 /home/[YOUR_PI_USERNAME]/.smbcredentials
        ```

    That's it, with those steps complete your remote share should automount on boot and you can update the local files media directory to point to your new directory in `/mnt/` to list files for playback from it.

### How to use an external usb drive for your media directory

On a Raspberry Pi OS Lite I've had great success using a tool called [pi-usb-automount](https://github.com/fasteddy516/pi-usb-automount)

Just follow the install instructions in their Readme and you'll be good to go.  Drives will be mounted under `/media` (it handles both hot-plugging and mount on boot).  Then you can use the media directory browser in 240-MP settings to point to your connected drive.

## Future Ideas

- Music/Audio playback support