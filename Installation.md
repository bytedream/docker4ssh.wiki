## Installation

You have multiple options to install **docker4ssh**.

## From release

**The pre-built binaries from the releases currently only support the x64 architecture.** Release binaries for other architectures may come in the future too.

Go to the [latest release](https://github.com/ByteDream/docker4ssh/releases/latest) and download the `docker4ssh-<version>.tar.gz` file. This file contains the pre-built binaries which should run on any (x64) system.

It is recommended to extract them into your root directory since they are already in the right directories inside of the `tar.gz`. The following command unpacks the file and places it content into the root directory:
```shell
$ sudo tar -xvzf docker4ssh-<version>.tar.gz -C /
```

## From source

See the [build page](https://github.com/ByteDream/docker4ssh/wiki/Building#install) for further instructions.

## From AUR

If you're a arch user or use an arch based distro, you can install **docker4ssh** directly from the [AUR](https://aur.archlinux.org/). Just execute the following to install it:
```shell
$ yay -S docker4ssh
```