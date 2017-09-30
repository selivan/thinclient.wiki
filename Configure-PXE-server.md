# Prepare
```
apt-get install isc-dhcp-server tftpd-hpa syslinux-common pxelinux
```
* Clients get IPs from network 192.168.10.0/24, DHCP server, TFTP server and gateway is 192.168.10.254
* TFTP Server catalog is /tftpboot
* (optionally) Install any web server: big rootfs images are better transferred with http
* (optionally) NFS Server is configured

# Deploy
1. `mkdir -p /tftpboot/thinclient`
1. Copy all build files to /tftpboot/thinclient
1. `ln -s /usr/lib/PXELINUX/pxelinux.0 /tftpboot/thinclient/pxelinux.0`
1. `ln -s /usr/lib/syslinux/modules/bios/ldlinux.c32 /tftpboot/thinclient/ldlinux.c32`
1. Create /tftpboot/thinclient/pxelinux.cfg/default (see [[Boot parameters]])
1. Configure TFTP server. `/etc/default/tftpd-hpa`:
```
TFTP_USERNAME="tftp"
TFTP_DIRECTORY="/tftpboot/thinclient"
TFTP_ADDRESS="[::]:69"
TFTP_OPTIONS="--secure --permissive"
```
1. Configure DHCP server. `/etc/dhcp/dhcpd.conf`:
```
subnet 192.168.10.0 netmask 255.255.255.0 {

	option routers			192.168.10.254;
	option subnet-mask		255.255.255.0;
	option tftp-server-name         "192.168.10.254";
        next-server                     192.168.10.254;
	filename                        "/thinclient/pxelinux.0";

	range dynamic-bootp 192.168.10.1 192.168.10.253;
	default-lease-time 21600;
	max-lease-time 43200;
}
```
1. (Optionaly) Configure NFS home for some host
 1. Create home directory:

    ```bash
    mkdir -p /tftpboot/thinclient/home/01-AA-BB-CC-DD-EE-FF
    tar -C /tftpboot/thinclient/home/01-AA-BB-CC-DD-EE-FF /tftpboot/thinclient/home.tar.gz
    ```

 1. Create config:

    ```bash
    cp /tftpboot/thinclient/pxelinux.cfg/default /tftpboot/thinclient/pxelinux.cfg/01-AA-BB-CC-DD-EE-FF
    sed -i 's|initrd=initrd.img|initrd=initrd.img homeproto=nfs|' /tftpboot/thinclient/pxelinux.cfg/01-AA-BB-CC-DD-EE-FF
    ```
 1. Configure NFS:

    ```
    echo '/tftpboot/thinclient/home 192.168.10.0/24(crossmnt,rw,no_root_squash,sync,no_subtree_check)' >> /etc/exports
    exportfs -a 
    ```
1. Enable PXE boot on thin clients