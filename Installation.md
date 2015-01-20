Automated Install
=============
Heartbeat can be installed using the pre-build Arch (pacman) package provided with releases. This package will install heartbeat as well as the associated service files and configuration data. After downloading the .tar.xz file for the release, simply run

    sudo pacman -U /path/to/file.tar.xz.

You can upgrade using the same procedure.

If you're not on Arch or a derivative, you should be able to either convert the package, or install using the Makefile install target, using the following steps:

    make [INIT_SYSTEM=systemd]
    make install [[PRESERVE_CFG=yes] INSTALL_PATH=/]

The flags listed are:
* INIT_SYSTEM: The init system to build for. This can be either systemd (the default, no need to specify) or sysvinit.
* PRESERVE_CFG: Preserve an existing configuration file for heartbeat rather than overwriting it. Default is no.
* INSTALL_PATH: Specify an install path. Default is /.



Manual Install
=============

Heartbeat is a python application, so the majority of building and installing can be done using Python's setuptools. This is as simple as running the setup.py script as

    python3 setup.py [--prefix=<install_path>]

This will install the main application as well as the startheart script into /bin (or /usr/bin), and the configuration file into /etc.

Depending on your needs, this may be all you need, as heartbeat's modules can now be imported in other scripts.

If you intend to use heartbeat with your init system (systemd or sysvinit) you will also need to copy the appropriate service/initscript into the correct location.

You may need to correct the permissions on the startheart script, but you should otherwise be good to go. Some versions of debian (Raspbian) running Python 3.2 don't reliably have the python directory in the system path, so you may need to edit the startheart script and manually append it.

Heartbeat depends on python3-yaml (or the equivalent package for your distribution).

Post-installation
=============
Heartbeat comes with an extremely basic configuration out of the box that you will likely want to customize to your needs. See the instructions on the Configuration page.