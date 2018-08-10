# Welcome to the AtCore-BBK wiki!



## Installation

Donwload the last debian packages on your BeagleBone from   https://github.com/FuraX49/AtCore-BBK/releases



**dpkg -i qteglfs-5.11.1_armhf.deb** 

Install minimal Qt 5.11.1 library for run AtCore-BBK in /opt/qt511.  



**dpkg -i libatcore-1.0.70_armhf.deb**

Install API library  in /opt/qt511/lib and firmware plugins in /opt/qt511/plugins/atcore.

See  https://github.com/KDE/atcore and  redeem firmware  https://github.com/FuraX49/atcore.



**dpkg -i atcore-bbk-0.87.0_armhf.deb**

/opt/atcore-bbk/AtCore-BBK the program

/etc/thing-printer/atcore-bbk.conf file configuration 

/etc/thing-printer/qtquickcontrols2.conf style file configuration

/lib/systemd/system/atcore.service  deamon service

/usr/local/bin/atcore-bbk script shell to run the program



**apt-get install libpcre2-16-0**

Install the regex library that is missing on Umikaze to run Atcore-BBK



## Configuration

Modify  /boot/uEnv.txt  to force screen orientation in landscape (fbcon=rotate:0 ) and force resolution if you have a read edid timeout in dmesg  (video=HDMI-A-1:1024x600M@60e)

    cmdline=coherent_pool=1M net.ifnames=0 quiet consoleblank=0 fbcon=rotate:0 omap_wdt.nowayout=0 root=/dev/mmcblk1p1 video=HDMI-A-1:1024x600M@60e



Edit /usr/local/bin/atcore-bbk to adjust your screen resolution in pixels and your physical screen size in mm.

    ******* SCREEN 5" WaveShare *****************
    #export QT_QPA_EGLFS_PHYSICAL_WIDTH=108
    #export QT_QPA_EGLFS_PHYSICAL_HEIGHT=67
    #export QT_QPA_EGLFS_WIDTH=800
    #export QT_QPA_EGLFS_HEIGHT=480
    
    *********** SCREEN 7" WaveShare *****************
    export QT_QPA_EGLFS_PHYSICAL_WIDTH=154
    export QT_QPA_EGLFS_PHYSICAL_HEIGHT=85
    export QT_QPA_EGLFS_WIDTH=1024
    export QT_QPA_EGLFS_HEIGHT=600

Now you can disable toggle and octoprint and run AtCore-BBK

    systemctl stop toggle
    
    systemctl disable toggle
    
    systemctl stop  octoprint
    
    systemctl disable  octoprint
    
    systemctl enable atcore
    
    systemctl start atcore
    
    



## Features



A little static web server is include in the program on http://kamikaze.local:5005/atcore.html (replace with your IP as needed)

You can modify the root page in /opt/atcore-bbk/static/atcore.html  



If you want test program but do not have a touch screen you can !

Edit /usr/local/bin/atcore-bbk and modify the last lines

    *********** run AtCore-BBK **************************
    cd /opt/atcore-bbk
    #./AtCore-BBK
    
    *********** for test in browser  **************************
    ./AtCore-BBK -platform webgl:port=8050



Now you can see the interface in your browser (http://kamikaze.local:8050) it was slow and strange but it works... (except matrix on jog screen that is known to crash)
