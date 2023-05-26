# Installation of ForTrace

ForTrace is a framework that consists of two distinct parts as we described in [the architecture section](https://github.com/dasec/ForTrace/wiki/Architecture). For that reason
it is mandatory to install ForTrace on both, the host and the guest system. In the next sections we will show how that
installation can be done.

Once you have finished the installation process, visit [the first run section](https://github.com/dasec/ForTrace/wiki/Installation#First-Run) for some help on getting started with ForTrace.

It is recommended to install the service VM before you install the guest components.

**Note:** The user management module requires additional installations for some functions that are not automated in the current installation scripts.
The following needs to be done to use this module:

    - Set up fortrace according to the installation guide found in the documentation
    - create new folder /contrib/veracrypt and copy the veracrypt files of a portable version to it
    - create a new folder /contrib/windows utils and copy the executable of the tools SDelete (sdelete64.exe) and PSExec
        (PsExec64.exe) to it (can be downloaded for free on official Microsoft websites)

More information can currently be found in **examples/Thesis_Windows/HowTo.txt**.

## Content

1. [Configuration of install paths and values](https://github.com/dasec/ForTrace/wiki/Installation#Configuration-of-install-paths-and-values)
2. [Installation Host (physical or primary virtualized machine)](https://github.com/dasec/ForTrace/wiki/Installation#Installation-Host)
3. [Installation Guest (virtual machine)](https://github.com/dasec/ForTrace/wiki/Installation#Installation-Guest)

    3.1 [Guest - Windows](https://github.com/dasec/ForTrace/wiki/Installation#Windows)

    3.2 [Guest - Linux](https://github.com/dasec/ForTrace/wiki/Installation#Linux)
4. [Service VM](https://github.com/dasec/ForTrace/wiki/Installation#Service-VM)






## Configuration of installation paths and values

In case you want to use the automated installation scripts for either the host or the guest machines, it is recommended
to read the [config file page](https://github.com/dasec/ForTrace/wiki/Installation-Config-File) and make adjustments if necessary before proceeding with the installation.


## Installation Host

Here we will describe how to install the host part of ForTrace on a physical machine.

**Ubuntu 22.04** is the recommended OS. Other Ubuntu distributions, especially older distributions will work as well, but the automatic setup
script might need some alterations depending on your distribution.

In-depth instructions can be found [here](https://github.com/dasec/ForTrace/wiki/Host-Installation).

## Installation Guest
Here we will describe how to install the guest part of ForTrace on a virtual machine as well as creating said virtual
machine with everything needed for ForTrace to operate correctly.

An in-depth installation manual for both Windows and Ubuntu can be found [here](https://github.com/dasec/ForTrace/wiki/Guest-Installation).

### Windows

Setup the virtual machine and install Windows like you normally would (or use our prepared script
**win10install.sh** in **install_tools**). After that
follow the simple steps in the list below.

1. Download ForTrace source code inside VM
2. extract ForTrace source code to a folder on the Desktop of your virtual machine
3. open the folder *ForTrace/install*
4. start install.bat

In-depth instructions can be found [here](https://github.com/dasec/ForTrace/wiki/Guest-Installation).

### Linux

**The install script is still be named after Ubuntu 19.10, but is also compatible with other versions of Ubuntu.**

Setup the virtual machine and install Ubuntu like you normally would (or use our prepared script
**ubuntu19.10.sh** in **install_tools**). After that
follow the simple steps in the list below.

1. Download ForTrace source code inside VM
2. extract ForTrace source code to a folder on the Desktop of your virtual machine
3. open the folder *fortrace/install*
4. start linux_installation.sh

In-depth instructions can be found [here](https://github.com/dasec/ForTrace/wiki/Guest-Installation).

## Service VM

Here we will describe how to install the Service VM containing third party services that enhance ForTrace's capabilities
such as a DHCP server as well as services needed for specific scenarios.

Instructions can be found [here](https://github.com/dasec/ForTrace/wiki/Service-VM).




## First Run

After the successful installation of the ForTrace framework you should test that everything works as expected.
Run *python examples/testrun2.py firefox thunderbird veracrypt*. This calls a testing script that tests all functions of
the applications provided as parameters. If this script runs without errors all applications and prerequisites are
installed correctly. The next step will be implementing your own scenarios or using the generator. Additional module tests can be found in *examples/ModuleTests*.

