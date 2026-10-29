# Welcome to the WeeWX wiki!

This is the place to go for information about the many extensions available for WeeWX, as well as random "how to" tips.  For information on how to download, install, and configure WeeWX, see the [documentation](http://www.weewx.com/docs/) at the [WeeWX website](http://www.weewx.com/).

Edit this page as you see fit; this wiki uses [Markdown](https://help.github.com/articles/github-flavored-markdown/) syntax, not HTML.  To add a new page, reference it within brackets, e.g.: [SamplePage].

## General

* [Answers to frequently asked questions (FAQ)](WeeWX-Frequently-Asked-Questions)
* [Posting to weewx-user](Help!-Posting-to-weewx-user)
* [How to view and capture the log](view-logs)
* [Informationen auf Deutsch](https://www.woellsdorf-wetter.de/software/weewx.html)
* [WeeWX Overview](WeeWX-overview)

## Basic principles

* [What you should know about paths](Understanding-paths)
* [What you should know about permissions](Understanding-permissions)
* [What is the difference between `barometer`, `pressure`, and `altimeter`?](Barometer,-pressure,-and-altimeter)
* [What is `wind gust` and how is it different from `maximum wind speed`?](windgust)
* [Wind chill and heat indexes](Wind-chill-and-heat-index)
* [What is the difference between `irradiance` and `illuminance`?](Watts-and-lux) (Watts/m&sup2; vs lux)
* [Strategies for getting data into WeeWX](intake-strategies)
* [Strategies for publishing dashboards](dashboards)

## Hardware recommendations

* [On what hardware do you run WeeWX?](hardware)
* [Comparison of weather station hardware](http://weewx.com/hwcmp.html)
* [What weather station should I buy?](https://www.wxforum.net/index.php?board=71.0) (wxforum)
* [Fine Offset (FOSHK) stations](https://www.wxforum.net/index.php?topic=40730.0) including Ecowitt, Froggit, Ambient (wxforum)
* [Switched USB hubs](usb-hubs)

## Guides (How to ...)

### WeeWX configuration and installation

* [Change from one driver to another](Change-driver)
* [Run multiple instances of WeeWX on one computer](weewx-multi)
* [Migrating `setup.py` installs to Version 5](v5-upgrade)
* [Colorize the UV index](Colored%20UV%20index)
* [Pip install strategies](pip-install-strategies)

### Operating system configuration

* [Time services](Time-services)
* [How to customize logging](logging) (separate log files, standalone logging, remote logging)
* [Use logwatch to report WeeWX log messages](logwatch)
* [Reduce the number of writes for SD cards or SSDs](Minimize-writes-on-SD-cards)
* [Configure a web server (Apache, NGINX or lighttpd)](Configure-a-web-server-(Apache,-NGINX-or-lighttpd))
* [Distinguish between USB devices using `udev` rules](udevrules)
* [Run WeeWX in Docker](docker)
* [Configure WeeWX to run under systemd](systemd)
* [Set up the RSYNC uploader](rsync-setup)

### Data management

* [SQLite vs MySQL](SQLite-vs-MySQL)
* [Clean up old 'bad' data](Cleaning-up-old-bad-data)
* [Switching to the new, extended schema `wview_extended`](Switching-to-the-new-wview_extended-schema)
* [Transfer from MySQL to sqlite](Transfer%20from%20MySQL%20to%20sqlite/)
* [Transfer from sqlite to MySQL](Transfer%20from%20sqlite%20to%20MySQL)
* [SQLBackup, an optional SLE to perform database backups](https://github.com/glennmckechnie/weewx-sqlbackup/wiki/SQLBackup-README)
* [Using the RSYNC skin as a backup solution](Using-the-RSYNC-skin-as-a-backup-solution)
* [Data Consolidation - changing sampling interval](Data-Consolidation---changing-sampling-interval)
* [Importing data from Weatherlink](Importing-data-from-Weatherlink)
* [Migrating from wview](Moving-the-wview-database)

### Publishing and Subscribing

* [MQTT Howto](MQTT-Howto)
* [MQTT Advanced Topics](MQTT-Advanced-Topics)

### Troubleshooting

* [Troubleshooting Davis stations](Troubleshooting-the-Davis-Vantage-station)
* [Deal with FineOffset USB lockup](FineOffset-USB-lockup)
* [Troubleshooting pip installs](pip-troubleshooting)
* [Troubleshooting rsync configuration](rsync-troubleshooting)
* [Troubleshooting weewx v5 performance issues](v5-performance-troubleshooting)
* [Permission denied when writing web pages](web-permission-troubleshooting)

### Hardware

* [Use one-wire sensors with WeeWX](Onewire-sensors)
* [Get data from an Observer/WeatherSleuth/WeatherRanger](observer)
* [Get your Aercus WeatherSleuth (Observer) working with WeeWX](weathersleuth)
* [Run WeeWX on a Raspberry Pi](Raspberry-Pi)
* [Run WeeWX on a Raspberry Pi with a read-only file system : RorPi](https://github.com/glennmckechnie/rorpi-raspberrypi/wiki/Rorpi-Home)
* [Raspberry Pi weather station with i2C sensors](Raspberry-Pi-weather-station-with-i2C-sensors)
* [Get data from an Acurite bridge (smartHUB or aculink)](acuritebridge)
* [Run WeeWX on OpenWRT](weewx-on-openwrt)
* [Run WeeWX on OpenWRT on a travel router MT300N with Fine Offset WH1080](openwrt)
* [hostapd WiFi setup for Interceptor driver](hostapd-WiFi-setup-for-Interceptor-driver)
* [Diagnose hardware USB issues](usb-issues)
* [Use SDR on a Raspberry Pi with Acurite sensors](sdr-rpi-recipe)
* [Get data from ecowitt GW1000](gw1000-recipe)
* [Collect data from wifi sensors](https://hackaday.io/project/101680-solar-powered-wifi-temperature-sensor-for-weewx)
* [Get data from Acurite Atlas on a RPi](https://github.com/ChrisM510/AtlasWeeWX/wiki/Acurite-Atlas-on-WeeWX-RTL-SDR-RTL_433-RPi-(Page-1))
* [Building a Pi based PWS](https://github.com/David-Enst/WeeWX-BCRobotics)
* [Measure water/snow level using Maxbotix ultrasonic sensor](maxbotix-recipe)
* [Get data from Davis Envoy8x](Envoy8x)

## Extensions

See the [Extensions](Extensions) wiki page for a very large number of extensions to weewxs.  By definition, extensions are maintained outside of the weewx source tree, and intended to work in concert with weewx.

Extensions serve a variety of purposes (described more fully on the Extensions page), some of which are:
  - drivers to use weather stations as primary sources
  - data services to get additional data, from sensors or the cloud
  - uploaders to send data elsewhere
  - skins to present data on web pages

## Software for Use with weewx

See the [Software for Use with weewx](use-with) wiki page for software intended to be used with weewx, that is not a weewx extension.

## Development notes

Technical information about WeeWX development and testing.

* [Accumulators](Accumulators)
* [Benchmarks of file and image generation](Benchmarks-of-file-and-image-generation)
* [Character encodings](Character-encodings)
* [Development and testing infrastructure](devtest-infrastructure)
* [Recipes for packaging and releasing](https://raw.githubusercontent.com/weewx/weewx/development/PACKAGING.txt)
* [Implement a multi-threaded service](multi-threaded-service)
* [Proposal for logging (V4 or later)](WeeWX-v4-and-logging)
* [Proposal for user-defined types (xtypes)](xtypes)
* [Registry](registry)
* [Storing text in the database](Storing-text-in-the-database)
* [Supporting Python 3](Python-3-strategy)
* [Tags for series (V4.5 or later)](Tags-for-series)
* [Notes on testing](Testing)
* [v5 design notes](Version-5)
* [WeeWX driver development tips](Weewx-Driver-Development-Tips)
