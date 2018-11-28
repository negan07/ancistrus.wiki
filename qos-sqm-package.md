`opkg update && opkg install qos-sqm`

Dependencies: `ancistrus-core, iproute2`

Binaries included: `none`

GUI section: `Networking`

Nvram variables: `many` (see next)

Qdiscs available: `fq_codel, sfq`

Shapers available: `htb, hfsc, tbf`

KO modules included: `sch_fq_codel, sch_hfsc, act_ipt, cls_flow`

[**Usage**](https://github.com/negan07/ancistrus/wiki/qos-sqm-package#usage)

[**Setup with Web GUI**](https://github.com/negan07/ancistrus/wiki/qos-sqm-package#setup-with-web-gui)

# **General Infos**
This package is a fork of **sqm-scripts** **CeroWrt** project, created to minimize **buffer-bloat** and other stuffs.

Adapted for this router to minimize its **buffer-bloat** issue.

It requires the installation of one of the latest version of **iproute2** ( with necessary patches) supporting **fq_codel** algorithm and other needed features.

Installation of **iproute2** is automatic when installing **qos-sqm** because it is included into the package dependencies.

**It completely substitutes the builtin qos stuff** and supports both **ingress** and **egress** modes.

It includes also:  **sch_fq_codel**, **sch_hfsc**, **act_ipt**, **cls_flow** kernel modules (see the repository code).

It supports also **IPV6** if enabled on router.

Some Docs:

[https://github.com/tohojo/sqm-scripts](https://github.com/tohojo/sqm-scripts)

[https://github.com/guidosarducci/sqm-scripts](https://github.com/guidosarducci/sqm-scripts)

[https://openwrt.org/docs/guide-user/network/traffic-shaping/sqm#smart_queue_management_sqm_-_minimizing_bufferbloat](https://openwrt.org/docs/guide-user/network/traffic-shaping/sqm#smart_queue_management_sqm_-_minimizing_bufferbloat)

[https://openwrt.org/docs/guide-user/network/traffic-shaping/sqm-details#troubleshooting_sqm](https://openwrt.org/docs/guide-user/network/traffic-shaping/sqm-details#troubleshooting_sqm)

[https://www.bufferbloat.net/projects/cerowrt/wiki/Smart_Queue_Management/](https://www.bufferbloat.net/projects/cerowrt/wiki/Smart_Queue_Management/)

[https://wiki.linuxfoundation.org/networking/iproute2](https://wiki.linuxfoundation.org/networking/iproute2)

[https://www.systutorials.com/docs/linux/man/8-tc-fq_codel/](https://www.systutorials.com/docs/linux/man/8-tc-fq_codel/)

# **Usage**
`/usr/sbin/rc_app/rc_qos <start restart startforced restartforced stop details stats reset help> (<debug>) (<verbose>)`

## **Main recipes**
Used in conjuntion with general netgear code builtin command `rc qos` including startup .

**rc qos start** - stop and start qos-sqm (if qos enable) : remove qdisc class filter & netfilter rules then build them all.

**rc qos restart** - same as `rc qos start` .

**rc qos stop** - stop qos-sqm: remove qdisc class filter & netfilter rules.

### **Other recipes**
**/usr/sbin/rc_app/rc_qos startforced** - stop and start qos-sqm anyway without checking `qos_enable` nvram setting.

**/usr/sbin/rc_app/rc_qos restartforced** - same as `startforced` .

**/usr/sbin/rc_app/rc_qos details** - show sqm details.

**/usr/sbin/rc_app/rc_qos stats** - show sqm statistics.

**/usr/sbin/rc_app/rc_qos reset** - turn off qos-sqm, reset original qos vars to default & unset qos-sqm vars.

**/usr/sbin/rc_app/rc_qos help** - help usage instructions.

### **Debug**
To debug the scripts, in addition with previous there are this 2 last options ( _use as lasts in order_ ):

**debug**: during scripts execution it creates a debug temporary file `/tmp/qosdebug.log` for debug purpose usage.

**verbose**: _used only in addition with debug parameter_  it shows pedantic messages during scripts execution. 

## **Setup with web GUI**
A selection of the main settings is available on the web gui at the path: `Ancistrus -> Networking -> QOS-SQM`

Each setting redirects here on the related paragraph.

### **Buttons**
Press `Cancel` to discard changes.

Press `Reset` to stop & reset qos-sqm to default.

Press `Details` to show qos-sqm details.

Press `Stats` to show qos-sqm statistics.

Press `Apply` to save settings & apply changes.

**N.B.**: the class settings and services present in the original web gui page won't affect **qos-sqm**: it doesn't need to use the NG original classification method because it uses a more reliable **DSCP** filtering classification method.

# **Settings**
There are many settings, but the main are generally the most important to know and to be modified for best usage.

## **Main settings**
### **qos_enable**

_Options available_

' _0_ ': disable qos

' _1_ ': enable qos

(_Default_: **0**).

### **qos_uplink_rate**
Real **Uplink Bandwidth** (no bearer, no max): it can be discovered with 'speedtest' or with **[network-test](https://github.com/negan07/ancistrus/wiki/Network-test-package)** package (Speed Test) script. It is the most important parameter: bad setting may bring to qos failure. Setup to ' 0 ' to disable qos uplink capability.

(_Default_: **512**).

### **qos_rate_unit**
Upload rate unit. Note that as in pure SI-prefix notation: `Mbps=1000*Kbps` .

**GUI**: when changing this selection, the web gui does the above conversion and sets rate value properly. In case of non integer result value, it rounds to the integer part of the value.

_Options available_

' _Kbps_ ': kilobits per second.

' _Mbps_ ': megabits per second.

(_Default_: **Kbps**).

### **qos_dwlink_rate**
Real **Downlink Bandwidth**: as before. Setup to ' 0 ' to disable qos downlink capability.

(_Default_: **0** = _download qos disabled_).

### **qos_rate_unit_dw**
Download rate unit. Note that as in pure SI-prefix notation: `Mbps=1000*Kbps` .

**GUI**: when changing this selection, the web gui does the above conversion and sets rate value properly. In case of non integer result value, it rounds to the integer part of the value.

_Options available_

' _Kbps_ ': kilobits per second.

' _Mbps_ ': megabits per second.

(_Default_: **Kbps**).

### **qos_llayer**
Link layer adaptation: wan connection proper overheads calculation.

**GUI**: at first usage or after pressing `reset` button, the web gui should recognize and set this configuration properly.

_Options available_

' _ptm_ ': **VDSL** connections.

' _ethernet_ ': True **Ethernet** connections (**Link**, **Cable**).

' _atm_ ': **ADSL** connections.

' _none_ ': **FTTH fiber**, direct **LAN**, or **Other** connections.

(_Default_: **none**).

### **qos_framecompprof**
Frame compensation profile settings.

This setting is related to web **GUI** configuration panel only.

**GUI**: at first usage or after pressing `reset` button, according to [**Link Layer**](https://github.com/negan07/ancistrus/wiki/qos-sqm-package#qos_llayer) above setting, the web gui should set the first profile available for the related Link Layer.

Choose the **wan connection type** related profile for the next link layer related settings: `qos_overhead`, `qos_stab_mtu`, `qos_stab_tsize`, `qos_stab_mpu` .

Note that the available profiles are strictly related to the [**Link Layer**](https://github.com/negan07/ancistrus/wiki/qos-sqm-package#qos_llayer) adaptation value.

If the frame compensation profile is unknown or the related link layer settings are different due to ISP tunings & adaptations, select: `personal` (`own`) and setup the next link layer related settings manually.

(_Default_: **own**=' _personal_ ').

### **qos_overhead**
Per-packet size overhead: can be negative and ISP dependent. Range possibile is `[ -64 - 256 ]`.

This setting may depend from the **wan connection** type and from the **ISP**.

**GUI**: when selecting the appropriate [**Frame Compensation Profile**](https://github.com/negan07/ancistrus/wiki/qos-sqm-package#qos_framecompprof), the web gui fills the related Per-Packet Overhead value. This value can be modified if needed and the Frame Compensation Profile will be switched to `Personal`.

_Typical values_

' _ptm_ ' Link Layer: **30** bytes on `pppoe-ptm`, **22** bytes on `bridged-ptm` .

' _ethernet_ ' Link Layer: **38** bytes on `ethernet link`, **18** on `cable link`.

' _atm_ ' Link Layer: values may vary depending on wan atm connection type; better tuning may be done with [**ATM overhead detector**](https://raw.githubusercontent.com/moeller0/ATM_overhead_detector/master/ping_collector.sh) script.

' _none_ ' Link Layer: this setting is **not active**.

(_Default_: **0**).

### **qos_stab_mtu**
Max packet size creating size table for (bytes).

**GUI**: when selecting the appropriate [**Frame Compensation Profile**](https://github.com/negan07/ancistrus/wiki/qos-sqm-package#qos_framecompprof), the web gui fills the related Size Table MTU value. This value can be modified if needed in particular in case of wan mtu >> 1500 and the Frame Compensation Profile will be switched to `Personal`.

_Typical values_

' _ptm_ ', ' _ethernet_ ' and  ' _atm_ ' Link Layers: value must be `>= ( wan_mtu + qos_overhead )`. 

' _none_ ' Link Layer: this setting is **not active**.

(_Default_: **2047**).

### **qos_stab_tsize**
Number of entries in size/rates table (slots).

**GUI**: when selecting the appropriate [**Frame Compensation Profile**](https://github.com/negan07/ancistrus/wiki/qos-sqm-package#qos_framecompprof), the web gui fills the related Required Table Size value. This value can be modified if needed and the Frame Compensation Profile will be switched to `Personal`.

_Typical values_

' _ptm_ ' and ' _ethernet_ ' Link Layers: the **default value** can be used.

' _atm_ ' Link Layer: value is `(qos_stab_mtu + 1) / 16` (typically **128**) .

' _none_ ' Link Layer: this setting is **not active**.

(_Default_: **512**).

### **qos_stab_mpu**
Min packet size used (bytes). Range possibile is `[ 0 - 256 ]`.

**GUI**: when selecting the appropriate [**Frame Compensation Profile**](https://github.com/negan07/ancistrus/wiki/qos-sqm-package#qos_framecompprof), the web gui fills the related Size Table MPU value. This value can be modified if needed and the Frame Compensation Profile will be switched to `Personal`.

_Typical values_

' _ptm_ ' Link Layer: value must be `> 0` (**64** is recommended).

' _ethernet_ ' Link Layer: value must be `> 0` (**64** is recommended for `link ethernet` and **84 **for `cable ethernet`).

' _atm_ ' Link Layer: generally **not required** (**0**) with exceptions depending from ISP.

' _none_ ' Link Layer: this setting is **not active**.

(_Default_: **0**).

### **qos_disc**
The qos disc sched algorithm used.

_Options available_

' _fq_codel_ ': is the recommended for most usage. Choosing this option, next _hfsc_ shaper will be unavailable.

' _sfq_ ': the old algorithm used by _36_42n_ firmware. Choosing this option, next _ECN_ settings will be unavailable.

(_Default_: **fq_codel**).

### **qos_shaper**
The qos shaper sched algorithm used. 

_Options available_

' _htb_ ': is the recommended for most usage.

' _hfsc_ ': best combined with _sfq_ qdisc, but unavailable with _fq_codel_ qdisc due possible incompatibilities.

' _tbf_ ': one of the simplest algos. This shaper is classless (no _DSCP_ settings available).

(_Default_: **htb**).

### **qos_dserv_egress**
Egress prioritization scheme. 

_Options available_

For _htb_, _hfsc_ shapers:

' _shaper_ ': acting as a **shaper (only)**.

' _classful_ ': use of **classful** priority tiers.

' _diffserv3_ ': **diffserv** priority scheme is supported.

For _tbf_ shaper value can only be: _shaper_ (setting will be adjusted automatically at runtime).

To obtain _DSCP egress_ availability a classfull method ( _classfull_, _diffserv3_ ) must be selected.

(_Default_: **diffserv3**).

### **qos_dserv_ingress**
Ingress prioritization scheme. 

_Options available_

For _htb_, _hfsc_ shapers:

' _shaper_ ': acting as a **shaper (only)**.

' _classful_ ': use of **classful** priority tiers.

' _diffserv3_ ': **diffserv** priority scheme is supported.

For _tbf_ shaper value can only be: _shaper_ (setting will be adjusted automatically at runtime).

To obtain _DSCP ingress_ availability a classfull method ( _classfull_, _diffserv3_ ) must be selected.

(_Default_: **diffserv3**).

### **qos_ignore_dscp_egress**
Choose the priority scheme strategy. Note that DSCP filtering can be performed with _diffserv_ prioritization scheme only (_htb_, _hfsc_ shapers).

_Options available_

' _1_ ': **Undifferentiated Priority**, do not perform DSCP based filtering on egress (1-tier classification).

' _0_ ': **N-Tier Priority**, perform DSCP based filtering on egress (n-tier classification).

(_Default_: **0**).

### **qos_ignore_dscp_ingress**
Choose the priority scheme strategy. Note that DSCP filtering can be performed with _diffserv_ prioritization scheme only (_htb_, _hfsc_ shapers).

_Options available_

' _1_ ': **Undifferentiated Priority**, do not perform DSCP based filtering on ingress (1-tier classification).

' _0_ ': **N-Tier Priority**, perform DSCP based filtering on ingress (n-tier classification).

(_Default_: **1**).

### **qos_eecn**
Egress Explicit Congestion Notification.

It's recommended to set _ECN_ on high uplink rates (_VDSL_ connections) and _NOECN_ on low uplink rates (_ADSL_ connections). Note that this option is not available in conjunction with classless shapers (_sfq_).

_Options available_

' _ECN_ ': egress **ECN on**.

' _NOECN_ ': egress **ECN off**.

(_Default_: **NOECN**).

### **qos_iecn**
Ingress Explicit Congestion Notification.

It's recommended to set _ECN_ to notify congestions to local hosts before starting to drop packets. Note that this option is not available in conjunction with classless shapers (_sfq_).

_Options available_

' _ECN_ ': ingress **ECN on**.

' _NOECN_ ': ingress **ECN off**.

(_Default_: **ECN**).

### **qos_script**
Use a **personal qos script** instead of builtin. Scripts must have `.sqm` extension and must have compatible content. (see qos-sqm [**documentation**](https://github.com/guidosarducci/sqm-scripts/tree/wip/src/samples)). 

Scripts must be located at: `/usr/sbin/scripts` location.

Note that old legacy scripts: _simple.qos_, _simplest.qos_, _simplest_tbf.qos_ are embedded now.

**GUI**: select the personal qos script and press `Install` . 

If already installed, type the exact name of the script in use (included .sqm extension) in the **Personal QOS Script Name** box above; finally, press `Apply` on the top of the page to apply changes. 

To remove the personal script in use, delete the **Personal QOS Script Name** box content then press `Apply` on the top of the page to apply changes.

(_Default_: **void**).

## **Other settings**
Default values should commonly satisfy: change them only if you know what to do. 
Consider that ingress=download, egress=upload. 

### **qos_llam**
Link layer adjustment method.

_Options available_

' _htb_private_ ' : htb fixed table size of **256**.

' _tc_stab_ ': generic size table manipulations.

(_Default_: **default**=' _tc_stab_ ').

### **qos_autoflow**
_Options available_

' _1_ ': limit the number of flows.

' _0_ ': the default of **1024** will be used for _fq_codel_ qdiscs.

(_Default_: **0**).

### **qos_ipt_mask**
Iptables mask. To disable: set mask to _0xffffffff_ .

(_Default_: **0xff**).

### **qos_limit**
Global queue size hard limit.

(_Default_: **1001**).

### **qos_elimit**
Egress queue size limit.

(_Default_: **void**).

### **qos_ilimit**
Ingress queue size limit.

(_Default_: **void**).

### **qos_etarget**
Egress minimum queue delay target.

(_Default_: **void**).

### **qos_itarget**
Ingress minimum queue delay target.

(_Default_: **void**).

### **qos_codel_target**
Used in conjunction with _fq_codel_ disc only: target of _5ms_ is good for fast links, in the worst cases it depends from dw bandwidth and it is recalculated.

(_Default_: **5ms**).

### **qos_eshaper_burst_dur**
Setup the egress shaper burst duration (`us`) to leap over CPU interrupts when the CPU is severly loaded. Setting this value to _0_, in conjunction with _htb_ shaper, allows default burst of the ATM/AAL5 expanded mtu packet with overhead.

(_Default_: **1000**).

### **qos_ishaper_burst_dur**
Setup the ingress shaper burst duration (`us`) to leap over CPU interrupts when the CPU is severly loaded. Setting this value to _0_, in conjunction with _htb_ shaper, allows default burst of the ATM/AAL5 expanded mtu packet with overhead.

(_Default_: **1000**).

### **qos_eshaper_quantum_dur**
Setup the egress shaper quantum duration (`us`).
This checks how many bytes _htb_ tries to deque from the current tier before switching to the next to lower CPU cost. In first approximation this value should be `<= qos_eshaper_burst_dur`.

(_Default_: **1000**).

### **qos_ishaper_quantum_dur**
Setup the ingress shaper quantum duration (`us`).
This checks how many bytes _htb_ tries to deque from the current tier before switching to the next to lower CPU cost. In first approximation this value should be `<= qos_ishaper_burst_dur`.

(_Default_: **1000**).

### **qos_edisc_opts**
Other defined egress qdisc options.

(_Default_: **void**).

### **qos_idisc_opts**
Other defined ingress qdisc options.

(_Default_: **void**).

### **qos_zero_dscp_egress**
Legacy option to mantain retrocompatibility with old configs.

_Options available_

' _1_ ': squashing differentiated services code points (DSCP) on egress.

' _0_ ': keeping differentiated services code points (DSCP) on egress. 

(_Default_: **1**).

### **qos_zero_dscp_ingress**
Legacy option to mantain retrocompatibility with old configs.

_Options available_

' _1_ ': squashing differentiated services code points (DSCP) from ingress

' _0_ ': keeping differentiated services code points (DSCP) from ingress.

(_Default_: **1**).

## **How to setup**
All settings can be setup at once with:

`anc nvram set qos_enable 1 qos_uplink_rate 400 qos_dwlink_rate 15000 ... VARN VALN` .

Finally, settings must be stored permanently with: 

`anc nvram commit` or `nvram commit` .

They can also be setup singularly with:

`anc nvram set qos_enable 1`

`anc nvram set qos_uplink_rate 400`

`anc nvram set qos_dwlink_rate 15000`

...

`anc nvram set VARN VALN`

`anc nvram commit` .

To empty a setting, reverting it to its default value, type:

`anc nvram set VARN "" `

`anc nvram commit` .

Or as well, to remove a setting completely, reverting it to its default value, type:

`anc nvram unset VARN`

`anc nvram commit` .

Reload then **qos-sqm** by typing:

`rc qos restart`

If you wanna look for previously stored value, type: 

`anc nvram get qos_enable qos_uplink_rate qos_dwlink_rate ... VARN`

or singularly with:

`anc nvram get qos_enable`

`anc nvram get qos_uplink_rate`

`anc nvram get qos_dwlink_rate`

...

`anc nvram get VARN` .