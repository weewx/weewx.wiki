# MQTT Advanced Topics

This wiki page covers advanced topics in MQTT that arise as problems during at least some weewx MQTT configuration.   It is not a general HOWTO, and is not intended to be the first thing anyone reads.   Rather, it contains discussion of the harder points of MQTT usage, which are typically necessary to get right to have a fully satisfactory setup, and which are not well covered elsewhere.

It attempts to be a general discussion, avoiding how to configure any particular service or extension.
It attempts to be almost entirely accurate without being too pedantic.  It is opinionated, so far written mostly by gdt.

Broadly, people use MQTT with weewx for:
  - ingesting data into weewx
  - publishing data from weewx to other systems (e.g. to Home Assistant, via one of several publishing extensions)
  - publishing data for live viewing by web pages (e.g. Belchertown Skin)

This page focuses, for now, more on weewx as a publisher.

This page should be read after gaining a general understanding of MQTT, after reading the
documentation for whatever MQTT weewx extension you are using, and
after reading the documentation for the other software you are using
as a publisher or scubscriber.  Probably, skimming this page will orient
the reader to the existence of difficult questions, and after
attempting setup, rereading may be helpful.

# Concept of Operations

Consider someone with weewx and Home Assistant.  They would like their
outside temperature to also appear in Home Assistant.  Ignoring
software details, one approach (there are multiple approaches and many
choices within each -- this is an example) might be:

  - Assume/Ensure that there is an MQTT broker set up, with users,
    authentication, permissions, etc.
  - At every archive interval, weewx publishes a message with the
    temperature as a number in Celsius to the topic
    `weather/outTemp_C`.  Assume this is every 5 minutes.
  - In Home Assistant, configure an MQTT sensor
    `sensor.outside_temperature` that reads from the MQTT topic
    `weather/outTemp_C`, has units of degrees C, state class
    `measurement`, device class `temperature`, and `expire_after` set
    to 330s, so that it becomes `unavailable` if weewx does not post
    an update at the expected interval.  Set `force_update` to true so
    that each temperature report is saved to the database, even if it
    is the same as the previous.
	
Then, there's an HA entity which can be displayed in dashboards,
graphed, used in automations, etc.

This sketch left out a lot; it intentionally does not duplicate the
documentation for various extensions, an MQTT broker, or Home
Assistant.  It does not cover other situations, like use with the
Belchertown skin.

# Protocol Basics

MQTT is a protocol that allows publishing "payloads" to "topics", and
subscribing to topics.  More or less, payloads are strings of bytes --
MQTT places few constraints on them.  Topics look like Unix filesystem
paths without the leading /.  I have no idea if spaces and other
characters that are irregular in file names work, and my advice is
don't.

This means that while MQTT allows publishing and receiving data
organize by topic, MQTT is not a higher-level data transfer protocol.
It does not backfill databases.  It does not tell you when the data it
sends times out.  It does not specify what that data means.

When people use MQTT, they are, whether they know it or not, defining
a data protocol on top of MQTT.  That protocol should be thought
about, rather than pretending it does not exist.

A consequence of "data protocol using MQTT" is that one can't talk of
"the right way to publish data to MQTT" in a vacuum.  Without an
agreement between publisher and subscriber, it doesn't work.

# Specific Elephants

When one publishes data, the question is to where, and why?

## Home Assistant

The usual destination in the large system class is Home Assistant.
Weewx's mission is to integrate all weather data for a specific
location -- usually involving a "weather station" and sometimes
involving auxiliary sensors (air quality, BME280 to replace console
data not received, etc.).  Home Assistant's mission is to aggregate
all data about a home, which includes weather, but also many other
kinds of sensors.  It aggregates control over actuators (e.g. turning
lights on and off), allows automatic behaviors based on rules, stores
data in a database, and has a nice UI to get at current and historical
data.

The standard approach to get weather data into Home Assistant is to
use weewx to manage a weather station and then to send MQTT.

## Belchertown Skin

Many people use the Belchertown Skin, which transmits data from weewx
via MQTT to web browsers for live updates.

Here, the protocol is defined by what the skin code in the browser
expects, and is organized around browser pages getting rapid updates
while connected.  There is not so much emphasis on long-term stable
transmission.

# Protocol Choices

## Availability Topics and LWT

It is standard practice for publishers to publish a value like
"online" to a topic like status/publisher1/online when they start, and
to ask the MQTT broker via a mechanism "last will and testament (LWT)"
to publish a value "offline" if the publisher disconnects.

Receivers often want to know if the data is valid.  Home Assistant
supports "availability topics", where a configured entity is
considered unavailable if the value of the availability topic is
"offline".  This can result in faster transition to unavailable if
e.g. the broker's ack to the publisher gets a network error and the
connection is shut down, or the broker doesn't get a keepalive that is
supposed to come once a minute.

## Retain

MQTT has a flag one can set when publishing: "retain".  If set, this
instructs the broker to remember the topic/payload pair (displacing
any previous record).  When a client connects to the broker and
registers a subscription that covers that topic, it is sent an update,
as if it had just been published.  This is good because the client
gets the data and bad because the client gets old data.  One can't
decide if this is a good idea overall without understanding the data,
the plan for sending it, and the value/consequences of old data.

### Home Assistant

In thinking about retain, consider that the sender (weewx), the
broker, and the receiver (Home Assistant) may all crash and restart,
might be down for extended periods, and that the network between
weewx-broker and broker-HA might be down.

