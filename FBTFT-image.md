This wiki page holds information about the FBTFT images for the Raspberry Pi.

* [Touchpanel calibration](FBTFT-image#wiki-touchpanel-calibration)
* [Q&A](FBTFT-image#wiki-qa)
* [Console](FBTFT-image#wiki-console)
* [X windows](FBTFT-image#wiki-x-windows)
* [Backlight](FBTFT-image#wiki-backlight)
* [fbcp](FBTFT-image#wiki-fbcp---framebuffer-copy)
* [Adafruit Camera app](FBTFT-image#wiki-adafruit-camera-app)
* [Bootsplash](FBTFT-image#wiki-bootsplash)
* [GPIO keyboard](GPIO-keyboard)
* [Build kernel modules](Building-kernel-modules)
* [Appendix](Appendix)
* [Main FBTFT wiki](https://github.com/notro/fbtft/wiki)
* [Changelog](FBTFT-image#wiki-changelog)


### First boot
Video: [Watterott RPi-Display first boot with FBTFT image](http://youtu.be/k6j5zECDeQ4)

On first boot, the filesystem will be expanded to fill the entire SD-card. This triggers a reboot.

On the regular Rasbian release, *raspi-config* is started automatically on the console. This image has turned off that feature.  
*raspi-config* is made for larger screens, so it doesn't fit these small LCD displays.  
It's best to connect to the Pi with SSH, and run raspi-config from there ([putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) can be used on Windows).

When networked, the IP address is shown after boot:
```text
My IP address is 192.168.1.100

Raspbian GNU/Linux 7 raspberrypi tty1

raspberrypi login:

```

### Touchpanel calibration
The touchpanel needs calibration to be precise. On the first start of X-windows, a calibration window will be shown.  
Use a stylus to touch the  points shown.
```text
# no need to specify FRAMEBUFFER
# sudo is only needed when doing calibration
sudo startx
```

Some applications like PyGame, uses tslib for touch support.
```text
sudo ts_calibrate
```
Test tslib  
```text
sudo ts_test
```


### Q&A
* **How do I change the display rotation?**  
  In /boot/cmdline.txt change *fbtft_device.rotate* (0,90,180,270)  
  If using touchpanel and rotation is changed 90 degrees to the left or right, remember to flip the value of SwapAxes (0/1) in /etc/X11/xorg.conf.d/99-calibration.conf. Recalibration is also needed.

* **How to I recalibrate the touchpanel for X windows?**  
  Delete */etc/pointercal.xinput*, and then startx

* **Why does the backlight turn off after 30 minutes?**  
  It is console blanking ([more](FBTFT-image#wiki-console))

* **How do I switch the console back to HDMI?**  
  ```con2fbmap 1 0``` ([more](https://github.com/notro/fbtft/wiki/Framebuffer-use#console))  
  Do it permanently: remove *fbcon=map* from */boot/cmdline.txt*

* **How do I increase the framerate?**  
  Add to /boot/cmdline.txt: ```fbtft_device.speed=48000000 fbtft_device.fps=50``` ([details](https://github.com/notro/fbtft/wiki/Performance))  
  This is the default on hy28b.

* **How do I enable FBTFT driver debug output?**  
  In /boot/cmdline.txt change *fbtft.debug* ([more](https://github.com/notro/fbtft/wiki/Debug))  
  Example: Want to see fps numbers which is bit 5, running ```echo $((1<<5))``` gives *fbtft.debug=32*

* **How is this image made?**  
  Using [fbtft-spindle](https://github.com/notro/fbtft-spindle/wiki)

* **How do I disable the filesystem expansion?**  
  Before the first boot, remove the file *firstboot.sh* from the boot partition

* **How can I update the kernel?**  
  ```sudo rpi-update``` (the correct environment variables are already set: *sudo env | egrep "REPO_URI|BRANCH"*)  

  **2015-02-23** There will be no more updates to the builtin kernel. Remove BRANCH from /etc/profile.d/rpi-update.sh and login/logout for rpi-update to get the Device Tree kernel ([how to use](https://github.com/notro/fbtft/wiki#install)).

* **How do I enable X windows to start automatically on boot?**  
  Use **raspi-config** menu choice: *Enable Boot to Desktop/Scratch -> Desktop*

* **How can I have X windows on both HDMI and the LCD?**  
  See: [X windows multiseat](Appendix#x-windows-multiseat)


### Known issues

* startx must be run as root for the calibration script to store the calibration data

### Console

#### Applications
Play movies
```text
sudo apt-get install -y mplayer
wget http://fredrik.hubbe.net/plugger/test.mpg

mplayer -nolirc -vo fbdev2:/dev/fb1 -vf scale=320:-3 test.mpg
```
Image viewer
```text
sudo apt-get -y install fbi
wget http://art110.wikispaces.com/file/view/Mystery-100x100.jpg/30649064/Mystery-100x100.jpg

sudo fbi -d /dev/fb1 -T 1 -noverbose -a Mystery-100x100.jpg
```

```text
```

#### Font
The boot console font can be changed in /boot/cmdline.txt
```text
fbcon=font:ProFont6x11
```
Choices: MINI4x6, VGA8x8, Acorn8x8, PEARL8x8, ProFont6x11, 7x14, VGA8x16, SUN8x16, 10x18, SUN12x22

#### Blanking
By default the console goes blank and turns off backlight after 30 minutes.  
This is set in _/etc/kbd/config_:
```text
BLANK_TIME=30
```
Setting it to zero disables blanking.  
Note: When using Plymouth this doesn't work. Use the kernel command line parameter *consoleblank=* (Plymouth switches the boot console to a virtual console, and the *setterm -blank* command from /etc/init.d/kbd is applied to that console)

Change temporarily:
 * From console: ```setterm -blank 1```
 * From SSH: ```sudo sh -c "TERM=linux setterm -blank 1 >/dev/tty0"```

Show current value (in seconds)
```text
cat /sys/module/kernel/parameters/consoleblank
1800
```
Links:
* http://www.mjmwired.net/kernel/Documentation/fb/fbcon.txt
* http://superuser.com/questions/152347/change-linux-console-screen-blanking-behavior


### X windows
#### Blanking
By default X windows blanks the display after 10 minutes.  
It does not turn of the backlight ([workaround](https://github.com/notro/fbtft-spindle/wiki/Appendix#x-windows-backlight-script)).

To turn off blanking ([source](http://www.raspberrypi.org/phpBB3/viewtopic.php?f=91&t=57552)):
```text
sudo apt-get install x11-xserver-utils
```
add to /etc/xdg/lxsession/LXDE/autostart
```text
@xset s off
@xset -dpms
@xset s noblank
```


### fbcp - Framebuffer copy
By mirroring ```/dev/fb0``` onto ```/dev/fb1```, we can take advantage of the GPU for hardware accelerated video playback ([more](https://github.com/notro/fbtft/wiki/Framebuffer-use#framebuffer-mirroring)).

Start
```text
# We need to switch the console to fb0 first
con2fbmap 1 0
sudo service fbcp start
```
Play video on /dev/fb0, which will also show up on /dev/fb1
```text
# Big Buck Bunny
wget http://download.blender.org/peach/bigbuckbunny_movies/big_buck_bunny_480p_surround-fix.avi
omxplayer big_buck_bunny_480p_surround-fix.avi
```
Stop
```text
sudo service fbcp stop
```
Enable automatic startup
```text
# remove from /boot/cmdline.txt: fbcon=map:10

sudo update-rc.d fbcp defaults
```
Disable automatic startup
```text
sudo update-rc.d fbcp remove
```
To remove the border on fb1, add this to /boot/config.txt
```text
disable_overscan=1
```


### Backlight
Backlight is controlled by the backlight subsystem.  
```text
# Turn off backlight
echo 1 | sudo tee /sys/class/backlight/*/bl_power

# Turn on backlight
echo 0 | sudo tee /sys/class/backlight/*/bl_power
```

Since there is no PWM kernel driver for the Raspberry Pi, brightness can't be controlled the usual way.  
For displays that control backlight with GPIO18, a work around is to use the *gpio* utility to set this pin in PWM mode.  
Note: This will mess up audio in one of the channels.

```text
# set gpio18 pin in PWM mode
gpio -g mode 18 pwm

# values: 0-1023
gpio -g pwm 18 200
```


### Adafruit Camera app
If you have the Pi camera, you can turn your Raspberry Pi into a simple point-and-shoot digital camera.

Enable camera
```text
sudo raspi-config
```
Calibrate if you haven't done so already
```text
sudo ts_calibrate
```
Install picamera version 0.8
```text
sudo pip install picamera==0.8
```
Install the Adafruit camera app
```text
wget https://github.com/adafruit/adafruit-pi-cam/archive/master.zip
unzip master.zip
```
Run it
```text
cd adafruit-pi-cam-master
sudo python cam.py
```

Links:
* http://learn.adafruit.com/diy-wifi-raspberry-pi-touch-cam?view=all
* https://github.com/adafruit/adafruit-pi-cam



### Bootsplash

[Bootsplash](http://en.wikipedia.org/wiki/Bootsplash) is a term for a graphical representation of the boot process of the operating system.


#### Using Plymouth

[Plymouth](http://www.freedesktop.org/wiki/Software/Plymouth/) is an application that runs very early in the boot process (even before the root filesystem is mounted) that provides a graphical boot animation while the boot process happens in the background.

Install
```text
sudo apt-get install plymouth-drm

echo "export FRAMEBUFFER=/dev/fb1" | sudo tee /etc/initramfs-tools/conf.d/fb1
# Some themes to try: adapiluv, joy, fade-in
sudo plymouth-set-default-theme adapiluv

sudo update-initramfs -c -k $(uname -r)
```
The bootloader has to be told to pass this initramfs to the kernel
```text
sudo nano /boot/config.txt
```
add 
```text
initramfs initrd.img-X.XX.XX+

```
Use the filename reported by the *update-initramfs* command.

Enable plymouth
```text
sudo nano /boot/cmdline.txt
```
add to the beginning of the line (plymouthd can only read the first 512 bytes of the Linux kernel command line which can hold 1024 bytes)
```text
splash quiet plymouth.ignore-serial-consoles
```
Reboot to see it work.  
Use the ESC key to toggle between graphics and boot messages.

Change theme
```text
plymouth-set-default-theme --list

# set theme and rebuild initrd
sudo plymouth-set-default-theme -R <theme>

sudo reboot
```

Disable plymouth  
At a minimum, remove 'splash' from /boot/cmdline.txt  
Then remove 'quiet plymouth.ignore-serial-consoles' from /boot/cmdline.txt and 'initramfs' from /boot/config.txt to be fully restored.

Some more details: [Bootsplash](Bootsplash)

##### Get rid of the console message: Loading, please wait...
If there are no errors, this will give no console output before the graphics is loaded.
```text
sudo nano /usr/share/initramfs-tools/init
```
disable
```text
#echo "Loading, please wait..."
```
Update initramfs
```text
sudo update-initramfs -u
sudo reboot
```


##### Simple example theme: pi
[![Raspberry-Pi-logo](http://tronnes.org/tools/imgresize.php?height=50&width=1000&url=http://wiki.openelec.tv/images/b/be/Raspberry-Pi-logo.jpg)](http://wiki.openelec.tv/images/b/be/Raspberry-Pi-logo.jpg)  
Here's a simple theme only using an image and nothing else.  
It's assumed that another Plymouth theme is tested and working.  

Make theme directory
```text
sudo mkdir /usr/share/plymouth/themes/pi
```
Add config file
```text
sudo nano /usr/share/plymouth/themes/pi/pi.plymouth
```
contents
```text
[Plymouth Theme]
Name=pi theme
Description=Raspberry Pi theme
ModuleName=script

[script]
ImageDir=/usr/share/plymouth/themes/pi
ScriptFile=/usr/share/plymouth/themes/pi/pi.script
```
Add script file
```text
sudo nano /usr/share/plymouth/themes/pi/pi.script
```
contents
```text
# only PNG is supported
pi_image = Image("Raspi_Colour_R.png");

screen_ratio = Window.GetHeight() / Window.GetWidth();
pi_image_ratio = pi_image.GetHeight() / pi_image.GetWidth();

if (screen_ratio > pi_image_ratio)
  {  # Screen ratio is taller than image ratio, we will match the screen width
     scale_factor =  Window.GetWidth() / pi_image.GetWidth();
  }
else
  {  # Screen ratio is wider than image ratio, we will match the screen height
     scale_factor =  Window.GetHeight() / pi_image.GetHeight();
  }

scaled_pi_image = pi_image.Scale(pi_image.GetWidth()  * scale_factor, pi_image.GetHeight() * scale_factor);
pi_sprite = Sprite(scaled_pi_image);

# Place in the centre
pi_sprite.SetX(Window.GetWidth()  / 2 - scaled_pi_image.GetWidth () / 2);
pi_sprite.SetY(Window.GetHeight() / 2 - scaled_pi_image.GetHeight() / 2);
```
Add image
```text
sudo wget -O /usr/share/plymouth/themes/pi/Raspi_Colour_R.png http://www.raspberrypi.org/wp-content/uploads/2012/03/Raspi_Colour_R.png
```
Enable this theme
```text
sudo plymouth-set-default-theme pi
```

Test the theme  
In one SSH session start Plymouth daemon in debug mode. Errors is logged to a file.
```text
sudo plymouthd --no-daemon --debug --debug-file=/var/log/plymouthd.log
```
In another SSH session control the daemon
```text
sudo plymouth --show-splash
sudo plymouth --quit
```

Remember to rebuild initrd before trying it for real
```text
sudo plymouth-set-default-theme -R pi
sudo reboot
```

Plymouth theming guide [part 1](http://brej.org/blog/?p=158), [part 2](http://brej.org/blog/?p=174), [part 3](http://brej.org/blog/?p=197), [part 4](http://brej.org/blog/?p=238), [scripts](http://www.freedesktop.org/wiki/Software/Plymouth/Scripts/)


#### Using fbi after the filesystem is mounted
This is a quick and dirty solution for an unanimated custom splash screen during boot ([source](http://www.edv-huber.com/index.php/problemloesungen/15-custom-splash-screen-for-raspberry-pi-raspbian)).

Install [fbi](http://manpages.ubuntu.com/manpages/gutsy/man1/fbi.1.html)
```text
sudo apt-get install fbi
```
Get an image and test
```text
wget http://adafruit-download.s3.amazonaws.com/adapiluv320x240.jpg
sudo fbi -vt 2 -d /dev/fb1 -noverbose -autozoom adapiluv320x240.jpg
```

Make startup script
```text
sudo nano /etc/init.d/asplashscreen
```
content
```text
#! /bin/sh
### BEGIN INIT INFO
# Provides:          asplashscreen
# Required-Start:
# Required-Stop:
# Should-Start:      
# Default-Start:     S
# Default-Stop:
# Short-Description: Show custom splashscreen
# Description:       Show custom splashscreen
### END INIT INFO


do_start () {

    /usr/bin/fbi -T 1 -noverbose -a /etc/splash.jpg
    exit 0
}

case "$1" in
  start|"")
    do_start
    ;;
  restart|reload|force-reload)
    echo "Error: argument '$1' not supported" >&2
    exit 3
    ;;
  stop)
    killall fbi
    ;;
  status)
    exit 0
    ;;
  *)
    echo "Usage: asplashscreen [start|stop]" >&2
    exit 3
    ;;
esac

:
```
make executable
```text
sudo chmod a+x /etc/init.d/asplashscreen
```

Copy image
```text
sudo cp adapiluv320x240.jpg /etc/splash.jpg
```

Test from SSH session
```text
sudo service asplashscreen start

sudo service asplashscreen stop
```

Enable
```text
# add to /boot/cmdline.txt: quiet

sudo insserv /etc/init.d/asplashscreen
sudo reboot
```

When the display disappears and goes black, press Ctrl-F3 then Ctrl-F1 to get to the login screen.
I haven't found a way around this.

Disable
```text
sudo insserv /etc/init.d/asplashscreen -r
```


#### Showing a movie during boot

http://blog.sheasilverman.com/2013/09/adding-a-startup-movie-to-your-raspberry-pi/


### Changelog

**2014-06-20-wheezy-raspbian-2014-07-25-fbtft-**
* FBTFT kernel 2014-06-14 (3.12.21+)
* Add [xstroke](http://ozzmaker.com/2014/06/17/raspberry-pi-with-stroke-and-gesture-recognition/) gesture recognition
* Add [matchbox-keyboard](http://ozzmaker.com/2014/06/30/virtual-keyboard-for-the-raspberry-pi/)
* Remove FRAMEBUFFER=/dev/fb1 environment variable. Already set in /usr/share/X11/xorg.conf.d/99-fbturbo.conf.
* Add [rpi-source](https://github.com/notro/rpi-source/wiki)
* [Fix](https://github.com/notro/fbtft-spindle/commit/d46631b3392b1f7f853980da02b52e590cb2718c) [issue 105](https://github.com/notro/fbtft/issues/105) (SDL_MOUSEDEV)

**2014-01-07-wheezy-raspbian-2014-03-12-fbtft-**
* Touchpanel xy axes swapping is moved to */etc/X11/xorg.conf.d/99-calibration.conf*
* Remove FRAMEBUFFER env var. X windows relies on the [fbdev](Appendix#which-framebuffer-does-x-windows-use) option value to know which framebuffer to use.
* Firstboot filesystem expansion code is moved to /boot/firstboot.sh
* The latest kernel has a helper script for installing the kernel source
* ts_test is updated and includes a Quit button.  
  Previously ts_test could not be stopped when started from the console (Ctrl-C doesn't work).

**2014-01-07-wheezy-raspbian-2014-02-03-fbtft-**
* Add tslib
* Add xinput_calibrator
* Add WiringPi
* Add fbcp
* Add adapiluv plymouth theme
* Expand fs on first boot
* Set /dev/fb1 as default for X and tslib
* Enable touch calibration on first startx
* Add udev rule for /dev/input/touchscreen
* Add SDL_ env variables


Previous releases was identical to Raspian except for the kernel.