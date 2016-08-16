# FAQ:

## How to install indicator?

Install the Yandex-disk CLI utility before installing the Indicator (see instruction on [this Yandex support page](https://yandex.com/support/disk/cli-clients.html#cli-install))

_For ubuntu/debian-based distributions (via Launchpad PPA):_

1. Add source and key into your package management system (apt):

    sudo add-apt-repository ppa:slytomcat/ppa
2. Update package directory and install indicator

    sudo apt-get update
    sudo apt-get install yd-tools

All future updates will come automatically from Launchpad PPA.

_Instaling from GitHub sources_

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

## Known bugs/issues/features:
**File synchronization error with long filenames containing national symbols**

This in not a bug/issue with yandex-disk daemon or Indicator. This is the feature related to file-systems:
NTFS provides 256 **symbols** for a filename (symbols are stored in UTF-16 encoding, the 512 bytes is allocated for any filename).
EXT4 and many other linux file-systems provides 256 **bytes** for a filename (symbols are stored in UTF-8 encoding)

When You use only latin symbols in filenames - there is no difference in maximum filename length between NTFS and EXT4 - both can handle files with filenames length up to 256 symbols.

But when You use any national symbol in filename the difference appears: 
* UTF-8 encoding store any such symbol into 2, 3 or even 4 bytes. This reduces the filename length that can be stored into reserved 256 bytes.
* UTF-16 encoding store all such symbols in the 16 bit and filename length is not reduced in such case.

So, if you created a file with name containing lot of national symbols (150 cyrillic symbols for example) on NTFS and yandex-disk tries to synchronize it to other device onto EXT4 the error appears because such a filename can't be created into EXT4 (the filename in the bytes representation (in UTF-8 encoding) is exceeding the 256 bytes limit).