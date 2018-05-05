`opkg update && opkg install network-test`

Dependencies: `none`

Files included: `network-test.sh, its symlinks betterspeedtest.sh, netperfrunner.sh, netperf`

GUI section: `Networking`

Nvram variables: `none`

[**Usage**](https://github.com/negan07/ancistrus/wiki/network-test-package#usage)

Docs:

[https://github.com/richb-hanover/CeroWrtScripts](https://github.com/richb-hanover/CeroWrtScripts)

[http://www.netperf.org/](http://www.netperf.org/)

## **network-test.sh**
This script is compound of the union of 2 scripts: **betterspeedtest.sh** and **netperfrunner.sh** and it is invoked with a symlink named as each one. If no symlink is given, **betterspeedtest.sh** is run as default.

The original 2 scripts belong to CeroWrtScripts project:

**betterspeedtest.sh** (enhanced network **Speed Test**)

**Netperfrunner.sh** (enhanced network **Stress Test**)

with the internal usage of included [**Netperf**](https://hewlettpackard.github.io/netperf/) package.

## **Usage**
`[betterspeedtest.sh | netperfrunner.sh] [-4 -6] [ -H netperf-server ] [ -t duration ] [ -p host-to-ping ] [ -n simultaneous-sessions ]`

`Options (if present):`

`-H | --host:   	DNS or IP address of a netperf server	(default: netperf.bufferbloat.net)`

`-4 | -6:		Enable ipv4 or ipv6 testing		(default: ipv4)`

`-t | --time:		Test duration time on each direction	(default: 60 seconds)`

`-p | --ping:    Host to ping for latency measurements	(default: gstatic.com)`

`-n | --number:	Number of simultaneous up/dl sessions	(default: 5 sessions (betterspeedtest), 4 sessions (netperfrunner)`

Betterspeedtest default of 5 sessions chosen empirically because total didn't increase much after that number.

Netperfrunner default of 4 sessions chosen to match default of RRUL test.

## **Select Network Test to Run**
### **Betterspeedtest (Speed Test)**
Script to simulate _http://speedtest.net_.

Start pinging, then initiate a download, let it finish, then start an upload. 

Output the measured transfer rates and the resulting ping latency.

It's better than _speedtest.net_ because it measures latency *while* measuring the speed.

### **Netperfrunner (Stress Test)**
It is a shell script that runs several netperf commands simultaneously. 

This mimics the stress test of [**Flent**](www.flent.org) formerly _netperf-wrapper_ . 

Starting this script, it concurrently uploads and downloads multiple streams (files) to a server on the Internet. 

This places a heavy load on the bottleneck link of the network (Internet connection). 

It also starts a ping to a well-connected host.

It displays:

_a) total bandwidth available;_

_b) the distribution of ping latency;_

## **Remote Server Hostname**
DNS or IP address of a netperf server (default: `netperf.bufferbloat.net`).

Alternate servers are `netperf-east` (east coast US), `netperf-west` (California) and `netperf-eu` (Denmark).

## **IP Version**
Enable _ipv4_ or _ipv6_ testing (default: `ipv4`). Note that if _ipv6_ is disabled from related GUI page its option cannot be selected.

## **Remote Ping Hostname**
Host to ping for latency measurements (default: `gstatic.com`).

## **Duration**
Test duration time on each dl/ul direction (default: `60` seconds).