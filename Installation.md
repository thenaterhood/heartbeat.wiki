Installing through Python
=============
This should work on any platform Python runs on, in theory.

First, install Python for your platform. Heartbeat supports Python 3.2+.

Clone the repository or download the archive of the version you want to install. Uncompress it if need be. Open a shell and navigate to the uncompressed files, which should include a `setup.py` file.

Run `[sudo] python setup.py install`. Python will install Heartbeat.

If you're on a Unix-based system, you may need to move the installed configuration files to the proper location. These are located in the `dist/_etc` directory which can be found alongside the `setup.py` file. The contents should be moved to `/etc`.

[Jump to Post Installation](#post-installation)

Installing through the Windows installer
==============
Heartbeat has experimental support for Windows. You can install it with the procedure above or with the provided Windows installer. The provided installer will not install Heartbeat's dependencies for you, so you will need to install them manually through pip. You can find these by opening the `setup.py` file in the install_requires array near the top.

A Windows installation of Heartbeat has a different configuration file location, dependent on your Python install.

[Jump to Post Installation](#post-installation)

Installing Plugins
==============
Heartbeat plugins may have additional dependencies external to Heartbeat itself. These should be installed based on the documentation provided by the plugin. Plugins that are not provided with Heartbeat will likely install via their own packages according to their own documentation.

Post-installation
=============
Directly after installing, Heartbeat needs to have its configuration files and optionally service files installed. The `heartbeat-install` helper utility is provided to make this easy. Simply run `heartbeat-install --install-cfg` to install the base configuration. You can see additional options with `heartbeat-install --help`. Until you install the base configuration, Heartbeat will fail to start with a reminder that it needs to be run.

Heartbeat comes with an extremely basic configuration and set of plugins out of the box that you will likely want to customize to your needs. See the instructions on the [configuration page](Configuration).

Heartbeat is packaged with a small collection of plugins which includes but isn't limited to: Pushbullet integration, Dweet.io, gsmartcontrol, LAN and WAN IP monitoring, and others.