## How to install indicator?

Install the Yandex-disk CLI utility before installing the Indicator (see instruction on [this Yandex support page](https://yandex.com/support/disk/cli-clients.html#cli-install))

Select the appropriate method of installation of the three described below (installation of DEB/RPM pachage or from source):

**_DEB-based distributions (Ubuntu/Debian and derivatives)_**

1. Add source and key into your package management system (apt):

    sudo add-apt-repository ppa:slytomcat/ppa
2. Update package directory and install indicator

    sudo apt-get update
    sudo apt-get install yd-tools

All future updates will come automatically from Launchpad PPA.

**_RPM-based distributions_**
RPM packages with the Indicator can be found [here](https://pkgs.org/search/yandex-disk-indicator).
Install RPM via your package manager.

**_Instaling from GitHub sources_**

1. Download latest release from [GitHub](https://github.com/slytomcat/yandex-disk-indicator/releases/latest).
2. Unzip the archive with sources.
3. Go to sub-catalog **build**
4. Run the install.sh script with root privileges.

As this installation is done without package management system - there are no automatic updates. You have to manually repeat the described procedure again for update the indicator.

## How to report an issue with the indicator?

1. Stop/kill the Indicator (**pkill yd-tools**).
2. Run in terminal **yandex-disk-indicator -l10**
3. Repeat the sequence for the problem reproduction.
4. Collect the debugging information from terminal into a file or clipboard.
5. Create [new issue on Github](https://github.com/slytomcat/yandex-disk-indicator/issues/new).
6. Describe the problem.
7. Provide the environment description (Distribution name and version, Machine architecture: 32 or 64 bit, Desktop Environment: Unity/KDE/XFCE/...)
8. Attach the log file or paste the logging into the issue.
9. Confirm issue.