### Molotov project

Create a bootable media from a Windows® 10 ISO image.

The Molotov project aims to make it easy to create a bootable flash drive for Windows 10 installation. The script contained in this repository is just a backend, sooner or later we'll launch a graphical interface. Only legacy boot is supported by now.

## Features

The Molotov creates a bootable usb drive with the following steps:

- Format device as NTFS
- Use extlinux as bootloader

For UEFI mode:

- Format device as FAT32
- Does not use bootloader at all

## Planned features

To install a bootloader in a small partition when UEFI mode is enabled. I'm still looking for one that is easy to use as extlinux.

## Unsupported features

- Check if USB stick is big enough for the ISO image.
- Different file systems.
- Other Windows version other than 10.