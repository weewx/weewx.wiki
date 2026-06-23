# Collect per-panel data from Tigo TS4 optimizers

This is a guide to collect per-panel solar data using Tigo hardware.  

## How it works

A TS4 optimizer attached to each panel monitors and controls voltage, current, and other panel characteristics.  Each optimizer sends data wirelessly to a Tigo Access Point (TAP).  The TAP sends data to the Cloud Connect Advanced (CCA) via an RS485 wired connection.  The CCA then sends data to the Tigo cloud services via Wifi or Ethernet connection.

This configuration requires the following:
* A physical tap between the Tigo Access Point and the Cloud Connect Advanced.  The tap can be a USB-RS485 adapter, or a TCP/IP-RS485 transceiver.
* The `taptap` software that decodes the communications between TAP and CCA.

The `weewx-tigo` driver uses `taptap` to decode data, then maps the data into the database fields and structures used by weeWX, where they can be displayed, uploaded, and handled like any other data within weeWX.

The `taptap` [protocols](https://github.com/willglynn/taptap/blob/main/docs/protocol.md) page has more detail about the data pathways.

## What does it look like?

<table>
<tr>
<td>
<img src="tigo-recipe/tigo-ts4ao.png" width="200"><br/>TS4-A-O
</td>
<td>
<img src="tigo-recipe/tigo-tap.png" width="200"><br/>TAP
</td>
<td>
<img src="tigo-recipe/tigo-cca.png" width="200"><br/>CCA
</td>
</tr>
</table>

This is the wiring diagram from `taptap`:
```
┌─────────────────────────────────────┐      ┌────────────────────────────┐
│                 CCA                 │      │            TAP             │
│                                     │      │                            │
│ AUX  RS485-1  GATEWAY  RS485-2 POWER│      │                    ┌~┐     │
│┌─┬─┐ ┌─┬─┬─┐ ┌─┬─┬─┬─┐ ┌─┬─┬─┐ ┌─┬─┐│      │   ┌─┬─┬─┬─┐   ┌─┬─┬│┬│┐    │
││/│_│ │-│B│A│ │-│+│B│A│ │-│B│A│ │-│+││      │   │-│+│B│A│   │-│+│B│A│    │
│└─┴─┘ └─┴─┴─┘ └│┴│┴│┴│┘ └─┴─┴─┘ └─┴─┘│      │   └│┴│┴│┴│┘   └─┴─┴─┴─┘    │
└───────────────│─│─│─│───────────────┘      └────│─│─│─│─────────────────┘
                │ │ │ │                           │ │ │ │
                │ │ │ ┃───────────────────────────│─│─│─┘
                │ │ ┃─┃───────────────────────────│─│─┘
                │ └─┃─┃───────────────────────────│─┘
                ┃───┃─┃───────────────────────────┘
                ┗━┓ ┃ ┃
              ┌───┃─┃─┃───┐
              │  ┌┃┬┃┬┃┐  │
              │  │-│B│A│  │
              │  └─┴─┴─┘  │
              │  Monitor  │
              └───────────┘
```

## Recipes

### Install taptap

First install `rust`.  The following command will install `rust` in your home directory, and does not require administrative privileges.
```
curl https://sh.rustup.rs -sSf | sh
```

The `taptap` tool needs the `udev` development libraries.
```
sudo apt install libudev-dev
```

Then download and install `taptap`
```
git clone https://github.com/willglynn/taptap
cd taptap
cargo install --root /opt/taptap --path .
```

Verify that `taptap` works
```
/opt/taptap/bin/taptap list-serial-ports
```

Collect data by specifying the serial port listed in the previous command:
```
/opt/taptap/bin/taptap observe --serial /dev/ttyUSB0
```
This should result in JSON-formatted data:
```
{"gateway":{"id":4610},"node":{"id":37},"timestamp":"2025-10-08T10:38:01.942422696-04:00","voltage_in":31.7,"voltage_out":31.4,"current":0.645,"dc_dc_duty_cycle":1.0,"temperature":15.3,"rssi":126}
```

### Install weeWX

Do a standard weeWX installation.  The recipe here is for a Debian-based operating system, but other installation methods such as `rpm` and `pip` work the same.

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

The driver supports up to 50 solar panels.  If you have more than 50 panels connected to the TIGO, modify MAX_PANELS in tigo.py before the database is created, which happens the first time you run weewx with the tigo schema.

Each solar panel is identified by a combination of gateway and node IDs.  These
must be mapped to the generic field names of p1, p2, p3, ... in the database.
The panel_map section of the configuration file defines this mapping.

To find the identifiers, run the driver directly with the list-identifiers action:
```
tigo.py --action list-identifiers
```
Using the resulting list, create the panel_map section in the TIGO section of
the weewx configuration file.

For example,
```
PYTHONPATH=$WEEWX_BINDIR python3 $WEEWX_USRDIR/tigo.py --action list-identifiers
listening for 30 seconds
found 3 unique identifiers
  4609.10
  4609.11
  4609.12
```
In the weeWX configuration file this becomes:
```
[TIGO]
  driver = user.tigo
  [[panel_map]]
    p1 = 4609.10
    p2 = 4609.11
    p3 = 4609.12
```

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


