Install Debian 7.5-2014-05-14-2gb on eMMC for BBB v2
Execute the following bash commands:

    sudo apt-get remove apache2 openbox xscreensaver mesa-common-dev lightdm aspell gksu gnome-keyring gsettings-desktop-schemas hicolor-icon-theme hunspell-en-us javascript-common leafpad lxde-common lxmenu-data lxpanel lxsession lxterminal whiptail --purge
    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get dist-upgrade
    sudo apt-get clean
    sudo reboot
    sudo apt-get autoremove
    sudo apt-get install build-essential cpufrequtils sysfsutils gtk+-2.0 libgtk2.0-dev libcairo2-dev git cmake libusb-1.0-0-dev lightdm
    sudo reboot

Edit `/etc/init.d/cpufrequtils` and change the line with `GOVERNOR` to read `GOVERNOR="performance"`

    sudo reboot
    sudo su
    echo blacklist dvb_usb_rtl28xxu > /etc/modprobe.d/rtlsdr.conf
    exit
    sudo reboot

    git clone https://github.com/steve-m/librtlsdr
    cd ~/librtlsdr
    mkdir build
    cd build
    cmake ../ -DINSTALL_UDEV_RULES=ON
    make
    sudo make install
    sudo ldconfig
    sudo reboot

    sudo rtl_test -t

Look for message that says device found!

    sudo mkdir /media/RAW_DATA

edit `/etc/rc.local` and add:

    sudo mount /dev/mmcblk0p1 /media/RAW_DATA -o dmask=000,fmask=111

Check that automount works

    sudo reboot
    cd /media/RAW_DATA
    ls

    git clone https://github.com/UCSD-E4E/radio_collar_tracker
    cp -r ~/radio_collar_tracker/CurrentCode/BBB/gpio/ ~/
    cp -r ~/radio_collar_tracker/CurrentCode/BBB/xcode/ ~/
    cd ~/gpio
    chmod u+x build
    ./build
    cd ~/xcode
    chmod u+x build
    rm serialGPS.o
    make
    chmod u+x run

#Notes
To ensure that the USB SDR enumerates, reboot the BeagleBone Black after inserting the dongle.

# Setting up the SD Card
Format the SD card as a FAT32 volume.  Copy the contents of the rct folder to the root directory of the volume.