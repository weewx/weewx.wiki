# Meteo-Services Institute Weather and Climateanalyses

https://stations.meteo-services.com 
### It´s completely new relaunch - startet 8. Dec. 2026 . Now local forecast with your station is available hourly up to 72 hours, the 3h up to 10 days.  
Also some RADAR-Data is shown on the station-map. A lot of other improvements you can see. Its free - no charge - just add your station and share your data with us, we share our forecasts and model outputs with you.

More than 30 years of experience in marine-, agrarian- and media- weather forecasting give us the ability to provide you with the most precise and applicable weather service and data base for your weather predictions.

In our independent data processing service center we run and calculate weather forecast models 4-, since Sep 2025 some local models 8- times a day. On base of the actual measurement values with more than 40.000 measurement stations worldwide our optimized numerical weather models (NMMB-EU, ICON-MS-DE, ICON-MS-EU, WRF-Europe, WRF-DE, ETA-EU, ETA-DE, WW3) provide regional and local weather predictions worldwide. 

If  you are planning a trip, a tour, a sailing trip or other activities - detailed weather-forecasts will influence your planning.

Do you want to be sure of your plans so that your equipment and your choice are suitable to the weather?
Meteo-Services provides weather forecasts and all relevant weather-data at a glance – sun, clouds, rain, snow, wind speed, wave forecasts and much more.

Actual more then 9000 (Q1/2025) stations are working / 1000 with our special-build receiver-module based on a raspberry-pi, orange-pi or other small embedded systems receiving weather stations signals like DAVIS Station signals directly. We also built own solar powered stations with GSM and GPS receiving DAVIS Station data building an agriculture network and also a network for sailors here. 
Our LTE /5G SOLAR-powered-systems are now able to measure in every location - you only need some mobile network sending and sharing your data, 

The MeteoServices extension mainly driven with weeWX-software (weewx.com). We created a small meteoservice WEEWX-extension. This extension allows weeWX to send data to the MeteoServices network. 

