# pxelinux.cfg

/pxelinux.cfg/default:
```
default thinclient
prompt 0

label thinclient
    kernel vmlinuz
    append boot=ram initrd=initrd.img
```

Avaliable parameters:

* rootproto=[tftp|http] - root image download protocol. Defaults to tftp.
* rooturl=[server:]/path/rootfs.squashfs - path to root FS image file. Server is detected automaticaly, if not specified.
* homeproto=[tftp|http|nfs] - home directory image download protocol. Defaults to tftp.
* homeurl=… - case homeproto of:
 * homeproto=tftp homeurl=/path/home.tar.gz
 * homeproto=hfs homeurl=[server:]/path/to/homedir
* overlayproto=[[tftp|http]] - overlays download protocol
* ovarlays=/path/layer1.gz,/path/layer2.gz

# Presistent home directory via NFS

* /etc/exports:

```
/var/lib/tftpboot/<distr>/home *(crossmnt,rw,no_root_squash,sync,no_subtree_check)
```

* Directory /var/lib/tftpboot/<distr>/home/<user> should contain user home directory.
* append boot=ram homeproto=nfs homeurl=/var/lib/tftpboot/<distr>/home/<user>

# Alternative home directory:

* /var/lib/tftpboot/<дистрибутив>/home-<user>.tar.gz with alternative home directory image
* /var/lib/tftpboot/<дистрибутив>/pxelinux.cfg/01-XX-XX-XX-XX-XX-XX:

```
...
append boot=ram homeurl=/<дистрибутив>/home-<user>.tar.gz
```
