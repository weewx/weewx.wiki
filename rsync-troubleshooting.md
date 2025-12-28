## Troubleshooting RSYNC issues

### Problems after upgrading to v5

Some users have experienced issues with the RSYNC uploader after upgrading to v5.   These are generally of the variety of "host key verification failed" or the like.

#### What is happening

WeeWX versions prior to v5 ran as user 'root' and many users successfully set up their systems with the appropriate ssh configuration to enable rsync-over-ssh to work.   However - weewx v5 does not run as root, it runs as either user 'weewx' (for packaged installations) or as the user the 'pip' install was run as (for pip installations).

This means users of the RSYNC handler who have migrated to v5 need to (re)configure their underlying ssh setup so that rsync can work.

#### How to fix it

In short, configure ssh for the user weewx runs, much like you previously set up for user root under v4.

### New users of rsync

<!-- How to configure ssh so that rsync-over-ssh works is outside the scope of this wiki but there are many Internet HOWTOs and guides for how to do so. -->

There are many Internet HOWTOs and guides for setting up passwordless ssh. A detailed walkthrough of how to set up ssh and WeeWX to enable the RSYNC handler is also available in this wiki [(link)](rsync-setup).

The WeeWX RSYNC section in the reference documentation [(link)](https://www.weewx.com/docs/latest/reference/weewx-options/stdreport/#rsync) details how to set up the WeeWX handler once you have the underlying ssh setup working.
