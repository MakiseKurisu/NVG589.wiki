# Yes, Minister

While it's good to have a root shell now, after you reboot the router, you have to repeat those steps again to gain the access. A good (or bad) way to keep this little backdoor is to write down the command in the startup script, which is _/etc/rc_ in this case.

However by default the file system is read only, so we have to remount the partition as read write to make the permanent change.

***

In your root shell, run following commands:

1. _mount -o remount,rw /_

2. _echo "mount -o remount,rw /" >> /etc/rc_

3. _echo "telnetd -l sh -p 9999" >> /etc/rc_

Next time when you reboot the router, the root shell will still be available, and for the bonus you can modify a lot more files now.