* <a href="#os">Operating System</a> 
* <a href="#network">Install WICD Network Manager</a>
* <a href="#screen">Install the Touch Screen</a>
* <a href="#daemon">Building the feathercoin daemon</a> 
* <a href="#featherpay">featherPay Installation</a>
* <a href="#power">Power Setup</a>
* <a href="#final">Final Steps</a>

<a name='os'/>
### Operating System

featherPay is built on the Ubuntu port of wintrmute which can be downloaded from the following locations

* [BitTorrent Download] (http://vps.dryft.net/raspuntu-tjc-2015-02-16.zip.torrent)
* [HTTP Download] (http://lucario.info/archive/raspuntu-tjc-2015-02-16.zip)

Once you have the file burn the raspuntu-tjc.img file to a Micro SD card, and then pop it in your Pi

Boot the Pi and connect via ssh the default username and password for the build by wintrmute are linaro/linaro

Make sure it's up to date and install nano

```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install nano
```

I also installed gparted so that the partition can be resized easily, don't make the partition the exact same size as the SD Card as this can cause problems when trying to image the card onto another brand!

`sudo apt-get install gparted`

and I instal 'xrdp' so that I can connect to the device and use the GUI for configuring the WiFi connection and resize the partition

`sudo apt-get install xrdp`

Create the user account

```
sudo adduser featherpay
sudo usermod -a -G sudo featherpay
```

Change the default user "linaro" password, we don't want everyone know what our password is now do we!

`passwd linaro`

**NOTE:** From here on in use the "featherpay" account you have just created and given permisions to

<a name='network'/>
### Install WICD Network Manager

As there is no GUI based network manager as part of the base OS build, I installed WICD to simplify adding the featherPay device to WiFi, you can skip over this step if you wish.

First, we download the latest NetworkManager, in case we need to reinstall if WICD doesn't works:
     
`sudo apt-get install -d --reinstall network-manager network-manager-gnome`

Then we install WICD:
     
`sudo apt-get install wicd-gtk`

And only then do we uninstall NetworkManager:
    
`sudo apt-get remove --purge network-manager-gnome network-manager`
    
Bring wlan0 up
    
`sudo ifconfig wlan0 up`

**NOTE:** Now is the time to resize your partition and join it to your WiFi if you are intending to do these steps via the GUI, as from here on in its not so simple to get output back to the HDMI port so you can see what your doing in full size! You have been warned!

<a name='screen'/>
### Install the Touch Screen

Add apt.adafruit.com to your list of software sources

`curl -SLs https://apt.adafruit.com/add | sudo bash`
    
Install the kernal with the following command

`sudo apt-get install -y adafruit-pitft-helper`

Run the helper which will configure the kernel device tree overlays and add the few configurations to make the console show up

`sudo adafruit-pitft-helper -t 28r -u /home/featherpay`
    
Give your screen the right oriantation

`sudo nano /boot/config.txt`

Find the line of text starting `dtoverlay=pitft28r` and make it read `dtoverlay=pitft28r,rotate=0,speed=32000000,fps=20`

make it use the touchscreen by default

`sudo nano /etc/X11/xorg.conf`

and edit the line `Option "fbdev" "/dev/fb0"` to say `Option "fbdev" "/dev/fb1"`

Give the device a reboot to make all the changes happen

`sudo reboot`
    
Then you need to recalibrate the screen for it's new oriantation

`sudo adafruit-pitft-touch-cal`

stop LXDE starting on boot

`sudo mv /etc/init/lxdm.conf /etc/init/lxdm.conf.nostart`

Install xinit

`sudo apt-get install xinit`

<a name='daemon'/>
### Building the feathercoin daemon

**NOTE:** Make sure that you have resized the partition before you go any further, or your going to run out of space!

Install the feathercoin pre-reqs
    
```
sudo apt-get install python-software-properties screen git python-rrdtool python-pygame python-scipy
sudo apt-get install python-twisted python-twisted-web python-imaging build-essential libglib2.0-dev libglibmm-2.4-dev 
sudo apt-get install python-dev libboost-all-dev libdb++-dev autoconf automake ncurses-dev libdb5.1 libdb5.3-dev libdb5.3++-dev libssl-dev
```

Compile feathercoin daemon

`cd ~/ ; git clone https://github.com/FeatherCoin/Feathercoin ; cd ~/Feathercoin/src ; make -f makefile.unix USE_UPNP=- ; mv feathercoind /usr/bin`

Start feathercoind

`feathercoind`

It's going to fail, but it will generate you a good strong password, and create the required folder structure!

Create and edit feathercoin.conf
    
`nano -w ~/.feathercoin/feathercoin.conf`

```
daemon=1
rpcuser=rpcadmin
rpcpassword=(password generated in previous step)
```

Now you can re-start the daemon and get the block chain syncing

`feathercoind`

<a name='featherpay'/>
### featherPay Installation 

Install the featherPay pre-reqs

```
sudo apt-get install python-dev python-pip python-wxgtk2.8 python-wxtools wx2.8-i18n python-imaging-tk
sudo pip install requests qrcode image
```

and then clone the source code from GitHub

`cd ~/ ; git clone https://github.com/uncle-muddy/featherPay.git`

<a name='power'/>
### Power Setup

There are two files included with the GitHub repo for dealing with the power supply `pipower.py` and `pipower.sh` they a specifcally written to work with the below circuit and a AdaFruit Bower Boost 500C

[[images/pipower_diagram.png]]

Lets make the script excutable

`sudo chmod 755 /home/featherpay/featherPay/pipower.sh`

Now edit the cron job of root

`sudo crontab -e`

and add the follwoing at the end of the file

`@reboot sh /home/featherpay/featherPay/pipower.sh`

Before it's going to work you will need to install rpi.gpio as it's not included in the base image

`sudo pip install rpi.gpio`

<a name='final'/>
### Final Steps

There are just a few more things that need to be done to complete the setup, we are going to make it so when you power on the device it starts the daemon, and loads featherPay ready for you to go

**Stop it loggin on as root during boot**

`echo manual | sudo tee /etc/init/openvt.override`

**Reconfigure x to allow any user to run**
    
`sudo dpkg-reconfigure x11-common`

**Seting up the screen gubbins**

`nano ~/.xinitrc`

```
#!/bin/sh
exec python /home/featherpay/featherPay/featherpay.py
``` 

**Auto start** 

`crontab -e`

and add the follwoing lines

```
@reboot feathercoind
@reboot xinit
*/30 * * * * /home/featherpay/featherPay/transfer.py
```

The last entry there being to transfer any coins off the device to the forwarding address configured in `config.py` every 30 mins

Reboot your device and all being well you should see the "feathercoin accepted here" screen

There your done, I have tried to make sure that I have included everything in this and have done a test install following these very same instructions but if you do find something missing email me @ featherpay@gmail.com and I will investigate and correct if needed
