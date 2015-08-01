# Extra space

***

In your root shell, run following commands:

1. _mkdir /update_

2. _echo "mtd:rootfs_update /update       jffs2   noatime" >> /etc/fstab_

After reboot, the partition will be mounted under /update folder.

***

Note:

If you mess up something, try to find the original file here and overwrite it.