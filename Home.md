Welcome to the RoonDisplay-Home-Assistant wiki!

Complete Guide: Raspberry Pi Kiosk Display for Home Assistant with Roon Integration
Overview

This guide will help you build a dedicated kiosk display that shows:

Roon "now playing" information with album art when music is playing
Multi-location weather forecasts when music is idle
Brightness control via Home Assistant and Apple HomeKit
Support for multiple Roon zones

## What makes this setup special:

* Clean HTTP API architecture (no SSH complexity)
* HomeKit integration with brightness slider
* Scalable for future additions (e.g., turntable video)
* All configuration in one place

***
## Hardware Requirements

* Raspberry Pi 4 (2GB+ recommended)
* 7-inch display (800x480 or similar)
* MicroSD card (16GB+ recommended)
* Power supply
* Network connection (WiFi or Ethernet)

***
# Part 1: Fresh Raspberry Pi OS Installation

## Step 1.1: Flash Raspberry Pi OS Lite (64-bit)

Download Raspberry Pi Imager from [raspberrypi.com](https://www.raspberrypi.com/software/)
Insert your microSD card
In Imager:

OS: Raspberry Pi OS Lite (64-bit)
Storage: Your SD card
Settings (gear icon):

Set hostname: roondisplay.local
Enable SSH (password authentication)
Set username: pi
Set password: (your choice)
Configure WiFi (if needed)
Set locale settings


Click WRITE

## Step 1.2: First Boot

Insert SD card into Pi and power on
Wait 2-3 minutes for first boot
SSH into the Pi:

bash   ssh pi@roondisplay.local

## Step 1.3: System Update

bash
    sudo apt update
    sudo apt upgrade -y

## Step 1.4: Configure System Settings

Run raspi-config:

bash
    sudo raspi-config

Configure these settings:

* System Options → Boot / Auto Login → Console Autologin
* Display Options → Screen Blanking → No
* Localisation Options → Set your timezone

Finish and reboot when prompted

Verification: After reboot, SSH back in. You should auto-login without a password prompt.

***
# Part 2: Install X11 and Chromium

## Step 2.1: Install Required Packages

bash
    sudo apt install -y xserver-xorg x11-xserver-utils xinit chromium unclutter

What each package does:

xserver-xorg - X Window System
x11-xserver-utils - Includes xset for screen control
xinit - Starts X
chromium - Web browser
unclutter - Hides mouse cursor

## Step 2.2: Verify Installation

bash
    which chromium
    chromium --version

Should return /usr/bin/chromium and a version number.

***
# Part 3: Configure Auto-Start Kiosk

## Step 3.1: Create xinitrc Script

bash
    nano ~/.xinitrc

Paste this content (replace the IP with your Home Assistant IP):

    bash#!/bin/sh
    xset -dpms
    xset s off
    xset s noblank
    unclutter &
    exec chromium --disable-gpu --disable-software-rasterizer --kiosk --incognito --force-device-scale-factor=1.5 http://192.168.68.186:8123/kiosk-display/display?kiosk

Save and exit (Ctrl+X, Y, Enter).

What each line does:

xset -dpms - Disable power management
xset s off - Disable screensaver
xset s noblank - Prevent screen blanking
unclutter & - Hide mouse cursor
exec chromium - Start browser in kiosk mode with 1.5x zoom

## Step 3.2: Configure Auto-Start

bash
    nano ~/.bash_profile

Add this:

    bash# Auto-start X on tty1
    if [ -z "$DISPLAY" ] && [ "$(tty)" = "/dev/tty1" ]; then
        startx -- -nocursor
    fi

Save and exit.

## Step 3.3: Test (Don't reboot yet!)

We haven't created the Home Assistant dashboard yet, so the kiosk will fail. Let's build the rest first.

***
# Part 4: Create Flask API for Display Control

This API allows Home Assistant to control the display brightness via simple HTTP calls.

## Step 4.1: Install Flask

bash
    sudo apt install -y python3-flask

## Step 4.2: Create Brightness Control Script

bash
    sudo nano /usr/local/bin/set-brightness.sh

Paste this:

    bash#!/bin/bash
    # Convert percentage (0-100) to backlight value (0-255)
    PERCENT=$1
    VALUE=$((PERCENT * 255 / 100))
    echo $VALUE | sudo tee /sys/class/backlight/10-0045/brightness > /dev/null

Note: The backlight path 10-0045 is specific to some displays. Check yours with:

bash
    ls /sys/class/backlight/

Use whatever directory name you find.

Save and exit. Make it executable:

bash
    sudo chmod +x /usr/local/bin/set-brightness.sh

## Step 4.3: Test Brightness Control

bash
    sudo /usr/local/bin/set-brightness.sh 20

Display should dim to 20%.

bash
    sudo /usr/local/bin/set-brightness.sh 100

Back to full brightness.

## Step 4.4: Configure Passwordless Sudo
bash
    sudo visudo
    ```

Add this line at the **very end**:
    ```
    pi ALL=(ALL) NOPASSWD: /usr/local/bin/set-brightness.sh

Save and exit (Ctrl+X, Y, Enter).

Test:

    bash/usr/local/bin/set-brightness.sh 50

Should work without asking for password.

## Step 4.5: Create Display On/Off Scripts

bash
    sudo nano /usr/local/bin/display-off.sh

Paste:
    bash#!/bin/bash
    export DISPLAY=:0
    xset s activate

Save and exit.

bash
    sudo nano /usr/local/bin/display-on.sh

Paste:
    bash#!/bin/bash
    export DISPLAY=:0
    xset s reset

Save and exit. Make them executable:

bash
    sudo chmod +x /usr/local/bin/display-off.sh
    sudo chmod +x /usr/local/bin/display-on.sh

## Step 4.6: Create Flask API Server

bash
    nano /home/pi/display-api.py

Paste this complete file:

    python#!/usr/bin/env python3
    from flask import Flask, request, send_file
    import subprocess
    import os
    
    app = Flask(__name__, static_folder='/home/pi', static_url_path='/files')
    
    @app.route('/brightness/<int:value>')
    def set_brightness(value):
        if 0 <= value <= 100:
            subprocess.run(['sudo', '/usr/local/bin/set-brightness.sh', str(value)])
            return {'status': 'ok', 'brightness': value}
        return {'status': 'error', 'message': 'Value must be 0-100'}, 400
    
    @app.route('/display/on')
    def display_on():
        subprocess.run(['/usr/local/bin/display-on.sh'])
        return {'status': 'ok', 'display': 'on'}
    
    @app.route('/display/off')
    def display_off():
        subprocess.run(['/usr/local/bin/display-off.sh'])
        return {'status': 'ok', 'display': 'off'}
    
    @app.route('/turntable')
    def turntable_video():
        return '''
        <!DOCTYPE html>
        <html>
        <head>
            <style>
                body { margin: 0; overflow: hidden; background: black; }
                video { width: 100vw; height: 100vh; object-fit: cover; }
            </style>
        </head>
        <body>
            <video autoplay loop muted playsinline>
                <source src="/files/turntable.mp4" type="video/mp4">
            </video>
        </body>
        </html>
        '''
    
    if __name__ == '__main__':
        app.run(host='0.0.0.0', port=5000)

Save and exit. Make it executable:

bash
    chmod +x /home/pi/display-api.py

## Step 4.7: Create Systemd Service

bash
    sudo nano /etc/systemd/system/display-api.service

Paste:

    ini[Unit]
    Description=Display Control API
    After=network.target
    
    [Service]
    Type=simple
    User=pi
    WorkingDirectory=/home/pi
    ExecStart=/usr/bin/python3 /home/pi/display-api.py
    Restart=always
    
    [Install]
    WantedBy=multi-user.target

Save and exit. Enable and start:

bash
    sudo systemctl daemon-reload
    sudo systemctl enable display-api.service
    sudo systemctl start display-api.service

## Step 4.8: Test the API

bash
    curl http://localhost:5000/brightness/30

Should return: {"brightness":30,"status":"ok"} and display should dim.

bash
    curl http://localhost:5000/brightness/80

Display should brighten.

Verification complete! The Flask API is working.

***
# Part 5: Home Assistant Configuration

## Step 5.1: Create Dashboard in Home Assistant

Log into Home Assistant
Go to Settings → Dashboards
Click + ADD DASHBOARD
Choose New dashboard from scratch
Name it: "Kiosk Display"
Enable "Show in sidebar"
Click CREATE

## Step 5.2: Configure Dashboard YAML

Open your new dashboard
Click three dots (top right) → Edit Dashboard
Click three dots again → Raw configuration editor
Delete any default content
Paste this YAML (adjust entity names to match yours):

yaml
    views:
      - title: Living Room Display
        path: display
        panel: true
        cards:
          - type: vertical-stack
            cards:
              - type: conditional
                conditions:
                  - entity: media_player.living
                    state: playing
                card:
                  type: media-control
                  entity: media_player.living
              
              - type: conditional
                conditions:
                  - entity: media_player.dining
                    state: playing
                card:
                  type: media-control
                  entity: media_player.dining
              
              - type: conditional
                conditions:
                  - entity: media_player.kitchen
                    state: playing
                card:
                  type: media-control
                  entity: media_player.kitchen
              
              - type: conditional
                conditions:
                  - entity: media_player.living
                    state_not: playing
                  - entity: media_player.dining
                    state_not: playing
                  - entity: media_player.kitchen
                    state_not: playing
                card:
                  type: vertical-stack
                  cards:
                    - type: weather-forecast
                      entity: weather.weather_forecast_home
                      name: "Brussels"
                      forecast_type: daily
                      show_forecast: false
                    
                    - type: weather-forecast
                      entity: weather.forecast_beijing
                      name: "Beijing"
                      forecast_type: daily
                      show_forecast: false
    ```

**Important:** Replace entity names with your actual Roon zones and weather entities.

To find your entities:
- **Developer Tools** → **States**
- Search for "media_player" and "weather"

6. Click **SAVE**

## Step 5.3: Get Dashboard URL

The dashboard URL will be:

```
http://[YOUR_HA_IP]:8123/kiosk-display/display

Test it in a regular browser first to verify it works.

## Step 5.4: Configure Trusted Networks (Skip Login)

We need to tell Home Assistant to trust connections from the Pi without requiring login.

1. Install File editor add-on:

* Settings → Add-ons → Add-on Store
* Search for "File editor"
* Install and start it

2. Open File editor from sidebar
3. Open configuration.yaml
4. Add this section (adjust the Pi's IP address):

yaml
    homeassistant:
      auth_providers:
        - type: trusted_networks
          trusted_networks:
            - 192.168.68.217
          allow_bypass_login: true
        - type: homeassistant

5. Save the file

6. Developer Tools → YAML → CHECK CONFIGURATION

7. If valid: Settings → System → RESTART

***
# Part 6: Brightness Control System

## Step 6.1: Add Home Assistant Configuration

Open configuration.yaml in File editor and add these sections:

yaml
    # Display Brightness Control for Kiosk
    rest_command:
      display_on:
        url: "http://192.168.68.217:5000/display/on"
        method: GET
        
      display_off:
        url: "http://192.168.68.217:5000/display/off"
        method: GET
        
      set_display_brightness:
        url: "http://192.168.68.217:5000/brightness/{{ brightness }}"
        method: GET
    
    input_number:
      kiosk_brightness:
        name: Kiosk Display Brightness
        min: 0
        max: 100
        step: 5
        unit_of_measurement: "%"
        icon: mdi:brightness-6
    
    light:
      - platform: template
        lights:
          kiosk_display:
            friendly_name: "Kiosk Display"
            unique_id: kiosk_display_light
            value_template: "{{ states('input_number.kiosk_brightness') | int > 0 }}"
            level_template: "{{ (states('input_number.kiosk_brightness') | float * 2.55) | round(0) }}"
            turn_on:
              - service: input_number.set_value
                target:
                  entity_id: input_number.kiosk_brightness
                data:
                  value: 100
            turn_off:
              - service: input_number.set_value
                target:
                  entity_id: input_number.kiosk_brightness
                data:
                  value: 0
            set_level:
              - service: input_number.set_value
                target:
                  entity_id: input_number.kiosk_brightness
                data:
                  value: "{{ (brightness / 255 * 100) | round(0) }}"

Adjust the IP address (192.168.68.217) to match your Pi's IP.
Save and check configuration.

## Step 6.2: Create Brightness Sync Automation

Open automations.yaml in File editor and add:
yaml
    - id: sync_kiosk_brightness
      alias: Sync Kiosk Display Brightness
      trigger:
        - platform: state
          entity_id: input_number.kiosk_brightness
      action:
        - service: rest_command.set_display_brightness
          data:
            brightness: "{{ states('input_number.kiosk_brightness') | int }}"

Save, check configuration, and restart Home Assistant.

## Step 6.3: Test Brightness Control

1. In Home Assistant, go to Settings → Devices & Services → Helpers
2. Find "Kiosk Display Brightness"
3. Move the slider - the display brightness should change!

***
# Part 7: First Boot Test

Now everything is configured. Let's test the full system:

## Step 7.1: Final Reboot

On the Pi:

bash
    sudo reboot

## Step 7.2: Expected Behavior

After 30-60 seconds, the Pi should:

1. Boot up
2. Auto-login
3. Start X
4. Launch Chromium in kiosk mode
5. Show your Home Assistant dashboard
6. Display either Roon info (if playing) or weather (if idle)

## Step 7.3: Troubleshooting If It Doesn't Work

If you see just a cursor or blank screen:

Check auto-login:

bash
    cat /etc/systemd/system/getty@tty1.service.d/autologin.conf
    ```

Should contain:
    ```
    [Service]
    ExecStart=
    ExecStart=-/sbin/agetty --autologin pi --noclear %I $TERM

Check .bash_profile:

bash
    cat ~/.bash_profile

Should contain the startx command.

Check .xinitrc:

bash
    cat ~/.xinitrc

Should have the chromium command with correct URL.

***
# Part 8: HomeKit Integration

## Step 8.1: Enable HomeKit Bridge

1. In Home Assistant: Settings → Devices & Services
2. If you don't have HomeKit:

* Click + ADD INTEGRATION
* Search for "HomeKit"
* Follow setup wizard


3. If you already have HomeKit:

* Click CONFIGURE on HomeKit Bridge
* Click SELECT ENTITIES
* Find and check light.kiosk_display
* Click SUBMIT



## Step 8.2: Add to Apple Home

1. Open Home app on iPhone/Mac
2. You should see "Kiosk Display" as a new light
3. Tap it - you'll see a brightness slider
4. Test it - moving the slider should change display brightness!

***
# Part 9: Testing Everything

Test Checklist:

 Pi boots to kiosk dashboard automatically
 Dashboard shows weather when no music playing
 Dashboard shows Roon info when music plays
 Multiple Roon zones display correctly
 Brightness slider in HA changes display brightness
 Brightness slider in Apple Home works
 Display doesn't go to sleep or blank
 API endpoints work: curl http://[PI-IP]:5000/brightness/50

***
# Part 10: Optional Enhancements

Time-Based Brightness Automations
Create automations in automations.yaml:

yaml
    - id: kiosk_morning_brightness
      alias: Kiosk Morning Brightness
      trigger:
        - platform: time
          at: "07:00:00"
      action:
        - service: input_number.set_value
          target:
            entity_id: input_number.kiosk_brightness
          data:
            value: 80
    
    - id: kiosk_evening_brightness
      alias: Kiosk Evening Brightness
      trigger:
        - platform: sun
          event: sunset
      action:
        - service: input_number.set_value
          target:
            entity_id: input_number.kiosk_brightness
          data:
            value: 40
    
    - id: kiosk_night_brightness
      alias: Kiosk Night Brightness
      trigger:
        - platform: time
          at: "23:00:00"
      action:
        - service: input_number.set_value
          target:
            entity_id: input_number.kiosk_brightness
          data:
            value: 10

Turntable Video Integration (Future)

When you have a Zigbee switch for your turntable:

1. Copy video to Pi:

bash
    scp video.mp4 pi@roondisplay.local:/home/pi/turntable.mp4

2. Add conditional card to dashboard YAML (at the top, before other conditionals):

yaml
       - type: conditional
         conditions:
           - entity: switch.turntable
             state: "on"
         card:
           type: iframe
           url: "http://192.168.68.217:5000/turntable"
           aspect_ratio: 100%

The video will show when turntable is on, hiding Roon and weather.

***

Troubleshooting Guide
Issue: Pi boots to cursor, not kiosk
Check:

1.Auto-login configured in raspi-config
2. .bash_profile has startx command
3. .xinitrc has correct chromium command

Fix:
bash
    sudo raspi-config
    # System Options → Boot / Auto Login → Console Autologin

Issue: Kiosk shows login screen
Check: Trusted networks in configuration.yaml
Fix: Add Pi's IP to trusted_networks and restart HA

Issue: Brightness control doesn't work
Test API directly:
bash
    curl http://192.168.68.217:5000/brightness/50

If this works but HA doesn't:

* Check rest_command configuration
* Check automation is enabled
* Check Home Assistant logs

Issue: Display goes blank/sleep
Check screen blanking:
bash
    cat ~/.xinitrc

Should have:
bash
    xset -dpms
    xset s off
    xset s noblank

Issue: Flask API not starting
Check status:
bash
    sudo systemctl status display-api.service

View logs:
bash
    sudo journalctl -u display-api.service -n 50

***

Configuration Files Reference
Complete .bash_profile
bash
    # Auto-start X on tty1
    if [ -z "$DISPLAY" ] && [ "$(tty)" = "/dev/tty1" ]; then
        startx -- -nocursor
    fi

Complete .xinitrc
bash
    #!/bin/sh
    xset -dpms
    xset s off
    xset s noblank
    unclutter &
    exec chromium --disable-gpu --disable-software-rasterizer --kiosk --incognito --force-device-scale-factor=1.5 http://192.168.68.186:8123/kiosk-display/display?kiosk

Useful Commands
Restart Flask API:
bash
    sudo systemctl restart display-api.service

Test brightness:
bash
    curl http://localhost:5000/brightness/50

View Flask logs:
bash
    sudo journalctl -u display-api.service -f

Reboot Pi:
bash
    sudo reboot

Credits & License
This guide is based on practical implementation and community best practices. Feel free to share and adapt for your own projects! Made with help from Claude AI.

Key Technologies:

* Raspberry Pi OS Lite
* Home Assistant
* Roon (via RoonLabs integration)
* Flask (Python web framework)
* Chromium browser

***