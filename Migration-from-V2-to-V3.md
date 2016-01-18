# Migrating from V2 to V3

A number of major, API-breaking changes were introduced in the transition to V3. Minor adjustments are required to your configuration.

## Configuration Changes
The following configuration options have been *removed*:
* enable_hwmonitor
* enable_heartbeat
* monitors
* notifiers

The following configuration options have been *added*:
* plugins

Heartbeat no longer deals in monitors and notifiers. Rather, heartbeat now deals in "plugins" which fill the same roles. Your enabled plugins should be added to the plugins array with their FULL classpath.

Heartbeat (the observable network broadcast) is no longer a dedicated option. It is now a plugin, available by adding `heartbeat.pluggable.heartbeat.Heartbeat` to your plugins array. Hardware monitoring service is no longer a relevant option in the new architecture.

All plugins have been moved to a new package, and several of them have been renamed, although all are still available. See [packaged plugins](https://github.com/thenaterhood/heartbeat/wiki/Packaged-Plugins) for the new names and locations.

## Custom Plugins (formerly monitors and notifiers)
If you haven't ported your custom plugins to the new architecture, you MUST do so for them to be compatible with version 3. The changes required should be minor. See [porting your plugins](https://github.com/thenaterhood/heartbeat/wiki/Building-Plugins#porting-a-plugin-to-a-modern-version).