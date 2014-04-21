Placeholder for various detailed information.

* [X windows multiseat](#x-windows-multiseat)
* [Which framebuffer does X windows use?](#which-framebuffer-does-x-windows-use)
* [X windows and backlight](Appendix#x-windows-and-backlight)
* [Environment variables](Appendix#environment-variables)
* [sudo and environment variables](Appendix#sudo-and-environment-variables)
* [spidev](Appendix#spidev)
* [firstboot.sh](Appendix#firstbootsh)
* [xinput_calibrator and SwapAxes](Appendix#xinput_calibrator-and-swapaxes)
* [rpi_power_switch](Appendix#rpi_power_switch)

### X windows multiseat
It is possible to have two X windows sessions, on the LCD and on HDMI, at the same time.

However there is currently a problem with input devices (no sharing):
* startx first on HDMI and then on TFT: TFT takes the input devices
```text
startx -- -layout HDMI &
startx -- -layout TFT &
```
* startx first on TFT and then on HDMI: HDMI takes input devices and TFT goes black
```text
startx -- -layout TFT &
startx -- -layout HDMI &
```

/etc/X11/xorg.conf.d/50-fbtft.conf
```text
# FBTFT xorg config file
#
# startx -- -layout TFT
# startx -- -layout HDMI
#
# When not specifying the layout, the first is used: TFT
#

Section "ServerLayout"
	Identifier "TFT"
	Screen 0 "ScreenTFT"
EndSection

Section "ServerLayout"
	Identifier "HDMI"
	Screen 0 "ScreenHDMI"
EndSection

Section "Screen"
	Identifier "ScreenHDMI"
	Monitor "MonitorHDMI"
	Device "DeviceHDMI"
Endsection

Section "Screen"
	Identifier "ScreenTFT"
	Monitor "MonitorTFT"
	Device "DeviceTFT"
Endsection

Section "Monitor"
	Identifier "MonitorHDMI"
Endsection

Section "Monitor"
	Identifier "MonitorTFT"
Endsection

Section "Device"
	Identifier "DeviceHDMI"
	Driver "fbturbo"
	Option "fbdev" "/dev/fb0"
	Option "SwapbuffersWait" "true"
EndSection

Section "Device"
	Identifier "DeviceTFT"
	Option "fbdev" "/dev/fb1"
EndSection
```

Links:
* http://wiki.gentoo.org/wiki/Multiseat
* https://wiki.archlinux.org/index.php/xorg_multiseat
* https://fedoraproject.org/wiki/Input_device_configuration
* http://en.wikibooks.org/wiki/Multiseat_Configuration/evdev
* [man xorg.conf](http://www.x.org/archive/X11R7.7/doc/man/man5/xorg.conf.5.xhtml)
* [Build a Six-headed, Six-user Linux System](http://linuxgazette.net/124/smith.html)
* [Multiseat and LightDM](http://askubuntu.com/questions/86031/how-to-set-up-a-multiseat-system?rq=1)


### Which framebuffer does X windows use?
Order of precedence:
* [XF86Config](http://en.wikipedia.org/wiki/XF86Config) 'fbdev' option (set in */usr/share/X11/xorg.conf.d/99-fbturbo.conf*)  
  /etc/X11/xorg.conf.d/  
  /usr/share/X11/xorg.conf.d/
* FRAMEBUFFER environment variable (set in */etc/profile.d/framebuffer.sh*)
* /dev/fb0

Source code grep for */dev/fb0*:
```text
xorg-server-1.15.0/hw/xfree86/fbdevhw/fbdevhw.c:            dev = "/dev/fb0";
xorg-server-1.15.0/hw/kdrive/fbdev/fbdev.c:        fbdevDevicePath = "/dev/fb0";
xorg-server-1.15.0/hw/kdrive/fbdev/fbinit.c:        ("-fb path         Framebuffer device to use. Defaults to /dev/fb0\n");
```

[xorg/xserver/tree/hw/xfree86/fbdevhw/fbdevhw.c](http://cgit.freedesktop.org/xorg/xserver/tree/hw/xfree86/fbdevhw/fbdevhw.c?h=xgl-0-0-1&=switch)
```c
static int
fbdev_open(int scrnIndex, char *dev, char** namep)
{
	struct	fb_fix_screeninfo fix;
	int    fd;

	/* try argument (from XF86Config) first */
	if (dev) {
	    fd = open(dev,O_RDWR,0);
	} else {
	    /* second: environment variable */
	    dev = getenv("FRAMEBUFFER");
	    if ((NULL == dev) || ((fd = open(dev,O_RDWR,0)) == -1)) {
		/* last try: default device */
		dev = "/dev/fb0";
		fd = open(dev,O_RDWR,0);
	    }
	}
```
Source code browser: http://sourcecodebrowser.com/xorg-server/1.12.1/fbdevhw_8c.html

### X windows and backlight

X windows can't turn off the backlight on fbdev displays.

* http://www.shallowsky.com/linux/x-screen-blanking.html
* https://wiki.archlinux.org/index.php/backlight
* http://en.wikipedia.org/wiki/VESA_Display_Power_Management_Signaling

xbacklight
```text
$ sudo apt-get install xbacklight
$ DISPLAY=:0 xbacklight -get
No outputs have backlight property
```
[xorg/app/xbacklight/tree/xbacklight.c](http://cgit.freedesktop.org/xorg/app/xbacklight/tree/xbacklight.c)
```c
    backlight_cookie[0] = xcb_intern_atom (conn, 1, strlen("Backlight"), "Backlight");
    backlight_cookie[1] = xcb_intern_atom (conn, 1, strlen("BACKLIGHT"), "BACKLIGHT");

    backlight_reply = xcb_intern_atom_reply (conn, backlight_cookie[0], &error);
    backlight_new = backlight_reply->atom;

    backlight_reply = xcb_intern_atom_reply (conn, backlight_cookie[1], &error);
    backlight_legacy = backlight_reply->atom;

    if (backlight_new == XCB_NONE && backlight_legacy == XCB_NONE) {
	fprintf (stderr, "No outputs have backlight property\n");
	exit (1);
    }
```
Is this the code that should have implemented the 'Backlight' property in our case?  
http://cgit.freedesktop.org/xorg/driver/xf86-video-fbdev/tree/src/fbdev.c


[PATCH 2/2] radeon: add libbacklight support.
* http://lists.x.org/archives/xorg-driver-ati/2013-June/024787.html
* http://cgit.freedesktop.org/libbacklight/tree/libbacklight.c


### Environment variables
The FBTFT image exports several touch and framebuffer related environment variables.  
They are set with files in the [/etc/profile.d](http://bash.cyberciti.biz/guide//etc/profile.d) directory.  
Show variables with:
```text
env
```


### sudo and environment variables
By default [sudo](http://linux.die.net/man/8/sudo) only lets through a couple of enviroment variables to the executed program.  
The FBTFT image lets through some more variables using files in the */etc/sudoers.d* directory.  
Show the effective variables with:
```text
sudo env
```


### spidev
Enable spidev for userspace SPI access. This can only be done on shields without a touch controller, as the Pi only has 2 available chip selects. Or disable touch by removing it from /etc/modules.
```text
sudo modprobe spi-config devices=bus=0:cs=1:modalias=spidev:speed=500000

dmesg | tail
[ 7721.899378] spi_config_register: device description: bus=0:cs=1:modalias=spidev:speed=500000
[ 7721.899471]  spi_config_match_cs: SPI0: check CS=0 to be 1
[ 7721.903949] spi_config_register:spi0.1: registering modalias=spidev with max_speed_hz=500000 mode=0 and no interrupt

ls -l /dev/spi*
crw-rw---T 1 root spi 153, 0 Jan 27 20:43 /dev/spidev0.1
```


### firstboot.sh
/boot/firstboot.sh is executed on the first boot if it exists. It is run from /etc/rc.local


### xinput_calibrator and SwapAxes
xinput_calibrator seem to have problems when the touchpanel is rotated 90 degrees left or right.  
That's why a workaround is used to swap axes before running the program. This is done in /etc/X11/xorg.conf.d/99-calibration.conf


### rpi_power_switch
This module by Adafruit provides support for a Power on/off button.  
Add to /etc/modules
```text
rpi_power_switch gpio_pin=23 mode=0
```
Source code: https://github.com/notro/fbtft_tools/blob/master/rpi_power_switch/rpi_power_switch.c  
Adafruit tutorial: [Tactile switch as power button](http://learn.adafruit.com/adafruit-pitft-28-inch-resistive-touchscreen-display-raspberry-pi?view=all#tactile-switch-as-power-button)


![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=Appendix)