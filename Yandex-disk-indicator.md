![Screenshot](https://github.com/slytomcat/yandex-disk-indicator/blob/master/ScreenShots/ScreenshotYDIen.png)

Yandex.disk Indicator is python wrapper for yandex-disk CLI utility. It shows synchronization status in desktop panel (within indicators plugin) and inform about synchronization status changes via desktop notification (notifications can be switched off). Indicator menu shows the Yandex-disk status and properties (total, used and available space) and list of last synchronized files. Raw output from 'yandex-disk status' call can be reviewed by click on current status.
In settings menu you can tune indicator behavior and setting of yandex-disk daemon.

Indicator also provides file-manager extensions for: Nautilus, Thunar, Nemo, Dolphin, Pantheon-files, Caja. The extensions allows to publish and unpublish files/catalogs from file-manager's context menu.

Interface languages supported: English, Russian, Greek, Bulgarian, Belorussian.

**Also** pay your attention to the little simplified versions of the indicator [yd-go](https://github.com/slytomcat/yd-go/wiki). It uses D-BUS to communicate with the desktop notification plugin, that's why yd-go is fully independent off Desktop Environment. 

**[Donatations](https://github.com/slytomcat/yandex-disk-indicator/wiki/Donations)**

## Installation

First install the Yandex-disk CLI utility (see instruction on [this Yandex support page](https://yandex.com/support/disk/cli-clients.html#cli-install))

Select the appropriate method of installation of the three described below (installation of DEB/RPM package or from source):

**_DEB-based distributions (Ubuntu/Debian and derivatives)_**

1. Add source and key into your package management system (apt):

    sudo add-apt-repository ppa:slytomcat/ppa

2. Update package directory and install indicator

    sudo apt-get update<br>
    sudo apt-get install yd-tools

All future updates will come automatically from [Launchpad PPA](https://launchpad.net/~slytomcat/+archive/ubuntu/ppa).

**_RPM-based distributions_**
RPM packages with the Indicator can be found [here](https://pkgs.org/search/?q=yandex-disk-indicator) or [here](http://copr.fedorainfracloud.org/coprs/surfernsk/Personal_repos/package/yandex-disk-indicator/) for Fedora.
Install RPM via your package manager.

**_Installing from GitHub sources_**
There is no need to compile the sources as the Indicator is written in python/bash code.

1. Check that all dependencies are met. You can find the full list of dependecies [here](https://github.com/slytomcat/yandex-disk-indicator/blob/master/build/yd-tools/debian/control).
2. Download latest release from [GitHub](https://github.com/slytomcat/yandex-disk-indicator/releases/latest).
3. Unzip the archive with sources.
4. Go to sub-catalog **build**
5. Run the install.sh script with root privileges (**sudo ./install.sh**).

NOTE: As this type of installation is done without package management system - there are no automatic updates. You have to manually repeat the described procedure again to update the indicator to a new version.

## Configuration

You can configure connection to Yandex.disk in console (run: **yandex-disk setup**) or just run the Indicator and follow through the configuration within GUI interface.

## Settings
Most indicator setting are available in the Settings dialogue that can be opened from the indicator icon menu.
You can choose the settings for:
- The automatic indicator startup on system load (enabled by default), 
- Desktop notification messages (enabled by default),
- Icon theme (default theme is for dark panel but You can switch it to theme for light panel)
- File-manager extensions (enabled by default)

Each daemon settings (see [FAQ](https://github.com/slytomcat/yandex-disk-indicator/wiki/FAQ) to configure several daemons) has following options:
- The daemon auto-start on indicator startup (enabled by default)
- Automatic stop of daemon on exit from indicator (disabled by default)
- Read-Only mode - do not send local changes to cloud (disabled by default)
- Overwrite mode - overwrite local changes by files from cloud in read-only mode (disabled by default)
- Excluded folder - local folders that will not be synchronized with cloud (empty list by default)

Note: You have to stop&start daemon to apply last three settings.

## Icons
You can change the original indicator icons on your own icons. 
Original set of icons is in /usr/share/yd-tools/icons/ (dark and light themes are in corresponding sub-directories).
User settings for icons are in ~/.config/yd-tools/icons/ (the same structure as in the original icon folder)
See icons/readme for more details.

## See also
[FAQ](https://github.com/slytomcat/yandex-disk-indicator/wiki/FAQ)

[Notes for developers](https://github.com/slytomcat/yandex-disk-indicator/wiki/Notes-for-developers)

[Known bugs and features](https://github.com/slytomcat/yandex-disk-indicator/wiki/Known-bugs-and-features)

[Donations](https://github.com/slytomcat/yandex-disk-indicator/wiki/Donations)