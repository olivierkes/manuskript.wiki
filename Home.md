# Installing

## Install Binary (_Easier_)
* [Manuskript Download](https://www.theologeek.ch/manuskript/download/)
* **TIP**: Install [pandoc](https://pandoc.org/installing.html) for more export document formats such as ePub, OpenDocument (LibreOffice), and DocX (MS Word).

## Install Source Code (_More Work, Runs on More OS Platforms_)
* [[Run Manuskript from Source Code on Linux]]
* [[Run Manuskript from Source Code on Windows]]
* [[Run Manuskript from Source Code on Mac OS X|Run manuskript on OS X]]

# Using

## How To...
* [[How to start a new project]]
* [How to Use Manuskript to Write a Fiction Novel](http://gedakc.users.sourceforge.net/display-doc.php?name=manuskript-novel-writing)
* [[How to keep track of important items]]
* [[How to Add a Spellcheck Language Dictionary|Adding a Spellcheck Language Dictionary to Manuskript]]
* [[How to Add Images to a Project]]
* [[How to Enable Dark Theme]]
* [[How to run manuskript globally, from anywhere]] (Linux)
* [How to Export with Manuskript and Post Process with Calibre](https://docs.google.com/document/d/19_rnzAK7ChO6vHjaYedflI2qHFALCo7DfMlN4yi-lxU/edit?usp=sharing)
* [[How to format your project with book and research notes in separate root level folders]]
* [[How to Display Remote Pictures]]

## Overview
* [[Overview of Manuskript Panes]]
* [[Overview of Manuskript Right Sidebar]]
* [[Overview of Manuskript Menu]]
* [[Overview of Manuskript Settings]]
* See [answered questions](https://github.com/olivierkes/manuskript/issues?utf8=%E2%9C%93&q=+label%3Aquestion+) in the issues tracker

## Features
* [[Keyboard Shortcuts]]
* [[Fullscreen mode]]
* [[Documentation Snippets]]
* [[Import and Export capabilities]]
* [[Configuration Settings Storage Locations]]

# Known Issues

## Qt 5.5.1
- Compile/export will silently overwrite existing file ([PR #613](https://github.com/olivierkes/manuskript/pull/613))

## Qt 5.11.x to 5.12.x
- Import will cause Manuskript to crash ([PR #612](https://github.com/olivierkes/manuskript/pull/612))

## The procedure entry point OPENSSL_sk_new_reserve could not be located...
- This is caused by an incompatibility between PyQt and Python. ([Source](https://www.riverbankcomputing.com/pipermail/pyqt/2019-June/041891.html).)
  - Starting at PyQt 5.12.4, it is built against OpenSSL 1.1.1; prior to that, it was built against OpenSSL 1.1.0.
  - Python 3.7.4+ is built against OpenSSL 1.1.1, but earlier Python versions were built against OpenSSL 1.1.0.
- To fix this, make sure your version of Python and PyQt rely on the same version of OpenSSL.

## PyEnchant Spell Check
- A pre-built PyEnchant package is not available on Windows for 64 bit Python ([PyEnchant issue #42](https://github.com/rfk/pyenchant/issues/42))
- A work-around is to install [PySpellChecker or SymSpellPy on Windows](https://github.com/olivierkes/manuskript/wiki/Run-Manuskript-from-Source-Code-on-Windows#spell-checker-libraries-optional---provides-spell-checking-functionality), or to use [32 bit Python](https://stackoverflow.com/questions/37771227/install-pyenchant-on-a-windows-64-bit-machine).

# Mission Statement

The goal of Manuskript is to ease the task of writing large projects by providing facilities to stay organized and track details, while also keeping distractions to a minimum.  Functionality is to be provided by [Free Software](https://www.gnu.org/philosophy/free-sw.html) only.

To maximize flexibility an open and plain text file format is used enabling collaboration with third-party tools.

# Contributing

## Developing

* Manuskript is written in Python3 and PyQt5
* All code changes and Pull Requests should be based on the **develop** branch.
* The minimum target screen resolution is 1024x600 (was popular with small laptops / netbooks)
* We strive to conform to Qt guidelines.  E.g.: [User Interface Text Guidelines](https://doc-snapshots.qt.io/qtcreator-extending/qtcreator-ui-text.html)
* Tip:  Add `--console` as last option on command line to use [IPython Jupyter QT Console as a debugging aid](https://github.com/olivierkes/manuskript/pull/513).
* _**DRAFT**_  
  We _try_ to ensure that Manuskript will run on currently supported Operating Systems with [Qt integration](https://stackoverflow.com/questions/12805036/qicon-fromtheme-not-displaying-icon-in-pyqt).  This includes several  GNU/Linux distributions, in addition to recent versions of proprietary Windows and macOS X.  
  OSes we often use in our testing include: [Debian](https://en.wikipedia.org/wiki/Debian), [Fedora](https://en.wikipedia.org/wiki/Fedora_%28operating_system%29), [Ubuntu](https://en.wikipedia.org/wiki/Ubuntu), and [Windows](https://en.wikipedia.org/wiki/Microsoft_Windows).  
  No promise of support is provided.  See also [GNU General Public License](https://www.gnu.org/licenses/gpl-3.0.en.html).
* [[Roadmap]] contains some potential future plans.

## Translating

* [[Translate Manuskript]] in a new language, or update existing translation

## Packaging (for release package file)

* [[Package Manuskript for Linux with dpkg]] --> .deb
* [[Package Manuskript for Linux with rpm]] --> .rpm
* [[Package Manuskript for Linux with PyInstaller]] (Notes for linux packagers: [[removable files|Notes for linux packagers: removable files]])
* [[Package Manuskript for Windows with wine]] (from Linux)
* [[Package Manuskript for Windows with PyInstaller]]
* [[Package Manuskript for OS X with PyInstaller|Package manuskript for OS X]]
* [[Bundle manuskript for OS X with Platypus]]
* [[Package Manuskript for Linux with Stdeb]] - **NOTE: _Does Not Work_**
* [[[Packaging]-Generate-Windows-binaries-with-pyInstaller-(HowTo)|[Packaging]-Generate-Windows-binaries-with-pyInstaller-(HowTo)]] - **NOTE: _Older HowTo_**
* [[Creating manuskript binary for Android and IOS]] - **NOTE: _Incomplete_**

## Releasing Official Version

* [[Steps To Create An Official Manuskript Release]]