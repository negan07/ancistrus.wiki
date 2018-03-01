Dsl driver configuration level is made by `/usr/sbin/xdslctl.bin` (originally `/usr/sbin/xdslctl` )

Dsl tweak is made by `/usr/sbin/anc` multibinary pointed by `/usr/sbin/xdslctl` symlink.

This tweak help saving stuff configuration settings in persistent mode at every reboot/reflash.

# **Usage**
Type: 

`anc nvram set <setting> <value> ... <setting> <value> && nvram commit` 

or 

`nvram set <setting>=<value>` 

to modify dsl settings.

Then restart dsl driver with: 

`dslreconfig.sh`

## **Main settings**
These following settings, except `snr` are already present in the original nvram router and can be enabled/disabled also in the web gui at [**this**](http://192.168.0.1/DSL_PRO_Config.html) hidden page.

The effects of the hidden page are applied rebooting only: to apply settings immediately `dslreconfig.sh` must be run next.

The hidden page shows also two more settings `vectoring` related but they don't seem to have any effect on dsl connection.

The `wan_dsl_mode` setting can be setup on `Internet setup` page too.

### **Dsl transmission mode**
nvram set wan_dsl_mode=

### ****
nvram set snr=

### ****
nvram set bitswap=

### ****
nvram set sra=

### ****
nvram set trellis=

### ****
nvram set sesdrop=

### ****
nvram set cominmgn=

### ****
nvram set sos=

### ****
nvram set dynamicd=

### ****
nvram set dynamicf=

## **Tweak settings**

### **Profile settings**