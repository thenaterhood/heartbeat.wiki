Creating heartbeat modules
--------------------
See also: [Creating a custom config for your module](Creating-a-custom-config-for-your-module). You may also place any settings for your module in /etc/heartbeat/notifying.conf or /etc/heartbeat/monitoring.conf (depending which of those your module is) rather than creating a custom config. Do **not** use dot-based namespacing for your configuration options (e.g. don't make an option called 'YourModule.something.setting'. See the previous link for more information.

## Creating Notifiers

Notifiers can be created by throwing the script containing the notifier class into src/heartbeat/notifications. Notifiers must extend from the Notifier class found in src/heartbeat/notifications/__init__.py (import using the path heartbeat.notifications.Notifier).

Depending on your needs, you may be able to get away with only implementing the run method.

When heartbeat is first started, it will instantiate your notifier if added to the notifiers list in the configuration file. It will not pass it any arguments. Your constructor should leave your notifier in a ready-to-run state.

When heartbeat generates Events it will call the load method, passing the event instance as the only parameter. You can process this event (at a minimum, you will likely want to save it or some of its contents to a class property) but should not actually perform handling of it. Your now-loaded notification will then be added to a Queue and heartbeat will call the run() method and wait for it to complete when resources are available.

Notifications are allowed to be stateful, as the class instance will not be destroyed between events. You can choose to make use of this, for example to maintain the correct color of a blinkstick LED, or you can opt instead to be relatively stateless.

## Creating monitors

Monitors monitor specific elements of the system and generate Events. Monitors can either be periodic (they will not be run continuously) or they can run in realtime (they are allowed to run and generate events continuously). All monitors must extend from Monitor class found in src/heartbeat/monitoring/__init__.py (import using the path heartbeat.monitoring.Monitor).

In order to create a realtime monitor, simply set the "realtime" attribute to True in the constructor. Your monitor will be started once and will not be subject to the restrictions on other monitors.

When your monitor is instantiated, it should be in a "ready to run" state and should NOT launch itself on instantiation. Heartbeat will call the "run" method when it intends for your monitor to run. No parameters will be passed. If your monitor is realtime, the run method will be called exactly once at the launch of the program and will not be called again. If your monitor is not realtime, heartbeat will call the "run" method periodically, with the expectation that the method will execute to completion and will not continue to run.
