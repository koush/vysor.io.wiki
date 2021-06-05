Installation instructions: https://github.com/koush/vysor.io/issues/242

iOS support requires building usbmuxd from source. To do that, you'll need to build the following projects in order:

libplist libusbmuxd libimobiledevice usbmuxd

Here's a script to check them all out.

```
PROJECTS="libplist libusbmuxd libimobiledevice usbmuxd"
mkdir -p out
OUT=$PWD/out
for project in $PROJECTS
do
    git clone https://github.com/libimobiledevice/$project.git
done
```

