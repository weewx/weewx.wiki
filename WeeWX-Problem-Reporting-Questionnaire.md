## WeeWX problem debugging questionnaire

The intent of this page is to ask some detailed questions to describe your setup well enough for us to try to help you get your system working.

### WeeWX host

What platform does weewx run on ?
* Physical computer
* Virtual machine
* Docker container
* Network Storage Device

What os and version ?

### Weather station and connectivity

What model weather station ?

How does weewx connect to the weather station?
* serial
* USB
* network

If network:
* what is the ip of the weewx host
* what is the ip of the weather station

### WeeWX configuration

What version of weeWX?

Installed how ?
* pip - v5 only
* Packaged (apt/dpkg, yum/rpm)
* setup.py - v4 and earlier only

Which weeWX driver are you using ?

Did you do a new installation or an upgrade of weeWX?
* if an upgrade, what version did you upgrade from ?

### WeeWX configuration file

Please ‘attach’ your weewx.conf file, taking care to obfuscate any usernames, passwords, or network keys