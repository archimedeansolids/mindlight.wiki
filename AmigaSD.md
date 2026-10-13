=====================================================================================
Maybe using Ghidra on Linux, so made a Fedora 44 Workstation, running dd v 9.10. Ordered some 32GB SD cards and SD Card Reader, USB A 3.0 to Micro Memory Card Reader. I would like to use this system to format  SD cards for the A6000 / Amiga with dd
=====================================================================================

1. Identify the card

Since the reader is USB, the card appears as /dev/sdX, not /dev/mmcblk0.

bash
lsblk -o NAME,SIZE,MODEL,TRAN,MOUNTPOINTS
Look for the roughly 29.7 GB device on the usb transport. In everything below, sdX stands for that device. Double-check it before running anything: like diskpart, these commands erase whatever disk you point them at.

2. Format as FAT32 on an MBR partition table

This makes a card for transferring files to the A6000.

bash
sudo umount /dev/sdX?* 2>/dev/null          # GNOME auto-mounts on insert
sudo wipefs -a /dev/sdX                       # clear old signatures
sudo parted -s /dev/sdX mklabel msdos mkpart primary fat32 1MiB 100%
sudo mkfs.vfat -F 32 -n AMIGAXFER /dev/sdX1
mkfs.vfat comes from dosfstools. If it’s missing, run sudo dnf install dosfstools. Unlike Windows, Linux has no 32 GB cap on FAT32.

3. Copy files and eject

bash
udisksctl mount -b /dev/sdX1                  # mounts under /run/media/$USER/AMIGAXFER
rsync -rv --exclude='*.xdfmeta' ~/Amiga/out/ /run/media/$USER/AMIGAXFER/
sync
udisksctl unmount -b /dev/sdX1 && udisksctl power-off -b /dev/sdX
amitools runs natively on Fedora too (pip install amitools), so the xdftool and Python extract() steps work the same way here.


=====================================================================================


Where dd fits

bash
# Back up a card, e.g. the A6000's CF card via a CF reader. Do this before experimenting.
sudo dd if=/dev/sdX of=a6000-cf.img bs=4M status=progress conv=fsync

# Restore or clone an image onto a card
sudo dd if=a6000-cf.img of=/dev/sdX bs=4M status=progress conv=fsync

# Wipe the start of a card, e.g. to clear a stubborn partition table
sudo dd if=/dev/zero of=/dev/sdX bs=1M count=16 conv=fsync


=====================================================================================
Backing up the 128 GB CF card that came with ApolloOS is worth doing early, before you change anything on it. You’ll need enough free disk space for the full image, or you can pipe it through zstd:

bash
sudo dd if=/dev/sdX bs=4M status=progress | zstd -T0 > a6000-cf.img.zst

Amiga-formatted cards on Linux

The Linux kernel can read RDB partition tables and has an affs driver for Amiga FFS. I’m not certain Fedora’s kernel enables both, so check with:

bash
sudo modprobe affs && echo "affs available"

If it loads, you may be able to mount native Amiga-formatted cards straight on Fedora, which avoids FAT’s attribute loss entirely. amitools’ rdbtool can also build RDB/FFS disk images that you then write to a card with dd. That’s the natural next step if you want to go the native-format route.


=====================================================================================
After steps 1 and 2, can I just use amitools to place mindlight.adf onto the SD card
=====================================================================================

Almost. amitools doesn’t write to the SD card itself, though. It only reads the ADF and unpacks the files into a folder. The card has to be mounted first so Linux can see it as a folder, and that’s all step 3 does: mount the card, copy files onto it, then unmount it safely.

Here’s the simplest version, after steps 1 and 2.

Mount the card

bash
udisksctl mount -b /dev/sdX1
The card now appears as the folder /run/media/$USER/AMIGAXFER. GNOME may also mount it automatically, and it will show up in the Files app.

Then pick one option:

Option A: copy the ADF file as-is and mount it on the A6000 later.

bash
cp mindlight.adf /run/media/$USER/AMIGAXFER/
Option B: unpack the ADF straight onto the card with amitools.

bash
xdftool mindlight.adf unpack /run/media/$USER/AMIGAXFER/
This writes the disk’s files into a folder on the card named after the ADF’s volume. It will also create a .xdfmeta file next to that folder. The A6000 ignores it, so you can delete it or leave it.

Unmount before pulling the card

bash
sync
udisksctl unmount -b /dev/sdX1
That ensures everything has actually been written to the card. Ejecting the card from the Files app does the same thing.

The rsync line in my earlier step 3 was only for copying an out folder you had unpacked somewhere else first. Unpacking directly onto the card, as in Option B, skips that step.
=====================================================================================
how to copy Windows mindlight.adf to Linux
=====================================================================================

Comparing file transfer methods between the two systems.
Comparing file transfer methods between the two systems.
There are a few ways, easiest first.

1. USB stick or SD card

Copy mindlight.adf onto a USB stick in Windows, plug it into the Fedora machine, and it appears in the Files app. Drag the file to your home folder, for example into ~/Amiga/. One of your new 32 GB SD cards works for this too, since FAT32 is readable on both systems.


=====================================================================================
=====================================================================================
