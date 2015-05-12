## So come on Muddy whats in the box?

Quite simply a bunch of everyday off the shelf open source hardware! 

I have been keeping the hardware under wraps throughout the development process simply because it has changed a number of times, and I wanted to make sure as with all of my projects that you too can build one of you want. But now the wait is over and you finally get to see what makes featherPay tick!

I’m not going to go into immense amounts of detail on all of the components as being open source there is plenty of information out there on the internet for you to get your eyes on but here’s the list.

* <a href="#pi">Raspberry Pi 2</a>
* <a href="#screen">Adafruit PiTFT 2.8" Touch Screen</a>
* <a href="#pro_micro">ProMicro</a>
* <a href="#sd">SanDisk Ultra MicroSD</a>
* <a href="#wifi">N150 Nano USB WiFi Adapter</a>
* <a href="#key">3x4 KeyPad</a>
* <a href="#battery">But what about the battery?</a>

<a name='pi'/>
### Raspberry Pi 2

[[images/pi_2.jpeg]]

Sorry guys and gals it has to be a Pi 2! I tried with a Pi B and it just didn't have enough grunt to run featherPay, partly because I'm now using a Ubuntu distribution to get round another problem the surfaced during development, and partly because the generation of QR codes takes a bit of CPU power. But there are advantages to using the Pi 2 that I’m already planning to exploit in a future release of featherPay

<a name='screen'/>
### Adafruit PiTFT 2.8" Touch Screen

[[images/pitft_2_8.jpg]]

Now this little thing has to be the cutest little screen I have every used :) its size, power consumption and resolution lend well to the featherPay project and touch screen to boot so didn’t have to worry about reprogramming GPIO buttons as the code runs through.

<a name='pro_micro'/>
### ProMicro

[[images/pro_micro.jpg]]

This is a package of awesomeness in its own right, and without it I’m sure I would still be scratching my head on the longest running problem of the whole project (how to get the keypad reliable) used in featherPay to make the Pi think the keypad is a USB number pad, but I have no doubt that I’ll be using them again for something else and real soon 

<a name='sd'/>
### SanDisk Ultra MicroSD

[[images/sandisk.jpg]]

I went with an 8GB card, for no other reason than the pricing point. But and it’s a big BUT make sure it’s fast, as fast as you can afford. Don’t get sticking anything less than a Class 10 in and expecting to get good results because you won’t I tried a Class 4 for fun and it quite simply wasn’t 

<a name='wifi'/>
### N150 Nano USB WiFi Adapter

[[images/n150.jpg]]

featherPay needs to be able to talk (or at least this version does) the N150 adapter is not only cheap it's really simple to use as the required drivers are already installed on all the distro's I have used throughout the development process. 3G was being considered as an option and may still well be, but for now WiFi is all that has been added. 

<a name='key'/>
### 3x4 KeyPad

[[images/key_pad.jpg]]

Used on featherPay for entering the local currency transaction amount, * is used as the decimal place and # is used for backspace to correct any entry errors

<a name='battery'/>
### Power and Battery

Power for the device comes from a Adafruit PowerBoost 500C and a 3.7v @ 3000 mA/h battery pack 

[[images/powerboost_500c.jpg]]

There's a little bit of a circuit to make the shutdown and power off work, and you need to follow the instructions on the [Getting Started] (https://github.com/uncle-muddy/featherPay/wiki/Getting-Started#power)page to get the scripts running.

[[images/pipower_diagram.png]]
