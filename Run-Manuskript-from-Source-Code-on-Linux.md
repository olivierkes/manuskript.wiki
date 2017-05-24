# Summary

This guide describes the steps for installing and running **Manuskript** on Linux.

The steps include installing all necessary dependencies, and invoking manuskript from source code.  The steps focus on _Debian_ and Debian based GNU/Linux distributions , such as _Ubuntu_ or _Mint_.  These commands may also work for other distros, though there may be some differences in the package names.

* _Fedora_ or _CentOS_ - use `yum` or `dnf` package command instead of `apt`.
* _openSuse_ - use `zypper` package command instead of `apt`

Every command in this guide should be run in a terminal session.

Note that some commands require root privilege and hence are prefixed with the `sudo` command.  If `sudo` does not work then try using `su -c ` instead.

## Open Terminal Session

Following are some ways to invoke a terminal session with different window managers:

* GNOME: &nbsp; Left-click on **Activities**, then click on the **Terminal** icon on the left-hand side of the screen.
* KDE: &nbsp;  Use menu option **K -> System -> Konsole**
* LXDE: &nbsp;  Use menu option **L -> Accessories -> LXTerminal**
* Unity: &nbsp; Left-click on the **Search** icon in the upper left-hand corner, type in `terminal`, then click on the **terminal** icon.
* XFCE4: &nbsp; Use menu option **Applications Menu -> System -> XFCE Terminal**

## Install git

### git

git is a distributed version control system.  The source code for **Manuskript** is managed with git and hence we need git to be able to clone a copy of the source code.

    sudo apt install git-core

Note that the command `sudo` is used to acquire root privilege required to install software packages.

## Download Source Code

Use git to clone a copy of the source code to your computer.

    git clone https://github.com/olivierkes/manuskript.git
    cd manuskript

At any time after you have cloned the source code, you can update your copy to the latest version with the `git pull` command.

## Optional: Switch to the develop Branch (latest unreleased version)

    git checkout develop

Note that you can return to the master branch with the `git checkout master` command.

## Install Required Dependencies

    sudo apt install python3 python3-pyqt5 python3-pyqt5.qtwebkit libqt5svg5 python3-lxml zlib1g

(accept other dependencies proposal)

## Install Optional Dependencies

### PyEnchant

PyEnchant is used for spellchecking.

    apt install python3-enchant

## Run manuskript

    bin/manuskript