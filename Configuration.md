Basics
==============
Heartbeat's configuration file can be located at /etc/heartbeat.yml. This is a yaml file, so be sure to follow the appropriate syntax.

The basic options will be installed with the file. These are:

* secret_key: This is an identifying string so that heartbeat can identify heartbeats and notifications broadcasted over the network. This is not "secret" so don't use anything too private. All devices that should be able to see each other need to use the same secret key value. Multiple heartbeats can coexist on the same network by using different secret keys.

* port: The network port heartbeat should use. Similar to the secret key, all devices that should be able to see each other need to use the same port. This setting applies only to heartbeats, histamine notifications are not currently configurable.

* cache_dir: This can be set to /dev/null if you choose. This is the location that heartbeat should use to cache known heartbeats on disk so the application can persist them between sessions. The location must exist and be accessible to heartbeat (running as root). It is recommended that this be set to a usable location particularly if multiple heartbeats are to be monitored, otherwise there will be a flood of "New Heartbeat" notifications each time heartbeat is started.

* notifiers: A list of notification/event handlers for heartbeat to pass events to, such as finding or losing a heartbeat. Notifiers are stored in <python packages>/heartbeat/notifications. The path is automatically prepended to all the configured notifiers.

* monitors: A list of system monitors that will report back to heartbeat. These will generate events which heartbeat will pass to the configured notifiers. Monitors are stored in <python packages>/heartbeat/monitoring. The import path is automatically prepended to the configured monitors before importing them.

* enable_heartbeat: Whether or not the device should broadcast its own heartbeat (it will ignore its own heartbeat if it is also configured to listen)

* enable_hwmonitor: Enable or disable monitoring. This must be enabled for any monitors to work, otherwise heartbeat will only broadcast a heartbeat (if enabled).

Notifiers
===============
Notification settings are set up per-notifier. These are expected to be in the configuration file as the import path of the notifier. These MUST exist for each enabled notifier that expects them or heartbeat will have trouble when it attempts to handle events.

PushBullet
---------------
Settings should be in the section heartbeat.notifiers.pushbullet. The module currently only expects a list of API keys for the service.

    heartbeat.notifiers.pushbullet:
        api_keys:
            - api key 1
            - api key 2

Blinkstick
---------------
Settings should be in the section heartbeat.notifiers.blinkstick. The module expects a blinkstick serial number and the colors (in hex) to use for different types of alerts. The colors are in hex, and must have an octothorpe (#) at the front of them which means they must be quoted.

    heartbeat.notifiers.blinkstick:
        serial: serial number of the blinkstick to poke
        warning_color: the hex color to use for warnings
        okay_color: the hex color to use for all-clear.

Monitoring
================
Configuration of monitors is basically the same as for notifiers. Once again, these must exist in order for heartbeat to work properly if the enabled monitors expect to find settings.

SMART monitoring
----------------
Requires smartctl to be installed and available. This will throw an alert if any smartctl command fails or contains a warning. The monitor expects to find a list of drives to check.

    heartbeat.hwmonitors.smartctl:
        drives:
            - /dev/sda
            - /dev/sdb


