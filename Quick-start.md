## Installation

The tool can be used either as plain binaries or via an installer.

The most recent version can be run as a stand-alone executable, but may require [dotnet 10.0](https://dotnet.microsoft.com/en-us/download/dotnet) (or above) in order to run.

Two programs are provided: the desktop application, and a command-line tool called `zpp` for compiling projects and generating charts without opening a window (see [[Command line|Command-line]]).

You can download the latest release from [www.getprojectplan.net](https://www.getprojectplan.net).

**Note**: the first time you run a new version of `zpp` it unpacks itself (about 250 MB) into a folder of its own, so the first run takes a little longer than the ones after it. See [[Command line|Command-line]] for what `zpp` can do, and `zpp --version` to check which version you have.

### Windows

The Windows edition can be installed from the [Microsoft Store](https://www.getprojectplan.net), as plain binaries, or via an installer. Installing from the Microsoft Store is the simplest option, as it handles installation and updates for you.

#### Microsoft Store

Search for `projectplan.net` in the Microsoft Store, or follow the link from [www.getprojectplan.net](https://www.getprojectplan.net), and install it like any other Store app.

#### Binaries

To use the plain binaries, download the zip files called `projectplandotnet-vX.X.X-win-x64.zip` and `zpp-vX.X.X-win-x64.zip` (where `X.X.X` is the version number).

Extract the `projectplandotnet-vX.X.X-win-x64.zip` file to a new folder and locate the file called `projectplandotnet.exe`. This is the desktop application binary and it can be run stand-alone by double-clicking on it or running it from the command-line.

Extract the `zpp-vX.X.X-win-x64.zip` file to a new folder and locate the file called `zpp.exe`. This is the command-line tool and it can be run from the command-line only.

#### Installer

To use the installer, download the file called `projectplandotnet.X.X.X.installer.x64.msi` (where `X.X.X` is the version number).

Run the installer as normal and it will give the option to install both the desktop application and the command-line tool. The installer is provided for 64-bit (x64) Windows only; for other kinds of processor (`win-x86`, `win-arm64`), use the plain binaries.

**Note**: the installer is unsigned so you will need to grant it separate permission to perform the installation when you run it.

Running a newer installer replaces the copy that is already installed, including a pre-release (alpha, beta or release candidate) of the same version, so there is no need to uninstall first.

### Linux

The Linux edition can only be installed as plain binaries.

When running on Ubuntu or WSL, you will likely need to install the following packages for the compiled binary to run:

```
sudo apt-get update
sudo apt-get install libfontconfig1
sudo apt-get install libice6
sudo apt-get install libsm6
sudo apt-get install libgtk-3-dev
```

Download the archives called `projectplandotnet-vX.X.X-linux-x64.tar.gz` and `zpp-vX.X.X-linux-x64.tar.gz` (where `X.X.X` is the version number).

Extract the `projectplandotnet-vX.X.X-linux-x64.tar.gz` file to a new folder and locate the file called `projectplandotnet`. This is the desktop application binary and it can be run stand-alone by double-clicking on it or running it from the command-line.

Extract the `zpp-vX.X.X-linux-x64.tar.gz` file to a new folder and locate the file called `zpp`. This is the command-line tool and it can be run from the command-line only.

### Mac OS

The Mac OS edition can only be installed as plain binaries.

Download the archives called `projectplandotnet-vX.X.X-osx-arm64.tar.gz` and `zpp-vX.X.X-osx-arm64.tar.gz` for arm64 chip architecture (where `X.X.X` is the version number).

Extract the `projectplandotnet-vX.X.X-osx-arm64.tar.gz` file to a new folder and locate the file called `projectplandotnet`. This is the desktop application binary and it can be run stand-alone by double-clicking on it or running it from the command-line.

Extract the `zpp-vX.X.X-osx-arm64.tar.gz` file to a new folder and locate the file called `zpp`. This is the command-line tool and it can be run from the command-line only.

**Note**: due to restriction that Mac OS places on running unsigned binaries, you may see a warning the first time you try to run either binary because they are unsigned. If this happens, you can still run them if you grant permission for each binary (and some of their sub components) to run anyway from the Mac OS `Settings` menu.