The service is free. We do not charge you ! We use your weather data for model-control, development and climate-analyses / climate-predictions.  
The extension is available at:
```
* latest update 2025-11-21 - version 3.4 (added leaf - parameters receiving leaf-parameters from soil station . 
* latest update 2024-12-12 - version 3.3 (small fixes with variables ) 
* Minor Update 2022-01-21 - version 3.2 ( fixed variable and made changes for special winter service stations - 
  If you need more information about winter-service stations and partners please fell free and contact us. 
* Update 2021-04-09 - new version 3.1 (new parameters - t005m - Groundtemperature named as Temperature1) 
* works with Python3 
```
[Meteo-Services - Uploader - Extension](https://stations.meteo-services.com/wxupdates/EXTENSION/ ) 

**ex: Winter-Service station: ** Neufahrn-Bauhof -> GERMAN language: [https://stations.meteo-services.com/wetterstation/index.php?station_id=6915](https://stations.meteo-services.com/wetterstation/index.php?station_id=6915)

**[Meteo-Services - Uploader Extension **(python3)](https://stations.meteo-services.com/wxupdates/EXTENSION/)

Obtain an ID by registering a new station:
**REGISTER YOUR STATION HERE**
[https://stations.meteo-services.com/login/](https://stations.meteo-services.com/login/)


Existing stations - LOGIN ( still working on this part - not ready yet )
[https://stations.meteo-services.com/login/login.php](https://stations.meteo-services.com/login/login.php)

--
**HOW TO INSTALL - on WEEWX Versions > 5.1  ** 

// ---   INFO for meteostick-useres and Version 5.2
ATTENTION Version 5.2 update may break your system shortly when using meteostick-driver -> Also fixing the 5.2 problem with our meteostick-driver you need the following file. -> see discussion her and check Tom Keffers answer - this is solving the problem 
https://groups.google.com/g/weewx-user/c/yhh0nAsNJZc/m/72he8hQSBQAJ?utm_medium=email&utm_source=footer
// ---- 

**Install Meteo-Services - -uploader**

Download

`https://stations.meteo-services.com/wxupdates/Downloads/meteoservices-3.3.zip`

Installation raspberry-pi or Linux // orangepi ARMBIAN user root works too. This installation uses the new weectl. (new Version 5.x)

Login on your raspberry / Linux locally or remote . On raspberry try it as Standard-User „pi“.

This install describes a Debian / Armbian based install.

If you´re on a **python3 system **please install package python3-future at first ! 
ex. install for Linux/raspberry systems stretch / buster 

`sudo apt-get update `
`sudo apt-get install python3-future`

1. Fetch the Uploader ( using Terminal Window )

`wget https://stations.meteo-services.com/wxupdates/Downloads/meteoservices-3.4.zip`

2. Install the update

`sudo weectl extension install meteoservices-3.3.zip`

3. extend weewx.conf

Add here -> [StdRESTful] weewx.conf …

`sudo nano /etc/weewx/weewx.conf`

Find [StdRESTful] and add your station ID    replace xxxxxxxxxx with the stationid send by E-mail

`[[METEOSERVICES]]`
`stationid = xxxxxxxxxx`
`password = 14991234912`

SAVE with CTRL-X

4. Restart weewx ( Sometimes you have to restart twice )

`sudo systemctl stop weewx.service`
`sudo systemctl start weewx.service`

or do it with one command
`sudo systemctl restart weewx.service`

----
* Changelog - Milestones

* <Station-Report> 
* We are able to provide a individual Station-Report - Existing stations are still connected. Every new station will automatically connected to a special local Station-Report. 

* Example Station-Report with LIVE WEATHER and LIVE_Prediction 

* STATION: Neufahrn / Freising - near Munich Airport (Germany/Bavaria)  German and English Bulletin is available 
* https://stations.meteo-services.com/wetterstation/index.php?station_id=1   

* Dec/2026 - completely new from scratch - MeteoServices Relaunch 08.12.2026 
* Nov/2025 - new meteoservices extension supporting leaf-parameters 
* Feb/2025 - more then 9000 stations registered
* Dec/2024 - small fixes with variables , optimized some code
* Jan/2022 - operative winter-service stations with road predictions, based on customized DAVIS stations and own sensors
* Nov/2021 - special stations - winter services with road predictions
* Apr/2021 - new parameter ExtraTemp1 uses as t005m - groundtemperature / fixed Display issue with rain rate 
* Mar/2021 - improving WebApp - new Template and JS
* Feb/2021 - complete new graphics in stations-report - now all dynamic with js
* Jan/2021 - adding new interactive graphics showing the measured values 
* Dec/2020 - adding new DB-Params for future use ... soil-params ... (air quality beta)
* Nov/2020 - preparing Grasland with new interactive graphic
* Oct/2020 - improving Archive
* Sep/2020 - Archive - Functions new setup
* Aug/2020 - Python3 - installer available with some bugfixes and additional params
* Jul/2020 - all graphs switch to jpgraph-Library
* Jun/2020 - building WebApp - responsive ready design
* May/2020 - making stations site - responsive Layout
* Apr/2020 - Adding Huglin-Index 
* Mar/2020 - adding corn-Index / (German: Maisreifeindex / Wäremsummen für Mais) 
* Feb/2020 - improving text forecasts - adding "fog-recognition with local measured data" (test)
* Jan/2020 - abdingt GTS - GraslandTemperature Vegetation Start /agriculture) / (German: Grünlandtemperaturindex) 
* Dec/2019 - adding local text forecast (German-region) responding to local measured values and local models
* Oct/2019 - adding switches metric / US  mm/inch etc.
* May/2019 - adding station measurements to WRF-Europe in testmode
* Jan/2019 - adding first local forecasts 
* Dez/2018 - connect first data to local model forecasts / first Test with ETA
* Sep/2018 - adding warnings
* Jun/2018 - Version 1 - special station-report
* Feb/2018 - some DB improvements - faster reading
* Jan/2018 - adding Synop 
* Oct/2017 - adding Metar
* Jun/2017 - first setup with own stations (10) experimental network for agriculture in Bavaria
* Jun/2016 - first tests with 1 station - development of drivers

