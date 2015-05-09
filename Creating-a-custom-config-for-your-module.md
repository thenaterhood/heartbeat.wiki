Creating a custom module configuration (heartbeat v2.4.0+)
-----------------

Often, you will want to add the ability to configure your module. If you only have a handful of options, you might be okay with placing them in the /etc/heartbeat/[notifying|monitoring].conf files. Alternatively, it may be cleaner with more options to create a dedicated configuration.

Heartbeat will read any .conf file placed in /etc/heartbeat and provide it with a namespace matching the filename of the file. You can use this to create dedicated configurations for your module that will not conflict with other configuration options. You can use these facilities for any module added to heartbeat.

## Example:

You've created a notifier called CarrierPigeon, which has a lot of options such as airspeed, destination, and capacity. You would like to dedicate a configuration file to those options instead of cluttering the notifying.conf file.

Place your configuration options in /etc/heartbeat/CarrierPigeon.conf without any namespacing (if you like). Your file might look like this (for the sake of example, I've changed destination to travel.destination to show sub-namespacing):

    airspeed: 5kph
    travel.destination:
        latitude: 43.0832030
        longitude: -77.6756120
    capacity: 10g

When heartbeat starts, it will automatically pull in your /etc/heartbeat/CarrierPigeon.conf. Your configuration for your CarrierPigeon notifier will be available in the CarrierPigeon namespace, so you can retrieve your settings as such:

    from heartbeat.platform import get_config_manager

    config = get_config_manager()
    airspeed = config.CarrierPigeon.airspeed
    dest_latitude = config.CarrierPigeon.travel.destination.latitude
    dest_longitude = config.CarrierPigeon.travel.destination.longitude
    capacity = config.CarrierPigeon.capacity

This has the added bonus that you will not conflict with other settings, so if you choose to create your own module that uses similarly named options as another, you shouldn't run into any trouble.
