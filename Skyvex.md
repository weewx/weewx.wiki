The Skyvex extension uploads archive records to [Skyvex](https://skyvex.org), a free platform for personal weather stations. It can run in parallel with the Wunderground uploader.

Source: https://github.com/MichaelStrommer-dreiS/weewx-skyvex

## Installation

1. Install the extension:

       weectl extension install https://github.com/MichaelStrommer-dreiS/weewx-skyvex/archive/refs/heads/main.zip

2. Enter the station ID and password of your Skyvex station in `weewx.conf`:

       [StdRESTful]
           [[Skyvex]]
               enable = true
               station = YOUR_STATION_ID
               password = YOUR_STATION_PASSWORD

3. Restart WeeWX:

       sudo systemctl restart weewx

4. Check the log after the next archive interval:

       sudo journalctl -u weewx | grep -i skyvex

   or, on systems logging to syslog:

       grep -i skyvex /var/log/syslog

## Alternative: built-in Wunderground uploader

If you do not upload to Wunderground, you can use the built-in uploader instead of the extension:

    [StdRESTful]
        [[Wunderground]]
            enable = true
            station = YOUR_STATION_ID
            password = YOUR_STATION_PASSWORD
            server_url = https://api.skyvex.org/weatherstation/updateweatherstation.php
            rapidfire = false

More: https://skyvex.org/setup-guide#weewx