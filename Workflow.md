# Boot process
1. Client gets network parameters over DHCP. Parameters include TFTP server name and path to pxelinux.0
1. pxelinux.0 is loaded
1. Download PXELINUX configs. First is tries to boot device-specific config, named by it's MAC-address, then falls back to pxelinux.cfg. Check [PXELINUX documentation](http://www.syslinux.org/wiki/index.php/PXELINUX)
1. Download kernel and initrd via TFTP and boot it.
1. Early boot process, done by scripts from initrd:
 1. Download rootfs.squashfs(via TFTP or HTTP) and mount it
 1. Download overlays, mount them over rootfs.squashfs
 1. Download home.tar.gz and unpackit to /root, or mount home via NFS
1. Main boot process - initscripts
