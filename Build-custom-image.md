# Virtual machine for creating build

Create virtual machine with same version and architecture of Ubuntu or Debian, that you plan to use in thinclient. Install necessary packages:
```bash
apt-get install squashfs-tools bzip2 cpio aufs-tools debootstrap x11-xserver-utils
````
# Creating initial directory setup

* Create root filesystem image with [debootstrap](https://wiki.debian.org/Debootstrap) in src/rootfs.{variant}
```
debootstrap  --variant=minbase trusty ./rootfs.{branch}
```
* Install linux-image-* and initramfs-tools packages on it
* Move content of this catalogs to rootfs.{variant}_exclude, and keep them empty
 * /boot
 * /src
 * /tmp
 * /usr/share/{doc,man}
 * /usr/src
 * /var/cache/apt
 * /var/lib/apt

# Files

* src - sources
 * rootfs.{branch} - root filesystem image
 * rootfs.{branch}_exclude - files from roottfs, not included in build (/boot, /src, /usr/share/{man,doc}, ...)
 * home - home directory image
 * overlays/{overlay_name} - overlay archive. At least one overlay should exist.
* build - results
 * rootfs.{branch}.squashrf - root filesystem image
 * vmlinuz - linux kernel
 * initrd.img - intial ram disk
 * pxelinux.0 - pxelinux boot image
 * pxelinux.cfg - pxelinux configuration catalog
  * default - default configuration file

# Scripts

* `chroot.sh` {branch} - prepares chroot environment for work and launches shell in it. Excluded directories from rootfs.{branch}_exclude are mounted to rootfs.<branch>. You may work with both console and graphical applications. After exit from shell everything is unmounted.
* `build-home.sh` - create build/home.tar.gz from src/home 
* `build-rootfs.sh` {branch} - cteate build/roosfs.{branch}.squashfs from src/roosfs.<branch>
* `build-initrd.sh` - create build/initrd.img from src/initrd. Notice, that before first run you should build initrd inside chroot, copy it to build/initrd.img and extract with extract-initrd.sh
* `build-overlays.sh` - create build/overlays/<dir>.tar.gz from all src/overlays/<dir>
* ~~create-initrd.sh - create build/initrd.img from src/initramfs-tools~~
* `extract-home.sh` - extracts build/home.tar.gz to src/home
* `extract-rootfs.sh` - extracts build/roosfs.{branch}.squashfs to src/rootfs.<branch>
* `extract-initrd.sh` - extracts build/initrd.img to src/initrd
* `extract-overlays.sh` - extracrs all build/overlays/{dir}.tar.gz to src/overlays/<dir>
* `release.sh` {name} - copies all files from build to release/{name}

# Kernel

Use kernel image from installed in chroot `linux-image-<version>` package. Copy it from `src/rootfs.<branch>/boot` to `build` and rename to `vmlinuz`.

# Initial RAM disk

You can create it from chroot with  command `update-initramfs -u`. Then you should copy it from `src/rootfs.<branch>/boot` to `build`. Configuration is stored in `src/rootfs.<branch>/etc/initramfs-tools`.

## Configs

* `initramfs.conf` - settings for `mkinitramfs`
* `update-initramfs.conf` - settings for `update-initramfs`

## Hooks

* `zz_custom` - includes in initrd image necessary binaries and libraries.

## Scripts

* `ram` - All magic is hidden here. Initilizes network, downloads rootsfs, initrd and overlays, mounts them all in proper order.

## Workflow

All files are downloades to /tmp in RAM. Then tmpfs is mountes to /AUFS. For each file:
 * catalogs in "${rootmnt}"/AUFS/{dir} and /tmp/AUFS/{dir} are created
 * it's mounted(for images) or unpacked(for archives) in /tmp/AUFS/{dir}
 * it's added as overlay to rootfs with [AUFS](http://aufs.sourceforge.net/)
 * mount point is moved from /tmp/AUFS/<dir> to "${rootmnt}"/AUFS/{dir}

## Dynamic ld.so.cache

If you include in overlays some libraries, their location is not written to /etc/ld.so.cache in base system. To solve this problem:
 * /etc/ld.so.cache is symbolic link to  /etc/ld.so/ld.so.cache
 * on boot this file is copied to tmpfs, mounted to /etc/ld.so
 * service `/etc/init.d/update-ld.so.cache` calls `ldconfig -C /etc/ld.so`, so file is updated libraries included in overlays. Don't forget to enable this service with `update-rc.d`
