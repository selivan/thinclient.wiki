# Virtual machine for creating build

Create virtual machine with same version of Ubuntu or Debian, that you plan to use in thinclient. Install necessary packages:
```bash
apt-get install squashfs-tools bzip2 cpio
````
# Creating initial directory setup

* Create root filesystem image with [debootstrap](https://wiki.debian.org/Debootstrap) in src/rootfs.<variant>
* Install linux-image-* and initramfs-tools packages on it
* Move this catalogs to rootfs.<variant>_exclude:
 * /boot
 * /src
 * /tmp
 * /usr/share/{doc,man}
 * /usr/src
 * /var/cache/apt/archives

# Files

* src - sources
 * rootfs.<branch> - root filesystem image
 * rootfs.<branch>_exclude - files from roottfs, not included in build (/boot, /src, /usr/share/{man,doc}, ...)
 * home - home directory image
 * overlays/<overlay_name> - overlay archive. At least one overlay should exist.
* build
 * rootfs.<branch>.squashrf - root filesystem image
 * vmlinuz - linux kernel
 * initrd.img - intial ram disk
 * pxelinux.0 - pxelinux boot image
 * pxelinux.cfg - pxelinux configuration catalog
  * default - default configuration file

# Scripts

* chroot.sh <branch> - prepares chroot environment for work and launches shell in it. Excluded directories from rootfs.<branch>_exclude are mounted to rootfs.<branch>. You may work with both console and graphical applications. After exit from shell everything is unmounted.
* build-home.sh - create build/home.tar.gz from src/home 
* build-rootfs.sh <branch> - cteate build/roosfs.<branch>.squashfs from src/roosfs.<branch>
* build-initrd.sh - create build/initrd.img from src/initrd
* build-overlays.sh - create build/overlays/<dir>.tar.gz from all src/overlays/<dir>
* create-initrd.sh - create build/initrd.img from src/initramfs-tools
* extract-home.sh - extracts build/home.tar.gz to src/home
* extract-rootfs.sh - extracts build/roosfs.<branch>.squashfs to src/rootfs.<branch>
* extract-initrd.sh - extracts build/initrd.img to src/initrd
* extract-overlays.sh - extracrs all build/overlays/<dir>.tar.gz to src/overlays/<dir>
* release.sh <name> - copies all files from build to release/<name>
