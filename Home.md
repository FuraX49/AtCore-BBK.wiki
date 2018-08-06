Welcome to the AtCore-BBK wiki!

# Modification fichier /boot/uEnv.txt pour activer l'écran HDMI

# Modification de l'orientation (rotate:0 ) et de la resolution (video=HDMI-A-1:1024x600M@60e)
# if you have a read edid timeout add 
cmdline=coherent_pool=1M net.ifnames=0 quiet consoleblank=0 fbcon=rotate:0 omap_wdt.nowayout=0 root=/dev/mmcblk1p1 video=HDMI-A-1:1024x600M@60e


dpkg -i qteglfs-5.11.1_armhf.deb

dpkg -i libatcore-1.0.70_armhf.deb

dpkg -i atcore-bbk-0.86.0_armhf.deb


apt-get install libpcre2-16-0


edit /usr/local/bin/atcore-bbk too adjust your screen resolution and your physical screen size


systemctl stop toggle
systemctl disable toggle
systemctl stop  octoprint
systemctl disable  octoprint
systemctl enable atcore 


systemctl enable atcore
systemctl start atcore

