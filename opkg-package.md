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

**Libarchive** in turn contains statically inside the **zlib** lib needed to let the utility work with **.gz** compression format. 

Some Zlib Docs

[http://zlib.net/](http://zlib.net/)