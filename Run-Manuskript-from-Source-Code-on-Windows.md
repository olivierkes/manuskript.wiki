# SUMMARY

This guide describes the steps for installing and running **Manuskript** from source code on Windows.

The steps include installing all necessary software dependencies.

These steps were developed on 32 bit Windows XP and also tested on 64 bit Windows 7 (see also Appendix A near bottom).  The steps should work as is or as a guideline for newer version of Windows.

Text based commands in this guide should be run in a command prompt.

## Open Command Prompt

Following are some ways to invoke a command prompt in Windows:

* Use menu option **Start -> All Programs -> Accessories -> Command Prompt**
* Simultaneously press **Windows** + **R** keys on keyboard to open launcher, type `cmd.exe` and press **Enter** key.

# INSTALLATION

## Install Required Software Packages

Manuskript is written in the Python (v3) programming language and uses the QT (v5) cross-platform UI framework and also requires some additional software.

Download and install the following software:

### Python v3.x

Download [Python v3.4.4 - Windows x86 MSI installer](https://www.python.org/ftp/python/3.4.4/python-3.4.4.msi) and run the installer accepting all defaults.  
https://www.python.org/downloads/windows/  
_Python v3.4.4 is the last version that works with Windows XP._

### PyQT v5.x

Download [PyQt v5.5.1 for python v3.4 Windows 32 bit installer](https://sourceforge.net/projects/pyqt/files/PyQt5/PyQt-5.5.1/PyQt5-5.5.1-gpl-Py3.4-Qt5.5.1-x32.exe) and run the installer accepting all defaults.  
https://sourceforge.net/projects/pyqt/files/PyQt5/  
_PyQt v5.5.1 is the last version that works with Windows XP and Python v3.4.x_

Note that 64 bit versions and newer versions are available from  
https://www.riverbankcomputing.com/software/pyqt/download5

### LXML

Download [lxml-3.4.4.win32-py3.4.exe](https://pypi.python.org/packages/dd/6e/f0ffb41406def64554a21997ea03861c5089006a070b9de3e12321b7ab38/lxml-3.4.4.win32-py3.4.exe#md5=f193aed07ee95bc5d4805d7167b14740) and run the installer accepting all defaults.  
https://pypi.python.org/pypi/lxml/3.4.4/

### PyEnchant (Optional - spell checker)

1.  Open a command prompt as described earlier.

2.  Change to the `C:\Python34\Scripts` directory.

        C:
        cd \Python34\Scripts

3.  Install PyEnchant using pip.

        pip install pyenchant

    At time of writing v1.6.8 was installed.  You can specify this version with the `pip install pyenchant==1.6.8` command.

4.  Close command prompt.

At time of writing the following dictionaries were automatically installed with PyEnchant:  `de_DE, en_AU, en_GB, en_US, and fr_FR`.

### MarkDown (Optional - provides Manuskript export as HTML)

Use steps similar to those above to install _PyEnchant_.

- Install MarkDown using pip.

      pip install markdown

  At time of writing v2.6.8 was installed.  You can specify this version with the `pip install markdown==2.6.8` command.

### Pandoc (Optional - provides more Compile/Export formats)

To access additional compile/export formats, such as ePub, OpenDocument and DocX, download and install [pandoc](https://pandoc.org/installing.html).

At time of writing [pandoc v1.19.2.1](https://github.com/jgm/pandoc/releases/1.19.2.1) was installed.

## Install Git and Manuskript

The source code for **Manuskript** is managed with the _git_ distributed version control system, and hence we need git to be able to clone a copy of the source code.

### Install Git

Download [Git-v2.10.0-32-bit.exe](https://github.com/git-for-windows/git/releases/download/v2.10.0.windows.1/Git-2.10.0-32-bit.exe) and run the installer accepting all defaults.  
https://github.com/git-for-windows/git/releases/tag/v2.10.0.windows.1  
_Git v2.10.0 is the last version to support Windows XP._

### Download Manuskript Source Code

1.  Open a command prompt as described earlier.

2.  Choose and change to a directory to install the source code.  For example, your `C:\` directory:

        C:
        cd \

3.  Use git to clone a copy of the source code your chosen directory.

        git clone https://github.com/olivierkes/manuskript.git

    The above command will create a _manuskript_ subdirectory.

4.  Change into the _manuskript_ subdirectory.

        cd manuskript

At any time after you have cloned the source code, you can update your copy to the latest version with the `git pull` command.

### Optional: Switch to the develop Branch (latest unreleased version)

    git checkout develop

Note that you can return to the master branch with the `git checkout master` command.

# EXCECUTION

## Run manuskript from Source Code

Enter the following command in a command prompt, or **Win**+**R** launcher:

    C:\Python34\python "C:\manuskript\bin\manuskript"

_Note that the above command requires the full directory path to the location in which you installed manuskript._

# Appendix A:  Install Required Software Packages on Windows 7 and Higher

If you are running Windows 7 or higher, you may wish to install more recent software to run Manuskript.  Following are the steps I used to install the required software packages for Manuskript on 64-bit Windows 7 (also tested on Windows 10).

1. Download [Python 3.7.2 - **Windows x86 executable installer**](https://www.python.org/downloads/windows/) file.

   In Windows Explorer (**Windows** + **E** keys) find `python-3.7.2.exe` in the **Downloads** folder and double-click.

   Be sure to enable "**Add Python to PATH**".

   I chose a custom install with the path `C:\Python37`, and chose **Install for all users**.

   **NOTE**: When I installed Python 3.7.2 on Windows 10 a dialog window at the end indicates that the installation can remove the **MAX_PATH** limit if so desired.  This makes a change to your Windows configuration, more specifically the registry.  If you plan to use long chapter and scene names then you might consider disabling the **MAX_PATH** length limit to avoid [issue #313 - Main program does not load (FileNotFound error) - filename path too long > 260 chars](https://github.com/olivierkes/manuskript/issues/313).

   ![python3 7 2-install-on-windows10-max-path](https://user-images.githubusercontent.com/10405019/53584612-3a632580-3b41-11e9-9547-3e2214a18caa.png)

2. Install PyQt5, Lxml, PyEnchant (optional spell check), and Markdown (optional HTML export).

   Open a command prompt as described earlier.

       pip install pyqt5 lxml pyenchant markdown

3. Install Git and Manuskript, and optionally Pandoc as described earlier.
