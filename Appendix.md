Placeholder for various detailed information.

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


![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=Appendix)