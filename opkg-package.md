`opkg update && opkg install opkg`

The **opkg** package utility is a lightweight package manager used to download and install the packages from one or more package repository, local or remote.

It also includes **openssl** and **curl** (router builtin) support to work also with encrypted https repositories.

With **opkg** people have the opportunity to choose what's needed for their purposes only.

Some **opkg** Docs:

[https://code.google.com/archive/p/opkg/](https://code.google.com/archive/p/opkg/)

[https://wiki.openwrt.org/doc/techref/opkg](https://wiki.openwrt.org/doc/techref/opkg)

## Libarchive
The **opkg** binary contains statically inside the **archive** lib, needed to treat the compressed archives inside **.ipk** packages.

Some **libarchive** Docs

[http://www.libarchive.org/](http://www.libarchive.org/)

## Zlib
This shared lib is needed to let the utility work with **.gz** compression format. 

Some Zlib Docs

[http://zlib.net/](http://zlib.net/)

## **Usage Methods**
### **Upgrade / Install a Package**
Install a package.

**GUI**: here's the list of the available packages. Select the package to install and click `Apply` . Then, press: `Refresh GUI` to refresh the GUI with the updated menu list.

**Console**: to install a package type:

`opkg update`

`opkg install <packagename>`

### **Force Reinstall a Package**
Install a new package or reinstall if already present: used to refresh a package with some additional new features (GUI, setup...) while mantaining the same package version number.

**GUI**: here's the list of all the available packages. Select the package to install/refresh and click `Apply` . Then, press: `Refresh GUI` to refresh the GUI with the updated menu list.

**Console**: to force-reinstall a package type:

`opkg update`

`opkg install --force-reinstall <packagename>`

### **Remove a Package**
Remove an installed package. Note that some packages are essential for the router and can't be removed.

**GUI**: here's the list of the installed packages. Select the package to remove and click `Apply` . Then, press: `Refresh GUI` to refresh the GUI with the updated menu list.

**Console**: to remove a package type:

`opkg update`

`opkg remove <packagename>`

### **Show list of Upgradable Packages**
Show the list of the upgradable packages. Note that some packages are locked for removal. In this case press [Force Reinstall a Package](https://github.com/negan07/ancistrus/wiki/opkg-package#) and select the related package.

**GUI**: here's the list of the upgradable packages. Select the package to upgrade and click `Apply` . Then, press: `Refresh GUI` to refresh the GUI with the updated menu list.

**Console**: to upgrade a package type:

`opkg update`

`opkg install <packagename>`

### **Upgrade All Installed Packages**
Upgrade all the packages at once.

**GUI**: press: `Refresh GUI` to refresh the GUI with the updated menu list.

**Console**: to upgrade the packages type:

`opkg update`

`opkg upgrade`

### **Modify opkg config**
Edit the opkg configuration file (for example to change or add a repository url, activate overlap paths, ...).

**GUI**: edit the file content then press `save` to save the edited config file.

**Console**: type:

`vi /usr/etc/opkg.conf`

press: `i` than make your own modifications then press `<ESC>` then `:wq` to save ( `:q!` to abort without saving ).

### **Clean opkg Cache**
Cleanup tmp opkg dirs & cache infos.

**Console**: to cleanup opkg cache type:

`opkg clean`

`rm -rf /tmp/opkg`