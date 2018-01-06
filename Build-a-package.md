After creating an app, `make ipk` will compile all work apps and create .ipk packages ready to install.

_It is assumed that all the original Source apps from netgear own firmware sources have been already compiled before._

This because some work apps may require shared libraries present on the firmware, like openssl and curl and they must be present to be linked.

## Some opkg documentation urls:

### https://wiki.openwrt.org/doc/techref/opkg

### http://buffalo.nas-central.org/wiki/Construct_ipkg_packages_(for_developers)

### http://www.jumpnowtek.com/yocto/Managing-a-private-opkg-repository.html
