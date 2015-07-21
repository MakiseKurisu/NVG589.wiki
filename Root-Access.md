# GIMME SHELL, BITCH

Great, now you have the telnet service running! Now you need to have root access, because I said so.

***

1. Open a terminal/cmd and run _telnet 192.168.1.254_ or your router's IP here.

    If you are running Windows 7 or any later version, you might need to add this feature in Control Panel.

2. For username enter _admin_, for password enter your access code.[1]

3. Run _ping \`telnetd -l sh -p 9999\`_

    9999 is the port number and you can change it to anything between 1024-65536.[2]

4. Open a terminal/cmd and run _telnet 192.168.1.254 9999_ or the port number you just entered.

5. You should see a # and that means you are accessing the root shell now!

***

Note:

1. [Credit](http://earlz.net/view/2012/06/04/0754/motorola-nvg510-reverse-engineering-information)

2. [Credit](http://www.slideshare.net/ASF-WS/hacking-the-swisscom-modem)

    [A downloadable version](https://github.com/MakiseKurisu/NVG589/raw/master/docslide.us_hacking-the-swisscom-modem.pdf)