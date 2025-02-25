These are things that you should know and do before you post to the [weewx-user group](https://groups.google.com/forum/#!forum/weewx-user).

## What is supported

WeeWX is a free, open-source project created and run entirely by volunteers. We try
to provide support on weewx-user, but it is not guaranteed. You are dependent
on the kindness of strangers, so please be nice to them!

## Do your homework

Chances are your problem has been encountered by someone else. So before you post,
do a search in the [weewx-user group](https://groups.google.com/forum/#!forum/weewx-user).

## Do not just use someone else's posting

If you find another posting that is similar to your problem, it might be OK
to continue that thread. However, if the posting is older than a few months,
or if it is only slightly related to your problem, you should create a new
thread.  Then make a link to the other posting, if it helps clarify the problem.

## Do not cross-post

If you post in weewx-user, do not post the same message in weewx-development.
Cross-posting almost ensures that your request will be ignored.

## Include the log!

There are three important rules to remember when seeking help:

1. Include the log!
2. Include more of the log!
3. Did you include the log?

As it runs, WeeWX sends messages to the system log. If you look at the messages in
the log, you will probably figure out exactly what is causing the problem.  If you
do not understand what is happening in the log messages, someone else probably will.
But without the log, no one can help you.

Too often, we see either nothing from the log, or a tiny sliver of text with no context. 

_**Do not send a screenshot!**_  A screenshot is hard to read, includes only a
couple dozen lines, and cannot be searched nor translated.  _Send only plain
text!_

The wiki article [*How to view the log*](view-logs) explains where to find the log on
your system, how to view it, and how to create a copy that you can post.

## Provide some context

Even if you do not know how to solve a problem, you know a lot more about your system
than anyone else.  Provide this information in your posting and you will reach a
solution much faster.

These are the things you should include:

1. On what platform are you running WeeWX?
   * physical computer
   * virtual machine
   * docker container
   * network storage device (NAS)

2. What is the operating system and operating system version?

3. What is the weather station type?

4. How does WeeWX connect to the weather station?
   * serial
   * USB
   * network

5. Is this a new installation or an upgrade?
   * if new installation, which WeeWX version?
   * if upgrade, what is the old WeeWX version and what are you upgrading too?

6. Which installation method are you using?
   * packaged (deb/apt, rpm/yum, rpm/zypper)
   * pip (WeeWX v5+)
   * setup.py (WeeWX v4 and earlier)

7. Which WeeWX driver are you using?

## If you think you found a bug...

If you think you found a bug, or if something is not working as you think it
should, then report it!  A good report includes:

* what are you trying to do
* what did you expect to see (or happen)
* what did you actually see (or what happened)
* what is the configuration of your system
* what did you change (if anything)

***Example: A bad bug report***
```
I tried to install WeeWX and it doesn't work.  Will somebody help me ?
```

***Example: A better bug report***
```
I'm trying to enable realtime updates to my Belchertown skin and it is 
not updating in realtime.  I keep getting 'waiting for data'.  I am 
running weewx 4.5.1 installed via apt-get and Belchertown 1.3.0 on a 
pi4 under Raspbian. My os version from /etc/os-release is 10.4
```

## The WeeWX debug utility

The debug utility ([`weectl
debug`](https://www.weewx.com/docs/latest/utilities/weectl-debug/)) can output
more detailed information about your system.  You may be asked to run that
utility and follow up to your original problem report with more details.

Note that the utility *tries* to obfuscate usernames/passwords/keys so that
posting your debug does not post private information.  However, you still need
to examine the output to make sure it didn't miss any usernames, passwords,
tokens, or other private information.
