Basics
=============
Heartbeat is a plugin-based system. Plugins developed for Heartbeat do not need to be part of the Heartbeat package. Heartbeat itself provides a small collection of premade plugins based around server monitoring and
notification needs.

Plugins can be enabled individually in the main Heartbeat configuration file.

# Packaged Plugins (v2.8.0 and newer)
* `heartbeat.pluggable.pushbullet.NotePush`: Pushes information as a PushBullet note, to one or more accounts.
* `heartbeat.pluggable.dweetio.Dweet`: Sends a public dweet
* `heartbeat.pluggable.blinkstick.Color`: Changes the color of a BlinkStick module based on warnings.
* `heartbeat.pluggable.dyndns.UrlPull`: Pulls a configurable URL when the WAN IP address changes.
* `heartbeat.pluggable.histamine.Sender`: Sends a Heartbeat event to the network and allows other Heartbeat servers to receive it.
* `heartbeat.pluggable.disks.SMARTMonitor`: Runs a SMART check on a configurable list of drives and sends a warning event if one reports back with problems (requires smartctl)
* `heartbeat.pluggable.heartbeat.Monitor`: (deprecated) Listens for Heartbeats produced by Heartbeat on the network and sends an event if a new one appears or a known one vanishes.
* `heartbeat.pluggable.histamine.Listener`: Listens for Heartbeat events sent over the network by the histamine.Sender plugin and forwards them through the local instance.
* `heartbeat.pluggable.network.WANIp`: Monitors the WAN IP address and sends an event when it changes.
* `heartbeat.pluggable.network.LANIp`: Monitors the LAN IP address and sends an event when it changes.
* `heartbeat.pluggable.heartbeat.Heartbeat`: (deprecated) Network heartbeat broadcasting service (formerly a dedicated option). Does not support security.
* `heartbeat.pluggable.heartbeat.Pulse`: Network heartbeat broadcast. __NOT__ compatible with the legacy heartbeat plugin. Supports encryption and other nice things, but depends on histamine's sender being enabled.
* `heartbeat.pluggable.heartbeat.PulseMonitor`: Network heartbeat (Pulse-specific) monitoring service. __NOT__ compatible with the legacy heartbeat plugin. Supports encryption and other nice things, but depends on histamine's listener being enabled.
* `heartbeat.pluggable.systemd.Service`: Periodic checking if a systemd service is running or has stopped.

_Note: Many of these plugins require configuration. Example configurations are commented out in the appropriate config files. If more information is needed, details are also provided in plugin source code._

# Heartbeat v2.5.2 and older (deprecated versions)
Heartbeat will push Events to notifiers as they happen. They extend from the same interface, and are instantiated when heartbeat starts up. They can be stateful as they will not be destroyed between accepting events (they will not persist between sessions, unless they are built specifically to do so).

Provided Notifiers
==============

PushBullet (pushbullet.pushbullet)
--------------
Settings should be in the section heartbeat.notifiers.pushbullet (versions below 2.4.0) or in /etc/heartbeat/notifying.conf in the section "pushbullet" (versions 2.4.0 and up). The module currently only expects a list of API keys for the service. The full import path of this module is heartbeat.notifications.pushbullet.pushbullet.

    pushbullet:
        api_keys:
            - api key 1
            - api key 2

In addition to the configuration option, this requires the python package for pushbullet to be installed, which can usually be done with pip (pip install pushbullet.py).

Blinkstick (blinkstickled.BlinkStickColor)
--------------

Settings should be in the section heartbeat.notifiers.blinkstick (versions below 2.4.0) or in /etc/heartbeat/notifying.conf section "blinkstick" (versions 2.4.0 and up). The module expects a blinkstick serial number and the colors (in hex) to use for different types of alerts. The colors are in hex, and must have an octothorpe (#) at the front of them which means they must be quoted. The full import path of this module is heartbeat.notifications.blinkstick.BlinkStickColor.

    heartbeat.notifiers.blinkstick:
        serial: serial number of the blinkstick to poke
        warning_color: the hex color to use for warnings
        okay_color: the hex color to use for all-clear.

In addition to the configuration, this requires the blinkstick python package to be installed, which can be installed via pip.

Histamine (histamine.Histamine)
---------------
Histamine is a heartbeat module that will accept Events, serialize them, and pass them over the network. They can be received by anything configured to find and accept the broadcasts. The use for this is to run a centralized server for handling events which will dispatch notifications for each event received. This can be useful in order to avoid repeatedly configuring a notifier such as say, PushBullet on individual machines. The full import path of this module is heartbeat.notifications.histamine.Histamine.

It requires no special configuration, but will observe the destination settings if a monitoring server is configured.

Dweet.io (dweetio.dweet)
---------------
Dweet.io is, to use their words "twitter for devices". This module creates a dweet for each event for each device. The dweets can be pulled on dweet using the device name [wan ip address].[hostname]. This module creates **public** dweets so don't use it for anything requiring security. The full import path of this module is heartbeat.notifications.dweetio.dweet.

It requires no special configuration.

Standard out (stdout.PrintOutput)
---------------
_Deprecated: Python's logging utilities will print verbose information, including events, to stdout._

This is primarily for debugging. It prints the event to standard out in the terminal. It requires no special configuration. 