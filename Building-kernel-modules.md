This page details how to build kernel loadable modules.  

#### Install gcc version 4.7
Use the same version of gcc that was used to build the kernel.

Version used to build the kernel
```text
$ cat /proc/version
Linux version 3.10.32+ (pi@raspi2) (gcc version 4.7.1 20120402 (prerelease) (crosstool-NG 1.15.2) ) #2 PREEMPT Fri Mar 7 01:33:27 CET 2014
```

Current gcc version
```text
$ gcc --version | grep gcc
gcc (Debian 4.6.3-14+rpi1) 4.6.3
```

Install 4.7
```text
$ sudo apt-get install gcc-4.7 g++-4.7

$ sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.6 60 --slave /usr/bin/g++ g++ /usr/bin/g++-4.6
$ sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.7 40 --slave /usr/bin/g++ g++ /usr/bin/g++-4.7

```

Choose 4.7
```text
$ sudo update-alternatives --config gcc
There are 2 choices for the alternative gcc (providing /usr/bin/gcc).

  Selection    Path              Priority   Status
------------------------------------------------------------
* 0            /usr/bin/gcc-4.6   60        auto mode
  1            /usr/bin/gcc-4.6   60        manual mode
  2            /usr/bin/gcc-4.7   40        manual mode

Press enter to keep the current choice[*], or type selection number: 2
update-alternatives: using /usr/bin/gcc-4.7 to provide /usr/bin/gcc (gcc) in manual mode
```

Current gcc version
```text
$ gcc --version | grep gcc
gcc (Debian 4.7.2-5+rpi1) 4.7.2
```

[link](http://lektiondestages.blogspot.no/2013/05/installing-and-switching-gccg-versions.html)


#### Install kernel source

```text
# make sure there's ~700M available
$ df -h
Filesystem              Size  Used Avail Use% Mounted on
rootfs                  3.6G  2.4G 1021M  71% /

# install (this takes a while, depending on internet connection and SD card)
$ sudo /root/.rpi-firmware/extra/install_kernel_source

```


#### Example

This module is already installed. It is used here as an example.

```text
$ git clone https://github.com/notro/fbtft_tools
$ cd fbtft_tools/gpio_keys_device
$ make
make -C /lib/modules/3.10.32+/build M=/home/pi/fbtft_tools/gpio_keys_device modules
make[1]: Entering directory `/home/pi/linux-439def4b519a036cd5b12f88f7b90a4a833ffe9a'
  CC [M]  /home/pi/fbtft_tools/gpio_keys_device/gpio_keys_device.o
  Building modules, stage 2.
  MODPOST 1 modules
  CC      /home/pi/fbtft_tools/gpio_keys_device/gpio_keys_device.mod.o
  LD [M]  /home/pi/fbtft_tools/gpio_keys_device/gpio_keys_device.ko
make[1]: Leaving directory `/home/pi/linux-439def4b519a036cd5b12f88f7b90a4a833ffe9a'

$ sudo make install
make -C /lib/modules/3.10.32+/build M=/home/pi/fbtft_tools/gpio_keys_device modules_install
make[1]: Entering directory `/home/pi/linux-439def4b519a036cd5b12f88f7b90a4a833ffe9a'
  INSTALL /home/pi/fbtft_tools/gpio_keys_device/gpio_keys_device.ko
  DEPMOD  3.10.32
make[1]: Leaving directory `/home/pi/linux-439def4b519a036cd5b12f88f7b90a4a833ffe9a'

```

![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=Building-kernel-modules)