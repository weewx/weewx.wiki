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
cargo install --root /opt/taptap-v0.1.1 --path .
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


