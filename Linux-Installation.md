Installation instructions: https://github.com/koush/vysor.io/issues/242

# iOS Mirroring 

iOS support requires building [usbmuxd](https://github.com/libimobiledevice/usbmuxd) from source. To do that, you'll need to build the following projects in order:

1. libplist
1. libusbmuxd
1. libimobiledevice
1. usbmuxd

Here's a script to check them all out:

```
sudo apt-get install libtool autogen cython libssl-dev libusb-1.0.0

PROJECTS="libplist libusbmuxd libimobiledevice"
for project in $PROJECTS
do
    git clone https://github.com/libimobiledevice/$project.git
done
# forked usbmuxd
git clone https://github.com/koush/usbmuxd.git
```

Go into each project directory, then run:

```
./autogen.sh && make -j8
sudo make install
```

# Virtual Camera

Vysor's virtual camera needs ffmpeg and Video4Linux (v4l2) to be installed.


```bash
sudo apt install v4l2loopback-dkms v4l-utils ffmpeg
sudo modprobe v4l2loopback devices=2 exclusive_caps=1
# this may error out with:
# $ modprobe: ERROR: could not insert 'v4l2loopback': Bad address
```

If the v4l2loopback installation fails, you may need to uninstall and reinstall from source:

```bash
# if it does error out, uninstall it and reinstall from source:
sudo apt remove v4l2loopback-dkms
git clone https://github.com/umlaeute/v4l2loopback.git
cd v4l2loopback
make
sudo make install
# try again
sudo modprobe v4l2loopback devices=2 exclusive_caps=1
```

**The v412loopback kernel module will need to be set up to automatically load on boot or manual modprobe will be necessary every reboot.** [Instructions](https://askubuntu.com/questions/1245212/how-do-i-automatically-run-modprobe-v4l2loopback-on-boot) here.
