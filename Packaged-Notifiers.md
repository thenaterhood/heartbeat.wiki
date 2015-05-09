Basics
=============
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