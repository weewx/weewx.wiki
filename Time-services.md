It is not possible to create a dependable data logging system without an accurate source of time. There are two parts of the problem:

1. An onboard "real time clock" (RTC)
2. A service that synchronizes the clock with a definitive time source on the internet.

This note is about the second part of that problem: using a time service. There are two common alternatives:

1. [`ntp`](http://www.ntp.org/), the longstanding standard approach to time syncrhonization, and widely portable;
2. [`systemd-timesyncd`](https://wiki.archlinux.org/index.php/systemd-timesyncd), a light weight, client-only, alternative.  This is generally available on GNU/Linux systems that use systemd.

*You should usually enable one or the other, but not both.*

# General

Time synchronization is not specific to weewx.  Consult your operating system's documentation.

**If your computer does not have hardware that causes it to know the time when it is powered on (RTC), then you should arrange to not start weewx until the system has the correct time.**

# GNU/Linux systems with systemd

## `ntp`

To see if your system is already running `ntp` use

    systemctl status ntp

On Debian systems, it can be easily installed using `apt`:

    sudo apt install ntp

Note that systemd may not reliably detect time synchronisation if `ntp` is installed so you may need to consider [issue #946](https://github.com/weewx/weewx/issues/946)

## `systemd-timesyncd`
This is an alternative, available on operating systems using systemd. It has the advantage of being smaller and simpler. To see if you are already running `systemd-timesyncd`:

    systemctl status systemd-timesyncd

If not, it can be installed using `apt`:

    sudo apt install systemd-timesyncd

To see its status:

    timedatectl status

To enable it:

    sudo timedatectl set-ntp true

## What if I try to run both ?

One nuance on most Debian-based systems is that NTP will be used if it is installed and enabled even 'if' you have systemd time services also enabled, but in general you should disable the systemd time service if you want to use the standalone NTP daemon.
