`opkg update && opkg install minidlna`

Dependencies: `zlib, libiconv, ancistrus-core`

Binaries included: `minidlna` (embedding static libs: `ffmpeg,sqlite3,id3tag,exif,jpeg,ogg,vorbis,flac` )

Config files: `/etc/minidlna.conf` (generated at startup)

GUI section: `Storage`

Usage:

    rc_minidlna < start restart startforced restartforced stop dbregen dbclear dbpurge showlog clearlog > (<debug>)

## **Nvram variables:**
`media_server_enable = 0|1 (0)`

`media_server_name (ReadyDLNA)`

`media_server_port = <1-65534> (8200)`

`media_server_notify_int = <10|30|60|120|180|300|600|900|1800|3600> (30)`

`media_server_inotify = 0|1 (1)`

`media_server_strictdlna = 0|1 (0)`

`media_server_subtitles = 0|1 (1)`

`media_server_thumbnails = 0|1 (1)`

`media_server_only_filenames = 0|1 (0)`

`tivo_enable = 0|1 (0)`

`media_server_loglevel = <off|fatal|error|warn|info|debug> (info)`

`media_server_paths (/mnt/shares)`

## **Tested clients**
`VLC Player (Android Pie, fireOS), webOS, Tizen, VIDAA, Smarthub`

## **Docs:** 
[**MINIDLNA**](http://minidlna.sourceforge.net/)

[**Archlinux Wiki**](https://wiki.archlinux.org/index.php/ReadyMedia)

# **Mediaserver MINIDLNA**
Minidlna is a **DLNA** (_Digital Living Network Alliance_)/**UPnP** (_Universal Plug & Play_) server, useful to connect media devices to router hdd storages.

## **Minidlna**

## **Dlna Server Port**

## **Notify Interval**

## **Automatic Content Scan**

## **Strict DLNA Protocol**

## **subtitles-support-on-unknown-clients**

## **artwork-metadata-thumbnails**

## **native-filenames**

## **tivo-support**

## **log-verbosity-level**

## **select-media-directories**