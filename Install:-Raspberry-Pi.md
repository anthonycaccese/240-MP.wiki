The following steps will set up an image for your Raspberry Pi with the latest version of 240-MP (and optionally set it up to autostart after boot)

## Requirements

- A RaspberryPi [4](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/), [3B+](https://www.raspberrypi.com/products/raspberry-pi-3-model-b-plus/) or [3B](https://www.raspberrypi.com/products/raspberry-pi-3-model-b/) - These are the only models I've tested with, it may work on others but sorry I can't say for sure
- SD Card (minimum of 4GB)
- Internet Access (either WiFi or network cable will work)

#### Optional
- A CRT TV and a composite cable - Composite out is my recommended way to use 240-MP but it will also work over HDMI as well so just select the config that works for your setup in step 2 below.  This is the composite cable i use if you do happen to have a CRT: https://www.adafruit.com/product/2881
- USB remote control - Keyboard input works well but if you want that experience of sitting back and playing video on a VCR then a remote def helps with that.  I use this one: https://www.amazon.com/dp/B01FVUGPE8

## Steps

1) Write RaspberryPi OS Lite (64-bit) to an SD Card

    I reccomend using [Raspberry Pi Imager](https://www.raspberrypi.com/software/), it handles everything from OS selection to preconfiguring networking and user set up in nice simple flow

    Here is what you should select for OS if using Raspberry Pi Imager:

    | OS > Raspberry Pi OS (other) | Raspberry Pi OS Lite (64-bit) |
    | --- | --- |
    | <img src="https://github.com/user-attachments/assets/f36ab2a3-ab30-44b5-afec-29be78928db9" /> | <img src="https://github.com/user-attachments/assets/9af86866-02a3-4670-8eb1-60daef77c917" /> |

2) After the write is complete, reconnect the card to your PC and update your boot/config.txt to one of the following:

    <details>
        <summary>For composite out on a CRT TV</summary>
        
        # --- Global ---

        arm_64bit=1
        disable_fw_kms_setup=1
        disable_splash=1
        disable_overscan=1
        dtparam=audio=on
        
        # Composite
        enable_tvout=1
        sdtv_mode=0
        sdtv_aspect=1
        
        # --- Pi 4B ---
        [pi4]
        
        # Drivers & Video
        dtoverlay=vc4-fkms-v3d,cma-256
        dtoverlay=rpivid-v4l2
        
        # Overclocking
        over_voltage=2
        arm_freq=1750
        gpu_freq=600
        
        # --- Pi 3B ---
        [pi3]
        
        # Drivers & Video
        dtoverlay=vc4-fkms-v3d,cma-256
        
        # Overclocking
        over_voltage=4
        arm_freq=1300
        core_freq=450
        sdram_freq=500
        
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
    </details>

    <details>
        <summary>For HDMI out</summary>

        # --- Global ---
    
        arm_64bit=1
        disable_fw_kms_setup=1
        disable_splash=1
        disable_overscan=1
        dtparam=audio=on
    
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
        
        # --- Pi 3B ---
        [pi3]
        
        # Drivers & Video
        dtoverlay=vc4-fkms-v3d,cma-256
        
        # Overclocking
        over_voltage=4
        arm_freq=1300
        core_freq=450
        sdram_freq=500
        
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
    </details>

3) Place the SD card in your Raspberry Pi and let it run through its first boot sequence

4) Once complete SSH in and run `sudo raspi-config`

    - Turn on Auto Login: `System Options > Auto Login > Yes`
    - Expand filesystem: `Advanced Options > Expand Filesystem > Yes`
    - Select Finish and allow the Raspberry Pi to reboot

5) After that completes SSH in again and run the following to install the latest version of 240-MP

    ```bash
    bash <(curl -fsSL https://github.com/anthonycaccese/240-mp/releases/latest/download/install.sh)
    ```

    This will install all of the needed dependencies (note: over WiFi it will take about 20 mins to complete) 

    You will get an option at the end of the install script that asks: `Install systemd autostart service? [y/N]` 

    If you type `Y` and press enter it will set up 240-MP to autostart when your Raspberry Pi boots which creates a nice appliance experience (bascially a dedicated 240-MP device).  

    If you choose that option please make sure to enter your primary user for the pi at the next prompt.  If you don't provide one it will set it up for the `Pi` user.

At this point you can type `240mp` to start up the app.  When you quit the app it will automatically shutdown your Pi and if you chose to install the autostart service then the next time you boot your Pi it will boot into 240-MP.

## Uninstall

If you'd like to remove 240-MP and continue to use your SD card for other things you can run the following commands via terminal or over SSH:

```bash
sudo rm -rf /opt/240mp
sudo rm /usr/local/bin/240mp
```

And if you installed the systemd autostart service then be sure to remove it by running the following commands as well:

```bash
sudo systemctl unmask getty@tty1.service autovt@.service
sudo systemctl disable 240mp.service
sudo rm /etc/systemd/system/240mp.service
sudo systemctl daemon-reload
```