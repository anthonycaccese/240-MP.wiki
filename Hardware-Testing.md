This page provides an overview of the devices tested so far with **240-MP**. Depending on your device, performance and playback (especially for analog/CRT configurations) will vary.  

If you have a working configuration that you don't see listed here, please add the details to [this discussion](https://github.com/anthonycaccese/240-MP/discussions/44) and we'll look to get it added here for everyone to see.

## Summary

| Device | Video Playback | CRT TV Output | Modern TV Output |
| :--- | :--- | :--- | :--- |
| **[Raspberry Pi 3B](#raspberry-pi-3b) / [3B+](#raspberry-pi-3b-1)** | Up to 720 or 1080p H264 * | Yes (480i/576i via composite) | Yes |
| **[Raspberry Pi 4B](#raspberry-pi-4b)** | Up to 1080p H264/HEVC | Yes (480i/576i via composite) | Yes |
| **[Raspberry Pi 5](#raspberry-pi-5)** | Up to 4K HEVC | Yes (480i/576i via composite) | Yes |

> [!NOTE]
> On a Pi3b/3b+, video playback performance will depend on the video/decode settings used for MPV. The default config enables 1080p playback at the expense of crop not working for 1080p/720p videos. Please read the details in the Pi3 sections below

## Details

### Raspberry Pi 3B

<img src="https://github.com/user-attachments/assets/25b7c4cf-6050-4997-9ea9-bcd724d4d38b" alt="Raspberry Pi 3B" />

* **Video Playback:** Up to 720 or 1080p H264
* #### CRT TV Output
    * **Method 1:** Composite via the 3.5mm TRRS Composite A/V Jack
        * Target Resolution: 480i/576i
        * Cable Used: Adafruit A/V Composite Cable
        * MPV video/decode params: `--vo=gpu --gpu-context=drm --hwdec=v4l2m2m`
            * This profile enables smooth 1080p H264 video playback at the expense of the crop feature not working for 1080p/720p videos (it will work for SD videos).
            * If crop is important for your use case then on a Pi3 you can change the video decode settings to: `--vo=drm --hwdec=v4l2m2m-copy`
            * With that profile 1080p playback will not be smooth on a Pi3 however 720p and below will still work well.
            * Details on how to change the profile can be found [here](https://github.com/anthonycaccese/240-MP/blob/main/BUILDING.md#video-decode-tuning-mpv_video_args).
        * Configuration Tested (`config.txt`):
            ```ini
            # --- Global ---
            disable_fw_kms_setup=1
            disable_splash=1
            disable_overscan=1
            dtparam=audio=on
            # Composite
            enable_tvout=1
            sdtv_mode=0      # 0 = NTSC, 2 = PAL
            sdtv_aspect=1    # 1 = 4:3
            # --- Pi 3B ---
            [pi3]
            # Drivers & Video
            dtoverlay=vc4-fkms-v3d,cma-256
            # Overclocking
            over_voltage=4
            arm_freq=1300
            core_freq=450
            sdram_freq=500
            # --- Global ---
            [all]
            ```
* #### Modern TV Output
    * **Method 1:** HDMI Cable via the HDMI Port
        * Target Resolution: up to 1080p
        * Cable Used: Standard HDMI Cable
        * MPV video/decode params: `--vo=gpu --gpu-context=drm --hwdec=v4l2m2m`
            * This profile enables smooth 1080p H264 video playback at the expense of the crop feature not working for 1080p/720p videos (it will work for SD videos).
            * If crop is important for your use case then on a Pi3 you can change the video decode settings to: `--vo=drm --hwdec=v4l2m2m-copy`
            * With that profile 1080p playback will not be smooth on a Pi3 however 720p and below will still work well.
            * Details on how to change the profile can be found [here](https://github.com/anthonycaccese/240-MP/blob/main/BUILDING.md#video-decode-tuning-mpv_video_args).
        * Configuration Tested (`config.txt`):
            ```ini
            # --- Global ---
            disable_fw_kms_setup=1
            disable_splash=1
            disable_overscan=1
            # HDMI
            display_auto_detect=1
            hdmi_force_hotplug=1
            # --- Pi 3B ---
            [pi3]
            # Drivers & Video
            dtoverlay=vc4-fkms-v3d,cma-256
            # Overclocking
            over_voltage=4
            arm_freq=1300
            core_freq=450
            sdram_freq=500
            # --- Global ---
            [all]
            ```

### Raspberry Pi 3B+

<img src="https://github.com/user-attachments/assets/6e2aec7c-72d0-4806-a3ba-0bd3dc5d2f82" alt="Raspberry Pi 3B+" />

* **Video Playback:** Up to 720 or 1080p H264
* #### CRT TV Output
    * **Method 1:** Composite via the 3.5mm TRRS Composite A/V Jack
        * Target Resolution: 480i/576i
        * Cable Used: Adafruit A/V Composite Cable
        * MPV video/decode params: `--vo=gpu --gpu-context=drm --hwdec=v4l2m2m`
            * This profile enables smooth 1080p H264 video playback at the expense of the crop feature not working for 1080p/720p videos (it will work for SD videos).
            * If crop is important for your use case then on a Pi3 you can change the video decode settings to: `--vo=drm --hwdec=v4l2m2m-copy`
            * With that profile 1080p playback will not be smooth on a Pi3 however 720p and below will still work well.
            * Details on how to change the profile can be found [here](https://github.com/anthonycaccese/240-MP/blob/main/BUILDING.md#video-decode-tuning-mpv_video_args).
        * Configuration Tested (`config.txt`):
            ```ini
            # --- Global ---
            disable_fw_kms_setup=1
            disable_splash=1
            disable_overscan=1
            dtparam=audio=on
            # Composite
            enable_tvout=1
            sdtv_mode=0      # 0 = NTSC, 2 = PAL
            sdtv_aspect=1    # 1 = 4:3
            # --- Pi 3B+ ---
            [pi3+]
            # Drivers & Video
            dtoverlay=vc4-fkms-v3d,cma-256
            # Overclocking
            over_voltage=2
            arm_freq=1500
            core_freq=500
            sdram_freq=500
            # --- Global ---
            [all]
            ```
* #### Modern TV Output
    * **Method 1:** HDMI Cable via the HDMI Port
        * Target Resolution: up to 1080p
        * Cable Used: Standard HDMI Cable
        * MPV video/decode params: `--vo=gpu --gpu-context=drm --hwdec=v4l2m2m`
            * This profile enables smooth 1080p H264 video playback at the expense of the crop feature not working for 1080p/720p videos (it will work for SD videos).
            * If crop is important for your use case then on a Pi3 you can change the video decode settings to: `--vo=drm --hwdec=v4l2m2m-copy`
            * With that profile 1080p playback will not be smooth on a Pi3 however 720p and below will still work well.
            * Details on how to change the profile can be found [here](https://github.com/anthonycaccese/240-MP/blob/main/BUILDING.md#video-decode-tuning-mpv_video_args).
        * Configuration Tested (`config.txt`):
            ```ini
            # --- Global ---
            disable_fw_kms_setup=1
            disable_splash=1
            disable_overscan=1
            # HDMI
            display_auto_detect=1
            hdmi_force_hotplug=1
            # --- Pi 3B+ ---
            [pi3+]
            # Drivers & Video
            dtoverlay=vc4-fkms-v3d,cma-256
            # Overclocking
            over_voltage=2
            arm_freq=1500
            core_freq=500
            sdram_freq=500
            # --- Global ---
            [all]
            ```

### Raspberry Pi 4B

<img src="https://github.com/user-attachments/assets/f4edd147-1ba9-4df0-a557-29ff7335bd37" alt="Raspberry Pi 4B" />

* **Video Playback:** Up to 1080p H264/HEVC
* #### CRT TV Output
    * **Method 1:** Composite via the 3.5mm TRRS Composite A/V Jack
        * Target Resolution: 480i/576i
        * Cable Used: Adafruit A/V Composite Cable
        * MPV video/decode params: `--vo=drm --hwdec=v4l2m2m-copy`
        * Configuration Tested (`config.txt`):
            ```ini
            # --- Global ---
            disable_fw_kms_setup=1
            disable_splash=1
            disable_overscan=1
            dtparam=audio=on
            # Composite
            enable_tvout=1
            sdtv_mode=0      # 0 = NTSC, 2 = PAL
            sdtv_aspect=1    # 1 = 4:3
            # --- Pi 4B ---
            [pi4]
            # Drivers & Video
            dtoverlay=vc4-fkms-v3d,cma-256
            dtoverlay=rpivid-v4l2
            # Overclocking
            over_voltage=2
            arm_freq=1750
            gpu_freq=600
            # --- Global ---
            [all]
            ```
    * **Method 2:** VGA / S Video / Composite via the VGA666 Pihat
        * Credit: [bighomso](https://github.com/anthonycaccese/240-MP/discussions/44#discussioncomment-17402183)
        * Target Resolution: 480i/576i
        * Cable Used: Generic VGA and S-Video/Composite
        * Devices Used: [VGA666 Pihat adaptor](https://www.aliexpress.com/item/32801996414.html) + [VGA to AV Signal Adapter](https://www.aliexpress.com/item/1005005274323096.html)
        * MPV video/decode params: `--vo=drm --hwdec=v4l2m2m-copy`
        * Configuration Tested (`config.txt`):
            ```ini
            # --- Global ---
            arm_64bit=1
            disable_fw_kms_setup=1
            disable_splash=1
            disable_overscan=1
            dtparam=audio=on

            # --- VGA666 Out --- 
            dtoverlay=vga666
            enable_dpi_lcd=1
            display_default_lcd=1

            # --- Pi 4B ---
            [pi4]

            # Drivers & Video
            dtoverlay=vc4-fkms-v3d,cma-256
            dtoverlay=rpivid-v4l2

            # Overclocking
            over_voltage=2
            arm_freq=1750
            gpu_freq=600

            # --- Global ---
            [all]
            dtparam=spi=on
            dtparam=i2c_arm=on
            enable_uart=1
            dtoverlay=w1-gpio
            ```
* #### Modern TV Output
    > Note: If you using a 4K TV and find that 1080p video content is stuttering then please try adding `drm-mode=1920x1080@60` to your `mpv.conf` file.  That will tell mpv to keep its video output at 1920x1080 and rely on your TV's built in methods to scale it up to 4k which should reduce the load enough on your Pi to smooth out playback.
    * **Method 1:** HDMI Cable via the HDMI Port
        * Target Resolution: up to 4K
        * Cable Used: Standard HDMI Cable
        * MPV video/decode params: `--vo=drm --hwdec=v4l2m2m-copy`
        * Configuration Tested (`config.txt`):
            ```ini
            # --- Global ---
            disable_fw_kms_setup=1
            disable_splash=1
            disable_overscan=1
            # HDMI
            display_auto_detect=1
            hdmi_force_hotplug=1
            # --- Pi 4B ---
            [pi4]
            # Drivers & Video
            dtoverlay=vc4-fkms-v3d,cma-256
            dtoverlay=rpivid-v4l2
            # Overclocking
            over_voltage=2
            arm_freq=1750
            gpu_freq=600
            # --- Global ---
            [all]
            ```

### Raspberry Pi 5

<img src="https://github.com/user-attachments/assets/90de069f-082e-4ce6-9966-3f5d9804b64c" alt="Raspberry Pi 5" />

* **Video Playback:** Up to 4K HEVC
* #### CRT TV Output
    > Note: The Pi 5 can sometimes report its composite raster inconsistently (sometimes a narrow `704×432` instead of the standard `720×480i`), which will render mpv playback as horizontally squished.  If this happens on your Pi 5 then one option to solve for it is to add a `-monitorpixelaspect=0.82` to your `mpv.conf` file (pixel_aspect = (4/3) / (704/432) = 0.82)

    * **Method 1:** Composite via a custom soldered RCA port ([details](https://www.hackster.io/simon-vavpotic/raspberry-pi-5-how-to-make-composite-video-output-ab0ac3))
        * Target Resolution: 480i/576i
        * Cable Used: Composite cable for video + USB adapter for audio
        * MPV video/decode params: `--vo=drm --hwdec=auto-safe`
        * Configuration Tested (`config.txt`):
            ```ini
            # --- Global ---
            disable_splash=1
            disable_overscan=1
            # Composite
            enable_tvout=1
            sdtv_mode=0      # 0 = NTSC, 2 = PAL
            sdtv_aspect=1    # 1 = 4:3
            # --- Pi 5 ---
            [pi5]
            # Drivers & Video
            dtoverlay=vc4-kms-v3d,cma-512,composite=1
            # --- Global ---
            [all]
            ```
    * **Method 2:** HDMI-to-RGB ([details](https://github.com/anthonycaccese/240-MP/issues/13#issuecomment-4706639210))
        * Credit: [butterrsoft](https://github.com/anthonycaccese/240-MP/issues/13#issuecomment-4706639210)
        * Target Resolution: 480i
        * Cable Used: Please read the [details](https://github.com/anthonycaccese/240-MP/issues/13#issuecomment-4706639210) as its a bit more involved than just a cable set up (it requires a custom EDID to be programed either on the dongle or the Pi)
        * MPV video/decode params: `--vo=drm --hwdec=auto-safe`
        * Configuration Tested (`config.txt`):
            ```ini
            # --- Global ---

            arm_64bit=1
            disable_fw_kms_setup=1
            disable_splash=1
            disable_overscan=1
            dtparam=audio=on

            # HDMI
            display_auto_detect=1
            hdmi_force_hotplug=1

            # --- Pi 5 ---
            [pi5]

            # Drivers & Video
            dtoverlay=vc4-kms-v3d

            # --- Global ---
            [all]
            ```
* #### Modern TV Output
    * **Method 1:** HDMI Cable via the HDMI Port
        * Target Resolution: up to 4K
        * Cable Used: Standard HDMI Cable
        * MPV video/decode params: `--vo=drm --hwdec=auto-safe`
        * Configuration Tested (`config.txt`):
            ```ini
            # --- Global ---
            disable_splash=1
            disable_overscan=1
            # HDMI
            display_auto_detect=1
            hdmi_force_hotplug=1
            # --- Pi 5 ---
            [pi5]
            dtoverlay=vc4-kms-v3d
            # --- Global ---
            [all]
            ```

## Other Notes

* If you need to switch between modern displays and CRT monitors, ensure `/boot/firmware/config.txt` is updated accordingly to match your target output type.
