## Color Schemes

240-MP has a set of color schemes that you can change directly in settings...

| Video 1 | Late Night |
| --- | --- |
| <img src="https://github.com/user-attachments/assets/4ef9be8e-329b-45ac-a7ab-3b242d83c5f5" /> | <img src="https://github.com/user-attachments/assets/04f34b15-1604-47cf-87e7-d1b86e737e18" /> |

| Synthwave | Terminal | T-120 |
| --- | --- | --- |
| <img src="https://github.com/user-attachments/assets/c649b87e-aec9-4b49-bd5f-36ab7078afed" /> | <img src="https://github.com/user-attachments/assets/749df541-30b9-4b32-8f12-bbd3dfd504c5" /> | <img src="https://github.com/user-attachments/assets/a1aaa0be-f1b9-4ec1-847d-6da56da74dee" /> |

| Amber | Kinescope |
| --- | --- |
| <img src="https://github.com/user-attachments/assets/2134d873-2b69-4676-afaf-12b338d08902" /> | <img src="https://github.com/user-attachments/assets/bc7c0021-9c74-45aa-857d-7a74f92450d2" /> |

It also supports the display of user supplied color schemes...

**Steps**

1. Create a file called `custom_color_schemes.json` and place it in your configuration directory:
    - On Raspberry Pi OS: `~/.local/share/240-MP/`
    - On macOS: `~/Library/Application Support/240-MP/`
2. Populate that file with the following content:
    ```
    {
        "THEMENAME": {
            "primary": "#FFFFFF",
            "secondary": "#A1A1A1",
            "tertiary": "#444444",
            "surface": "#000000",
            "accent": "#ff2c76"
        }
    }
    ```
3. Change the HEX values for each property to create your custom color scheme. HEX values must be in the standard 6 character format `#RRGGBB`
4. Change the THEMENAME to be the name you would like your theme to display as in the interface
5. Close/Reopen 240-MP, go to settings and change `Color Scheme` to your theme name
    - If you don't see your theme name as an option check that your file is in the correct location, is named correctly and is formatted correctly.

This structure also allows you to add multiple themes in the same file.  As an example:
```
{
    "2064 ROM": {
        "primary": "#FFFFFF",
        "secondary": "#A1A1A1",
        "tertiary": "#444444",
        "surface": "#000000",
        "accent": "#ff2c76"
    },
    "Aberration": {
        "primary": "#d8544f",
        "secondary": "#efa44d",
        "tertiary": "#6b6e9c",
        "surface": "#2b2d3b",
        "accent": "#8e5f95"
    },
    "Lo-Fi 90s Lighter": {
        "primary": "#f9c54e",
        "secondary": "#e76e50",
        "tertiary": "#f4a462",
        "surface": "#274754",
        "accent": "#2a9d90"
    }
}
```

---

## Set which display 240-MP launches on

If you have a multi display set up you can set which display 240-MP and playback will occur on.

Steps: 

1. Launch 240-MP, it will report the displays is sees (starting from index 0) in console.  Note the display you want to use.
2) Open config.json and add `display_index` property with the index you want to use to the app section like this:
    ```
    "app": {
        "color_scheme": "Video 1",
        "startup_module": "None",
        "display_index": 1
    },
    ```
3. Close 240-MP and restart it

It's safe to keep this setting in place even if you change your display set up in the future.  If the index you set isn't found 240-MP will simply default back to index 0.
