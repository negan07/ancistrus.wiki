`opkg update && opkg install minidlna`

Dependencies: `zlib, libiconv, ancistrus-core`

Binaries included: `minidlna` (embedding static libs: `ffmpeg,sqlite3,id3tag,exif,jpeg,ogg,vorbis,flac` )

Config files: `/etc/minidlna.conf` (generated at startup)

GUI section: `Storage`

## **Tested clients**
`VLC Player (Android Pie, fireOS), webOS, Tizen, VIDAA, Smarthub`

## **Docs:** 
[**MINIDLNA**](http://minidlna.sourceforge.net/)

[**Archlinux Wiki**](https://wiki.archlinux.org/index.php/ReadyMedia)

## **Usage**:

    rc_mediaserver < start restart startforced restartforced startorig stop dbregen dbclear dbpurge showlog clearlog * > (<debug>)

**rc mediaserver start|restart|dbregen** - Stop, create minidlna config file and start **minidlna** mediaserver (if DLNA mediaserver is enabled). Used also to regenerate media database & artwork thumbnails.

**rc mediaserver startforced|restartforced** - Stop and start minidlna anyway without checking `media_server_enable` nvram setting.

**rc mediaserver startorig** - Start minidlna with original settings.

**rc mediaserver stop** - Stop media server.

**rc mediaserver dbclear** - Clear generated media database & artwork thumbnails.

**rc mediaserver dbpurge** - Delete all minidlna related database, artwork thumbnails dir & log file.

**rc mediaserver showlog** - Show media server log events file.

**rc mediaserver clearlog** - Clear media server log events file.

**rc mediaserver *** - For original service parameters usage only.

### **Debug**
Run **minidlna** in foreground mode showing all pedantic messages on console screen for debug purpose usage. Press _Ctrl+C_ to terminate.

### **Web GUI Buttons**
Click `Cancel` to discard changes.

Click `Show Server Status` to display minidlna's own server status recap webpage (Stats, clients connected, open connections).

Click `Show Log` to show media server log events file (`rc mediaserver showlog`).

Click `Delete Log` to clear media server log events file (`rc mediaserver clearlog`).

Click `Rescan Media Files` to regenerate media database & artwork thumbnails (`rc mediaserver dbregen`).

Click `Apply` to save settings, apply changes & restart minidlna mediaserver. (`rc mediaserver start`)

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

# **Mediaserver MINIDLNA**
Minidlna is a **DLNA** (_Digital Living Network Alliance_)/**UPnP** (_Universal Plug & Play_) server, useful to connect media devices to router hdd storage.

## **Minidlna**
**GUI**

To enable **minidlna** mediaserver tick/untick **Enable DLNA Media Server** then click **Apply** .

**CONSOLE**

To Enable service type:

`nvram set media_server_enable=1`

Then restart daemon typing:

`rc mediaserver start`

To Disable service type:

`nvram set media_server_enable=0`

`rc mediaserver stop`

# **Minidlna SETTINGS**

## **Media Server Name**
Set this to customize the name that shows up on the DLNA clients.

**GUI**

Enter the desired DLNA server name on the related `Media Server Name` box then Click: `Apply` .

**CONSOLE**

To setup, for example, `OWNDLNASERVERNAME` as media server friendly name, type:

`nvram set media_server_name=OWNDLNASERVERNAME`

Apply modifications, typing:

`rc mediaserver start`

Revert to default typing:

`nvram unset media_server_name`

Apply modifications, typing:

`rc mediaserver start`

## **DLNA Server Port**
Port used for **HTTP** (descriptions, **SOAP**, media transfer) traffic.
Note that changing this value from the default one may brings collateral effects on some clients.

**GUI**

Enter the `DLNA Server Port` then click: `Apply` .

**CONSOLE**

To change the server port type:

`nvram set media_server_port=<1-65534>`

Apply modifications, typing:

`rc mediaserver start`

Revert to default typing:

`nvram unset media_server_port`

Apply modifications, typing:

`rc mediaserver start`

## **Notify Interval**
**GUI**

**CONSOLE**

## **Max Connections Number**
**GUI**

**CONSOLE**

## **Automatic Content Scan**
**GUI**

**CONSOLE**

## **Strict DLNA Protocol**
**GUI**

**CONSOLE**

## **Subtitles support on unknown clients**
**GUI**

**CONSOLE**

## **Artwork metadata thumbnails**
**GUI**

**CONSOLE**

## **Native filenames**
**GUI**

**CONSOLE**

## **TiVo support**
**GUI**

**CONSOLE**

## **Log verbosity level**
**GUI**

**CONSOLE**

## **Select Media Directories**
**GUI**

**CONSOLE**
