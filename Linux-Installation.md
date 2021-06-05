Installation instructions: https://github.com/koush/vysor.io/issues/242

iOS support requires building [usbmuxd](https://github.com/libimobiledevice/usbmuxd) from source. To do that, you'll need to build the following projects in order:

1. libplist
1. libusbmuxd
1. libimobiledevice
1. usbmuxd

Here's a script to check them all out:

```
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