`opkg update && opkg install speedtest-net`

Dependencies: `busybox` ( >= **1.31.1-178** )

Files included: `speedtest-net.sh`

GUI section: `Networking`

Nvram variables: `none`

[**Usage**](https://github.com/negan07/ancistrus/wiki/speedtest-net-package#usage)

Docs:

[https://www.speedtest.net/apps/cli](https://www.speedtest.net/apps/cli)

## **speedtest-net.sh**
Automate execution of `speedtest` .

[https://www.speedtest.net](https://www.speedtest.net)

License: 

[https://www.speedtest.net/about/eula](https://www.speedtest.net/about/eula)

[https://www.speedtest.net/about/terms](https://www.speedtest.net/about/terms)

[https://www.speedtest.net/about/privacy](https://www.speedtest.net/about/privacy)

The script downloads all the necessary files needed to execute `speedtest` and run it accepting **EULA** & **Privacy** license agreements if needed.

All the files are downloaded into temporary ramfs and they are deleted after reboot or poweroff.

This script should be executed from web **GUI** accepting **EULA** & **Privacy** license agreements on the related webpage.

## **Usage**
    speedtest-net.sh (<...> ... <...>)

`Options (if present):`

`<...>` parameters are optional and appended to the basic `speedtest` command & parameters. 

Type: `/tmp/speedtest -h` ( `speedtest-net.sh -h` ) to see all the parameters available.

## **Select Rate unit Speed per second**
**GUI**: select the Speed Rate unit of measurement, according with network performance.

**Decimal bits (Mbps)** auto-scaled prefix, **bits** per second ( `/tmp/speedtest -a` )

**Decimal bytes (MB/s)** auto-scaled prefix, **bytes** per second ( `/tmp/speedtest -A` )

**Binary bits (Mibps)** auto-scaled prefix, **bits** per second ( `/tmp/speedtest -b` )

**Binary bytes (MiB/s)** auto-scaled prefix, **bytes** per second ( `/tmp/speedtest -B` )

## **Use a specific Server**
Specify a server ID number from one of the nearest available on the list.

Type: `/tmp/speedtest -L` to show the nearest server list; then type: `/tmp/speedtest -s <servid_num>` .

**GUI**: click `List Servers` then type the server ID number in the related text box then click `Speed Test` .