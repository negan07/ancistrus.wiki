_Doc related to package version: **0.1.0** ._

## General
**Core** (**ancistrus-core**) `anc` can be considered as a bridge between original firmware and work modifications.

Actually it includes all the nvram settings treatments included into modified **libscnvram.so** : in the future can contain web gui code and other stuffs.

Type `anc` for general help.

Type `anc nvram` for nvram detailed help.

## rcS

The package updates also the **rcS** router startup script (making a backup of the original **rcS.orig** ) adding some features at boot stage.

The most important are:

* update of the **/etc/passwd** root password in place of no password login of the debug mode.

* deactivation of the **non root user login** making the router console access more sure.

* activation of the **telnet** access directly without passing through the web url injection debug mode.


## Usage
Use `anc nvram < option >` for generic setting manipulation and permanent storage. 

See the related usage help.

## Examples

Typical example is setting up **qos-sqm** package var settings.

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


If you wanna look for previously stored value, type: 

`anc nvram get qos_enable qos_uplink_rate qos_dwlink_rate ... VARN`


or singularly with 


`anc nvram get qos_enable`

`anc nvram get qos_uplink_rate`

`anc nvram get qos_dwlink_rate`

...

`anc nvram get VARN` .


## Other settings usage

### Nvram structure explanation

**libscnvram** has been updated with more internal options making setting treatment easier & more flexible.

Nvram settings are included into a binary file ( `/tmp/nvram` ) containing a list of var=value separated by **NULL** endofstring (**\0**) char. 

This file is loaded from a dedicated flash partition (mounted in `/config/nvram` ) by `nvram init` and then mounted into ram ( `/tmp` ).

At the end of the nvram file there's another **NULL** (so last 2 chars are **NULLNULL**).

`var1=val1NULLvar2=val2NULL...NULLqos_dwlink_rate=15000NULLqos_script=simple.qosNULLqos_disc=fq_codelNULLqos_llam=tc_stabNULLqos_ignore_dscp_ingress=1NULLNULL`


### Nvram subvalues

Each nvram var can also be compound of **subvars**.

Each subvar is separated by **\1** char (separator) at the end: 
first subval doesn't start with **\1** and the last doesn't finish with **\1**. 

So a var with a single subvar is equivalent to a simple var.

`varlist=var1\1var2\1var3\1...varn`


### Nvram commit changes

The volatile settings `/tmp/nvram` are saved permanently into its flash partition by `nvram commit` .


### Other nvram files

There is also another nvram file, volatile only, called `/tmp/nvram.bcm` dedicated to broadcom settings: generally not needed for this usage.


### Options


**anc nvram show**:  nvram name=value list & status.

**anc nvram get var1 var2 ... varn**:  get a var series: output is ready for `eval` cmd (var1=val1 var2=val2 ... varn=valn).

**anc nvram set var1 val1 var2 val2 ... varn valn**:  set vars.

**anc nvram unset var1 var2 ... varn**:  unset vars.

**anc nvram add varlist subval1 subval2 .. subvaln**:  append subvars at the end of the queue: if var not existing, create it, if val already existing shift at last.

**anc nvram append varlist subval1 subval2 .. subvaln**: same as `anc nvram add` .
	
**anc nvram delete varlist subval1 subval2 .. subvaln**:  delete a subvar: if not existing, do nothing.

**anc nvram insert varlist subval1 subval2 .. subvaln**:  insert a subvar at the beginning of the queue: if varlist not existing, create it, if subval already existing, shift as first.

**anc nvram change varlist subval1 subval2 ... subvalm subvaln**:  make a substitution of a subval1 with a new one subval2: if varlist or subval1 not existing or subval1==subval2, do nothing.
		
**anc nvram reset**:  reset to default settings.

**anc nvram init**:  load nvram from flash: use with caution, will delete all settings not already committed.

**anc nvram commit**:  save settings permanently to flash (equivalent of `nvram commit`).
