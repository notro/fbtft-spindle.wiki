Placeholder for various detailed information.

### Which framebuffer does X windows use?
Order of precedence:
* [XF86Config](http://en.wikipedia.org/wiki/XF86Config) 'fbdev' option  
  /etc/X11/xorg.conf.d/  
  /usr/share/X11/xorg.conf.d/
* FRAMEBUFFER environment variable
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


![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=Appendix)