For data that is a measurement of a value in time, such as outside
temperature every 5 minutes, retain should not be sent.  If weewx
stops or goes offline (e.g. during a lengthy power failure), if Home
Assistant (lets say in the cloud, with the broker) restarts, then it
will get a "temperature is X" message.  But that's wrong; it's from
yesterday.  The real situation is "we don't have recent temperature
data".  Home Assistant has a general mechanism for not knowing data;
the value is "unavailable".  Setting an entity to an old value is
semantically incorrect and generally unhelpful.

For data that is a long-term state that is expected to change rarely,
retain is useful.  The standard and best example is an "online" topic,
where a client posts payload "online" when it starts, might send
"offline" when it shuts down, and has the broker send "offline" via a
LWT when it disconnect.  For this data, retain=true is helpful and the
standard approach.

When deciding, ask "If I got a message that the value of X is Y, and
it might have been a message sent hours ago, am I OK with just
accepting it, or do I view it as stale?"

### Belchertown Skin

\todo Understand and write.

## Expiration

Expiration is a receiver-side concept, not an MQTT protocol concept.

Expiration does not play well with using retain.

### Home Assistant

Home Assistant has a facility when configuring entities from MQTT
subscriptions `expire_after`.  The point is that when the plan is to
report temperature every 5 minutes, if there as been no report for 16
minutes, then we really don't know the temperature any more and the
value should change to "unavailable".  One can of course argue about
5m10s, vs 16m, vs 61m; that's a tradeoff of accepting stale data to
avoid declaring the sender down when it was a glitch.

Personally, for data every 5m, I declare it stale at 5m30s, and alert
at 6m after that.  Thus, there is a record but no alert for one missed
update, and an alert for two missed updates.

In order to use `expire_after`, one needs to have a plan of the max
interval between updates in normal operations.  This interacts with
schemes to avoid duplicative updates.

### Belchertown

Probably expiration is a good idea, to show the user that the
connection has failed, but perhaps it's a green/yellow/red status and
there's no practice of withdrawing the data.

## Single value topics vs json

Most MQTT publishers can either publish individual data items to their
own topics, or can publish a json dictionary with multiple items to an
aggregate topic, often ending in "loop".

When publishing json, it is important to understand how the receiver
processes dictionaries.  Some, like Home Assistant, might treat the
arrival of a message on the topic reserved for the dictionary as a
complete representation.  If some dictionary key is missing, it's as
if that sensor is offline/unavailable.  Others might split the
dictionary and treat the message as having the same semantics as posts
to individual topics.

When publishing json to a receiver that sees a missing key as
unavailable data, it is important that each data item be either always
included or never included, for publishes to a given topic.  There are
three possible strategies for such receivers:

  - Don't use json topics.

  - Only group items that are updated together in a json topic.  For
    publishing archive records, this is natural as everything is
    updated together by definition.
	
  - Keep the last value of each item, and form a dictionary with some
    new and some slightly old data each time.  Figure out how to have
    timeouts for the kept data, so there is no representation of very
    old data as current.  One might consider up to 30s old as OK.

For receivers with "as if individual topics" semantics, partial
dictionaries are fine.  The point is that one should understand the
rules for the intended receiver.

## Configuration Topics

Home Assistant supports publishing entity configuring in MQTT, so the
the information about how MQTT data is ingested can  live with the
publisher.  This is semantically equivalent to putting Home Assistant
config file fragments into MQTT, but it's json instead of yaml.

Home Assistant does not (currently) cache configuration, so it needs
to read it on boot.

This section should be reviewed and revised, but a plan is:
  - Do not use retain on configuration.
  - Perhaps, send configuration every 24h, just for good measure, as a
    fallback for things not going right -- but this should not be necessary.
  - Publishers subscribe to an HA online topic, and transmit
    configuration when that goes from offline to online.
	
The point of the third step is that HA rapidly gets configuration with
booting.

The alternative plan of publishing config with retain mostly works, but if
one decommissions a published entity, one needs to reboot the broker
and possibly clear retained data stored on disk, if the broker does
that.

There is an assumption that if one changes the configuration of what
is being published, weewx must be restarted.  That's probably true
already.  If weewx had a "reload config without restarting", that
would have to be hooked to trigger a new configuration publish if
there are any changes.

# Future Issues

## Timestamps, database writes, expiration and retain

One can include a timestamp with data.  If publishing json, that's
probably wise.  Home Assistant could be configured to backdate such
data on receipt, not making duplicate db entries, recording the data
at the timestamp so there's no wrong data, and expiring based on time
since validity.  Then one could use retain more safely.  However, all
of this is theoretical.

# Recommendations

## Home Assistant

For Home Assistant, configure Home Assistant:
  - Publish an online topic, with a LWT to set it offline.

For Home Assistant, configure weewx:
  - Use an online topic with a LWT to set it to offline, using retain.
  - Do not use retain with data topics.
  - Do not use json topics unless for any topic, every published
    dictionary has the same set of keys (unless a sensor is truly
    offline).
  - Send configuration data without retain at weewx start.
  - Have weewx subscribe to Home Assistant's online topic, and on a
    transition to online, resend the configuration data.

## Belchertown Skin

For Belchertown, probably similar to Home Assistant, but because of
the need for web pages to get recent data immediately on loading,
retain might be wanted.  The point is that the page, immediately on
rendering, would subscribe, get the old data, and display it before
the next update happens.  Normally, the data would be 10s old, and the
data that would have been displayed had the page connected 10s earlier

It would be nice to have a method to retain, but only for 30s.  MQTT
doesn't have that option.
