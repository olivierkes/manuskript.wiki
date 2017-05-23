# Summary

This is a guide for running manuskript from source code on GNU Linux distributions based on Debian, such as Ubuntu.

The guide explains how to install all necessary dependencies, and then how to run the software.

Every command in this guide should be run in a terminal session.

Following are some ways to invoke a terminal session with different window managers:

* GNOME:  Left-click on **Activities**, then click on the **Terminal** icon on the left-hand side of the screen.
* KDE:  Use menu option **K -> System -> Konsole**
* Unity:  Left-click on the **Search** icon in the upper left-hand corner, type in `terminal`, then click on the **terminal** icon.
* XFCE4:  Use menu option **Applications Menu -> System -> XFCE Terminal**

Note that some commands require root privilege and hence are prefixed with the `sudo` command.  If `sudo` does not work then try using the `su -c ` prefix instead.

## Install git:

### git

git is a distributed version control system.  The source code for **Manuskript** is managed with git.

    sudo apt install git-core

The command `sudo` is used to acquire root privilege required to install software packages.

## Download sources:

Use git to clone a copy of the source code to your computer.

    git clone https://github.com/olivierkes/manuskript.git
    cd manuskript

## Optional: switch to the develop branch (latest unreleased version)

    git checkout develop

## Install required dependencies:

    sudo apt install python3 python3-pyqt5 python3-pyqt5.qtwebkit libqt5svg5 python3-lxml zlib1g

(accept other dependencies proposal)

## Install optional dependencies:

### PyEnchant

PyEnchant is used for spellchecking.

    apt install python3-enchant

## Run manuskript:

    bin/manuskript