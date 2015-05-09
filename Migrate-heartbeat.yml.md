Migrating to the new configuration API from heartbeat.yml (heartbeat v2.4.0+)
-----------------------

## Why?
The configuration setup in heartbeat.yml lumps the configurations for heartbeat itself, notifiers, and system monitors together. This is less than ideal because it can get messy. The new configuration setup also opens up the possibility for adding configuration files for specific modules, as all files in the directory are namespaced by the name of the file and loaded.

The previous "paths" used in the yaml also make it much more difficult to parse. Parsing settings for "heartbeat.notifiers.pushbullet" involves finding that particular path (as a string in a dictionary) then pulling the sub-options. The new way avoids this issue.

## How do I migrate my configuration?
The configuration data itself is largely the same, but now divided into namespaces properly. You can consider the paths of configuration options in heartbeat.yml to be the files those options will be moved to in the /etc/heartbeat directory, e.g. "heartbeat.notifiers.pushbullet" will move to /etc/heartbeat/notifying.conf as "pushbullet".

All options that are not under a namespace in the heartbeat.yml file can be moved to /etc/heartbeat/heartbeat.conf with no changes.

All other options will be moved to the .conf file most similar to the second part of their namespace - as stated, heartbeat.notifiers.pushbullet will end up in /etc/heartbeat/notifying.conf. When moving, they will lose the first two sections of the namespace (heartbeat.notifiers in this case) as that information is now handled by the directory and file. The data below the namespace will remain the same.

Example:
heartbeat.yml contents

    heartbeat.notifiers.pushbullet:
        api_keys:
            - api_key_1
            - api_key_2

Moves to heartbeat/notifying.conf as

    pushbullet:
        api_keys:
            - api_key_1
            - api_key_2


## How do I handle this in my module?
Easier than the previous configuration! Rather than accessing it as a dictionary of strings, you can now access it as class properties.

You will also need to change from using the Configuration class, to importing and using heartbeat.platform.get_config_manager to retrieve the configuration manager.

This:
    from heartbeat.platform import Configuration
    config = Configuration()
    api_keys = config['heartbeat.notifiers.pushbullet']['api_keys']

Becomes:
    from heartbeat.platform import get_config_manager
    config = get_config_manager()
    api_keys = config.notifying.pushbullet.api_keys

Less typing and no weird dictionary keys.

The new configuration manager will handle translating a legacy configuration (if existent) to work with the new API, so legacy vs. new configuration setups is not your concern.

As a bonus, you can now create a configuration file specifically for your module. While it is recommended that if you have only a few options that you use the heartbeat/notifying.conf file (which is the notifying property of the config manager), you can add configurations in your own namespace which will be handled transparently. This applies for any modules added to heartbeat - notifiers, monitors, or other extensions. See [Creating a custom config for your module](Creating-a-custom-config-for-your-module) for more information.