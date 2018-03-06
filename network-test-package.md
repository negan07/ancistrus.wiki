`opkg update && opkg install network-test`

[http://www.netperf.org/](http://www.netperf.org/)

[https://github.com/richb-hanover/CeroWrtScripts](https://github.com/richb-hanover/CeroWrtScripts)

## Enhanced network stress and network speed test scripts

This package is compound of 2 scripts belonging to CeroWrtScripts project:

**Netperfrunner.sh**

**betterspeedtest.sh**

with the internal usage of included [**Netperf**](https://hewlettpackard.github.io/netperf/) package.

### Netperfrunner.sh

It is a shell script that runs several netperf commands simultaneously. 

This mimics the stress test of netperf-wrapper without the GUI result. 

When you start this script, it concurrently uploads and downloads multiple streams (files) to a server on the Internet. 

This places a heavy load on the bottleneck link of your network (probably your connection to the Internet). 

It also starts a ping to a well-connected host.

It displays:

a) total bandwidth available;

_b) the distribution of ping latency;_
 
Usage: `netperfrunner.sh [ -4 -6 ] [ -H netperf-server ] [ -t duration ] [ -t host-to-ping ] [ -n simultaneous-streams ]`

Options (if present):

`-H | --host:   DNS or Address of a netperf server (default - netperf.bufferbloat.net)`

`-4 | -6:       IPv4 or IPv6 `

`-t | --time:   Duration for how long each direction's test should run - (default - 60 seconds)`

`-p | --ping:   Host to ping to measure latency (default - gstatic.com)`

`-n | --number: Number of simultaneous sessions (default - 5 sessions)`

### betterspeedtest.sh

Script to simulate _http://speedtest.net_.

Start pinging, then initiate a download, let it finish, then start an upload. 

Output the measured transfer rates and the resulting ping latency.

It's better than _speedtest.net_ because it measures latency *while* measuring the speed.

Usage: `betterspeedtest.sh [-4 -6] [ -H netperf-server ] [ -t duration ] [ -p host-to-ping ] [ -n simultaneous-streams ]`

Options: (if present):

`-H | --host:   DNS or Address of a netperf server (default - netperf.bufferbloat.net)`

`-4 | -6:       enable ipv4 or ipv6 testing (ipv4 is the default)`

`-t | --time:   Duration for how long each direction's test should run - (default - 60 seconds)`

`-p | --ping:   Host to ping to measure latency (default - gstatic.com)`

`-n | --number: Number of simultaneous sessions (default - 5 sessions)`
