# More is more.

If you haven't notice, we just used 5 different Linux utilities: ping, telnetd, sh, mount, and echo. However, we are actually calling one binary and that is BusyBox. BusyBox is commonly used in embedded devices to provide a lot of Linux utilities. We can upgrade BusyBox to get more functionalities, at a cost of a longer boot time and larger file.

***

In your root shell, run following commands:

1. _wget http://www.busybox.net/downloads/binaries/latest/busybox-mips_

2. _./busybox-mips rm /bin/busybox_

3. _./busybox-mips cp ./busybox-mips /bin/busybox_

4. _busybox --install -s_

5. _rm ./busybox-mips_