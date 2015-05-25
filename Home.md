# Description

Scripts for creating custom OS for thin clients, based on Ubuntu/Debian. Client boots over network and works from memory, without necessity of mounting root filesystem via NFS/iSCSI/NFS/... So it does not make heavy load on server and can survive server downtime.

Notice, this is build kit, not ready-to-use solution.

# Featues

 * Easily add any software from reach Debian/Ubuntu repositories: browser, recorder for video cam, media player, etc. This is not so easy for thin clients, using their own package base, like ThinStation.
 * Overlays(file archives) can be mounted over root filesystem, allowing different thin stations to have different configs/software, without building many different images
 * Home folder may be mounted via NFS, so changes are saved.

# Documentation

[[Build custom image]]

[[Thin client OS]]

[[Boot-process]]

[[Configure PXE server]]

[[Boot parameters]]

