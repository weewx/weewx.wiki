This is a guide to collect solar panel data from a Tigo CCA.

## What does it look like?

<img src="sdr-rpi-recipe/sdr-and-rpi.png" width="200">
<img src="sdr-rpi-recipe/sensors.png" width="200">
<img src="sdr-rpi-recipe/sensor-model-info.png" width="200">

## Recipes

### Install pre-requisites for building taptap
```
```

### Install taptap
```
```

### Install weeWX

When you install weeWX, select `Simulator` when prompted for the station type.  You will change it later to `Tigo` when you run the `weectl station reconfigure` command.
```
# install weeWX
wget -qO - http://weewx.com/keys.html | sudo apt-key add -
wget -qO - http://weewx.com/apt/weewx.list | sudo tee /etc/apt/sources.list.d/weewx.list
sudo apt-get update
sudo apt-get install weewx

# shut down weeWX
sudo systemctl stop weewx

# install weewx-tigo extension and enable the driver
git clone https://github.com/matthewwall/weewx-tigo.git
weectl extension install weewx-tigo
weectl station reconfigure
```

### Configure

### Start weewx

First run weeWX directly to ensure that the data collection is working properly, and that data are getting into the database and reports.  A minute or two after you start it, you should see `LOOP` packets that contain the data from the sensors, associated with database field names as defined in your `sensor_map`.  Every 5 minutes you should see an archive `RECORD` reported.

```
# run weewx directly to verify the data collection (ctrl-c to stop)
weewxd /etc/weewx/weewx.conf
```

After you have verified it is working properly, kill `weewxd`.  Now you can run it as a daemon so that it will continue to run, even after you log out of the raspberry pi.
```
# run weewx as a daemon and forget about it!
sudo systemctl start weewx
```


