Building Plugins
--------------------
See also: [Creating a custom config for your module](Creating-a-custom-config-for-your-module). You may also place any settings for your module in /etc/heartbeat/notifying.conf or /etc/heartbeat/monitoring.conf (depending which of those your module is) rather than creating a custom config. Do **not** use dot-based namespacing for your configuration options (e.g. don't make an option called 'YourModule.something.setting'. See the previous link for more information.

Heartbeat is based around plugins which are external modules that communicate with heartbeat to provide functionality. Plugins can produce Events, subscribe to Events, or both.

# Heartbeat v2.6.0 and newer

## Building a Plugin
Heartbeat plugins are class-based and must inherit from `heartbeat.plugin.Plugin`, which requires two methods to be implemented (there are stub methods in the Plugin class which return empty dictionaries).

### get_subscriptions
`get_subscriptions` is a method that should return a dictionary of the Event topics you would like your plugin to subscribe to, mapped to a callback method in your plugin class. Plugin classes are instantiated by heartbeat so you are not required to use static methods (though you may, if you prefer). Heartbeat will use this dictionary to subscribe your plugin to different event Topics (outlined further down).

Heartbeat expects the dictionary returned to either be empty, in which case your plugin will not receive any Events, or to look something like the following structure:

```
dict(
    heartbeat.platform.Topics.INFO: self.info_callback,
    heartbeat.platform.Topics.WARNING: self.warning_callback
)
```

When notifying your Plugin of a new Event of a given type, heartbeat will call the methods you've provided with the Event as the only parameter and add the call to a threadpool. Your plugin should handle calls relatively quickly but as these are made asynchronously, you may take some time to process them. Just be aware that due to the asynchronous nature of heartbeat, you may receive multiple events in quick succession or out of order.

### get_producers
Plugins can produce events, which Heartbeat will route to handlers automatically. Producers can be either periodic (heartbeat will call your method periodically) or realtime (heartbeat will run your method once and expect it to run indefinitely).

The get_producers method will be called once and should map a type (`heartbeat.monitoring.MonitorType`) to a method in your plugin class. When heartbeat is ready to call your method, either to start it initially or to query it periodically, it will pass a callable method as a parameter which you will call using an Event as a parameter when you need to pass an Event back to heartbeat. If you return an empty dictionary, heartbeat will not register your plugin for producing Events. Your dictionary should resemble the following:

```
dict(
    heartbeat.monitoring.MonitorType.REALTIME: self.realtime_method,
    heartbeat.monitoring.MonitorType.PERIODIC: self.periodic_method
)
```

## v3.7.0 and newer _optional_ methods
_These methods do not interfere with older Heartbeat versions but are not called on older versions._

### get_services
Plugins can register the existence of services they provide, for the sake of dependency handling (Plugins may register requirements on services, which are observed). By default, this method returns an empty list.

get_services should return a list of strings. These strings are used as identifiers for the services your plugin provides. Plugins need to advertise their requirement on the same service.

You may use human-readable strings or generated strings such as UUIDs, it does not matter. If you would like plugins to be able to require your plugin, you must implement this method.

You may return a service that matches another plugin, __IF__ the service your plugin provides is compatible (Events you generate contain the same payload data, or similar. Additional data is generally fine, but missing data is not). Heartbeat does not care if multiple plugins provide the same service.

### get_required_services
Plugins can advertise that they require the existence of other services in order to function. This method returns a list of strings.

In order to depend on a service provided by a plugin, implement this method and return a list containing one or more service identifiers that match the plugin you depend on. Note that other plugins may be built that provide one or more of the same services you require, although if built correctly this shouldn't matter.

### requirements_satisfied
This method accepts a single argument (a list of available services) and should return whether the requirements of your plugin are satisfied.

This method has a default implementation and is therefore _optional_ even if you are dealing with dependencies. You only need to implement this method if you have specific needs, such as allowing one service OR another. By default, this method will only return True if all the requirements you have listed (returned by the get_required_services method) are satisfied.

## Endnotes
Your plugin may hold a state, but be aware that Heartbeat handles events asynchronously and therefore may send your plugin events in fast succession.

For examples on how to build Plugins, look in the heartbeat.pluggable package.

You may create a module that contains multiple plugin classes. Although Heartbeat will automatically register plugins when they are imported, it will ignore ones that do not have a corresponding entry in the configuration file. Your plugin can be enabled by adding it to the configuration file using the full class path (e.g. `heartbeat.pluggable.network.ip.LANIp`). It does not need to be packaged with Heartbeat itself and may reside elsewhere.

# Heartbeat v2.5.2 and older

## Porting a Plugin to a modern version
Heartbeat has a new architecture for plugins (notifiers and monitors, for v2.5.2 and older). The new architecture is already in use, but scaffolding has been added to allow legacy versions of plugins to continue to function on newer versions of Heartbeat. This scaffolding will be removed in a future version as part of a collection of API-breaking changes for the next major version.

If you've developed your plugin according to these instructions, porting should not be a big deal. You will need to change your class to inherit from `heartbeat.plugin.Plugin` and implement one or two new methods. These methods are used by Heartbeat to determine what categories of Events your Plugin will receive, and how it will be handled (realtime or periodic, for monitors). Most likely, your class will only need minor modifications.

To port your notifier, your class will only need minor changes. To preserve the same behaviour, you should subscribe to three event topics; INFO, WARNING, and DEBUG. These do not require dedicated methods, although you may wish to create dedicated methods so you don't need to check the type of each event. After implementing the get_subscriptions method and changing your parent class from Notifier to Plugin, you should be good to go.

To port your monitor, your class will need a few more changes. Heartbeat will no longer instantiate your monitor by passing a callback (no parameters will be passed). You will need to implement the get_producers method, which will define whether Heartbeat will handle your monitor as a realtime or periodic monitor. Your method to call your monitor will need to be updated to accept the callback parameter. Finally, you will need to change your parent class from Monitor to Plugin, then you should be good to go.

For both cases, you will enable your plugin by adding the FULL class path to the main configuration file in the plugins array. Heartbeat will automatically load your class. You are no longer required to drop your class in either the heartbeat.monitoring or heartbeat.notifications packages.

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
