`opkg update && opkg install qos-sqm`

dependencies: `nvram, ancistrus-core, iproute2`

Qdiscs available: **fq_codel** (new), **sfq** (builtin)

Shapers available: **htb** (builtin), **tbf** (builtin), **hfsc** (new)

This package is a fork of **sqm-scripts** **CeroWrt** project, created to minimize **buffer-bloat** and other stuffs.

Adapted for this router to minimize its **buffer-bloat** issue.

It requires the installation of one of the latest version of **iproute2** ( with necessary patches) supporting **fq_codel** algorithm and other needed features.

Installation of **iproute2** is automatic when installing **qos-sqm** because it is included into the package dependencies.

**It completely substitutes the builtin qos stuff** and supports both **ingress** and **egress** modes.

It includes also:  **sch_fq_codel**, **sch_hfsc**, **act_ipt**, **cls_flow** kernel modules (see the repository code).

It supports also **IPV6** if enabled on router.

Some Docs:

[https://github.com/tohojo/sqm-scripts](https://github.com/tohojo/sqm-scripts)

[https://github.com/guidosarducci/sqm-scripts/tree/93319ac15e0000b6ac9461b7ab9db05150b9a65d](https://github.com/guidosarducci/sqm-scripts/tree/93319ac15e0000b6ac9461b7ab9db05150b9a65d)

[https://www.bufferbloat.net/projects/cerowrt/wiki/Smart_Queue_Management/](https://www.bufferbloat.net/projects/cerowrt/wiki/Smart_Queue_Management/)

[https://wiki.linuxfoundation.org/networking/iproute2](https://wiki.linuxfoundation.org/networking/iproute2)

[https://lede-project.org/docs/howto/sqm?s[]=qos](https://lede-project.org/docs/howto/sqm?s[]=qos)

[https://www.systutorials.com/docs/linux/man/8-tc-fq_codel/](https://www.systutorials.com/docs/linux/man/8-tc-fq_codel/)

_############################################################################_

_# (Cero3 Shaper)_

_#   Copyright (C) 2012-6_

_#       Michael D. Taht, Toke Høiland-Jørgensen, Sebastian Moeller`_

_#       Eric Luehrsen_

_#_

_############################################################################_

_#_

_#   Copyright (C) 2017_

_#       Tony Ambardar_

_#_

_############################################################################_


## Usage

`/usr/sbin/rc_app/rc_qos < start restart stop show stats version help > (< debug >) (< verbose >)`


### Main recipes

Used in conjuntion with general netgear code builtin command `rc qos` including startup .

**rc qos start** - stop and start qos-sqm: remove qdisc class & netfilter rules then build them all.

**rc qos restart** - same as `rc qos start` .

**rc qos stop** - stop qos-sqm: remove qdisc class & netfilter rules.


### Other recipes

**/usr/sbin/rc_app/rc_qos show** : show class & filter in use.

**/usr/sbin/rc_app/rc_qos stats**: show class & filter in use with the related statistics.

**/usr/sbin/rc_app/rc_qos version**: versioning.

**/usr/sbin/rc_app/rc_qos help**: help usage instructions .


### Debug

To debug the scripts, in addition with previous there are this 2 last options ( _use as lasts in order_ ):

**debug**: during scripts execution it creates a debug temporary file `/tmp/qosdebug.log` for debug purpose usage.

**verbose**: _used only in addition with debug parameter_  it shows pedantic messages during scripts execution. 


## Settings

There are many settings, but the main are generally the most important to know and to be modified for best usage.


### Main settings

**qos_enable**

'0': disable qos

'1': enable qos

(Default: 0).

**qos_uplink_rate**

Real upload bandwith in kbps (no bearer, no max): it can be discovered with 'speedtest' or with **[network-test](https://github.com/negan07/ancistrus/wiki/Network-test-package)** package 'betterspeedtest.sh' script. 
It is the most important parameter, bad setting may bring to qos failure.

(Default: 512).

**qos_dwlink_rate**

Real download bandwith in kbps: as before. 

(Default: 0 = download qos disabled).

**qos_llayer**

Adsl link layer.

Options

'ethernet': VDSL connections.

'atm': ADSL connections.

'none': cables or other connections.

(Default: none).

**qos_disc**

The qos disc sched algorithm used: note that the related sched disc algorithm must be available on router.

Options available

'fq_codel': is the recommended for most usage.

'sfq': the old algorithm used by 36_42n firmware.

(Default: fq_codel).

**qos_shaper**

The qos shaper sched algorithm used: note that the related shaper sched algorithm must be available on router. 

Options available

'htb': is the recommended for most usage.

'hfsc': best combined with 'sfq' qdisc.

'tbf': one of the simplest algos.

(Default: htb).


**qos_enable** - 0: disable qos / 1: enable qos. (Default: **0**).

**qos_uplink_rate** - real upload bandwith in kbps (no bearer no max): it can be discovered with `speedtest` or with **[network-test](https://github.com/negan07/ancistrus/wiki/Network-test-package)** package `betterspeedtest.sh` script. It is the most important parameter, bad setting may bring to qos failure. (Default: **512**).

**qos_dwlink_rate** - real download bandwith in kbps: as before (Default: **0** - download qos disabled).

**qos_llayer** - Adsl link layer - ethernet: VDSL / atm: ADSL / none: cables or other connections (Def. **none**).

**qos_script** - one of the qos script present in the package: there are some scripts available, see the related description (Default: **simple.qos**).


### Others

Default values should commonly satisfy: change them only if you know what to do. 
Consider that ingress=download, egress=upload. 

**qos_disc** - the qos disc sched algorithm used (the related sched .ko module must be present and loaded): fq_codel is the recommended for most usage (Default: **fq_codel**).

**qos_llam** - link layer adjustment method. Values are: htb_private / tc_stab (default is tc_stab). (Def. **default**).

**qos_overhead** - as it is (Def. **0**).

**qos_stab_mtu** - as it is (Def. **2047**).

**qos_stab_mpu** - as it is (Def. **0**).

**qos_stab_tsize** - as it is (Def. **512**).

**qos_autoflow** - 1: limit the number of flows / 0: the default of 1024 will be used for all Xfq_codel qdiscs (Def. **0**).

**qos_limit** - as it is (Def. **1001**).

**qos_ilimit** - ingress limit (Def. **void**).

**qos_elimit** - egress limit (Def. **void**).

**qos_itarget** - ingress target (Def. **void**).

**qos_etarget** - egress target (Def. **void**).

**qos_iecn** - ingress Explicit Congestion Notification (Def. **ECN**).

**qos_eecn** - egress Explicit Congestion Notification (Def. **NOECN**).

**qos_zero_dscp_ingress** - 1: squashing differentiated services code points (DSCP) from ingress / 0: keeping differentiated services code points (DSCP) from ingress. (Def. **1**).

**qos_ignore_dscp_ingress** - 1: do not perform DSCP based filtering on ingress. (1-tier classification) / 0: perform DSCP based filtering on ingress. (3-tier classification) (Def. **1**).

**qos_idisc_opts** - other ingress qdisc options (Def. **void**).

**qos_edisc_opts** - other egress qdisc options (Def. **void**).

**qos_codel_target** - target of 5ms is good for fast links, in the worst cases it depends from dw bandwidth and it is recalculated (Def. **5ms**).

**qos_ipt_mask** - iptables mask (Def. **0xff**).

**qos_shaper_burst** - 1: set an optional burst parameter to leap over CPU interrupts when the CPU is severly loaded / 0: default Burst, HTB will use MTU plus shipping and handling. (Def. **1**).

**qos_htb_quantum_function** - scale quantum with bandwidth to lower computation cost. Values are: linear / step / other-unknown (Def. **linear**).

## Setup

All settings can be setup at once with:

`anc nvram set qos_enable 1 qos_uplink_rate 400 qos_dwlink_rate 15000 ... VARN VALN`

Finally, settings must be stored permanently with: 

`anc nvram commit` or `nvram commit` .


They can also be setup singularly with:


`anc nvram set qos_enable 1`

`anc nvram set qos_uplink_rate 400`

`anc nvram set qos_dwlink_rate 15000`

...

`anc nvram set VARN VALN`

`anc nvram commit` .

Reload then **qos-sqm** by typing:

`rc qos restart`


If you wanna look for previously stored value, type: 

`anc nvram get qos_enable qos_uplink_rate qos_dwlink_rate ... VARN`


or singularly with 


`anc nvram get qos_enable`

`anc nvram get qos_uplink_rate`

`anc nvram get qos_dwlink_rate`

...

`anc nvram get VARN` .


### Setup with web-gui

You can only setup `qos_uplink_rate` Kbps value and `enable/disable` **qos-sqm** with the related **gui web interface page** (tick/untick **enable qos**). 

At this stage, other settings ( `qos_dwlink_rate`, `qos_script`, ... ) seen before must be setup by **terminal console** only. 

**N.B.**: the other class settings and services present in the gui web page won't affect **qos-sqm**: it doesn't need to use the NG original classification method.