Dsl driver configuration level is made by `/usr/sbin/xdslctl.bin` (originally `/usr/sbin/xdslctl` )

Dsl tweak is made by `/usr/sbin/anc` multibinary pointed by `/usr/sbin/xdslctl` symlink.

This tweak help saving stuff configuration settings in persistent mode at every reboot/reflash.

# **Usage**
Type: 

`anc nvram set <setting> <value> ... <setting> <value> && nvram commit` 

or 

`nvram set <setting>=<value>` 

to modify dsl settings.

At the end of the configuration, restart dsl driver with: 

`dslreconfig.sh`

## **Main settings**
These following settings, except `snr` are already present in the original nvram router and can be enabled/disabled also in the web gui at [**this**](http://192.168.0.1/DSL_PRO_Config.html) hidden page.

The effects of the hidden page are applied rebooting only: to apply settings immediately `dslreconfig.sh` must be run next.

The hidden page shows also two more settings `vectoring` related but they don't seem to have any effect on dsl connection.

The `wan_dsl_mode` setting can be setup on `Internet setup` web GUI page too.

### **Dsl transmission mode**
Select the transmission mode: it depends from the connection type: adsl/vdsl

`nvram set wan_dsl_mode=<MMODE A2PMOD A2MOD GDMT VDSL> (MMODE)`

`MMODE=multimode`

`A2PMOD=vdsl2/adsl2/2+`

`A2MOD=vdsl2/adsl2`

`GDMT=adsl(g.dmt)`

`VDSL2=vdsl2 only (try to negotiate link faster forcing 'v' configure flag only)`

### **Signal Noise Ratio**
Drivers allows positive numbers only so this workaround for negatives:

`[ min -136 = 65400 ] ... [ -1 = 65535 ] [ 0 = 65536 ] 1 ... [ 100 = default ] ... [ 32767 max ]`

`nvram set snr=< -136 - 32767> (100)`

### **Bitswap**
SNR frequency equalizer.

`nvram set bitswap=<on|off> (on)`

### **Seamless Rate Adaptation**
Negotiate speed dynamically.

Default is `on` but in addition with snr tweak the `off` setting could be recommended.

`nvram set sra=<on|off> (on)`

### **Trellis Mode**
Increase link performance.

`nvram set trellis=<on|off> (on)`

### **Sesdrop**
Try to reduce latency removing errorchecks.

`nvram set sesdrop=<on|off> (off)`

### **CoMinMgn**
Check and limit minimal snr.

`nvram set cominmgn=<on|off> (off)`

### **SOS**
Emergency Rate Adjustment.

Rapid recovery from temporarily degraded line conditions.

`nvram set sos=<on|off> (on)`

### **DynamicD**
Dynamic SRA for direction ?

`nvram set dynamicd=<on|off> (on)`

### **DynamicF**
Dynamic SRA for filtering ?

`nvram set dynamicf=<on|off> (off)`

## **Additional tweak settings**
Enable additional tweaks typing:

`nvram set anc_dsltweak_enable=1`

Disable with:

`nvram unset anc_dsltweak_enable`

### **I24k Interleave Buffer**
Raise the malloc() buffer for interleaving from 16k to 24k.

`nvram set i24k=<on|off> (on)`

### **Monitor Tone**
Tone monitoring.

`nvram set monitortone=<on|off> (on)`

### **PhyReXmt**
Low pass NB/ALN filter. Setting made by the sum of 2 bits: Upstream & Downstream.

`nvram set phyrexmt=<0|1|2|3> (1)`

`0=US off, DS off`

`1=US off, DS on`

`2=US on, DS off`

`3=US on, DS on`

### **GinP**
Another kind of low pass noise filter. Setting made by the sum of 2 bits: Upstream & Downstream.

`nvram set ginp=<0|1|2|3> (3)`

`0=US off, DS off`

`1=US off, DS on`

`2=US on, DS off`

`3=US on, DS on`

### **TpsTc**
Transport Protocol Specific Transmission Convergence sublayer. Setting made by the sum of 4 bits: Av Pv Aa Pa.

`nvram set tpstc=<0-15> (14=AvPvAa)`

`0=void`

`1=Pa`

`2=Aa`

`3=AaPa`

`4=Pv`

`...`

`8=Av`

`14=AvPvAa`

`15=AvPvAaPa`

### **Profile settings**
These settings are related to VDSL connection type only.

Enable profile settings with:

`nvram set anc_dslprofile_enable=1`

Disable with:

`nvram unset anc_dslprofile_enable`

Set the vdsl profile with:

`nvram set profile=<8a|8b|8c|8d|12a|12b|17a|30a> (17a)`

Enable/disable us0 profile (upstream band) with:

`nvram set us0=<on|off> (on)`
