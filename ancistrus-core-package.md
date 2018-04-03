`opkg update && opkg install ancistrus-core`

Packages included: `nvram`

nvram variable settings: many (see next).

## General
**Core** (**ancistrus-core**) `anc` multibinary can be considered a bridge between original firmware and work modifications.

It consists of:
* **service** runlevel startup module to integrate the above fw module and all the router services with these firmware modifications;

* **firewall** creation rules module integrating with internal firewall service to enable remote services or else;

* **dsl** tweaking module to integrate dsl driver configuration settings;

* common gateway interface for **web GUI** interface;

* all the **nvram** settings treatments included into modified **libscnvram.so** and some useful conversion tools;

## Usage

### Runlevel startup
Similar to classic Debian machines boot startup sequence, after running `/usr/etc/rcS` init script, the router executes `/etc/init.d/rcS/K[0-9][0-9]*` then `/etc/init.d/rcS/S[0-9][0-9]*` scripts present as symlinks in alphabetical order. 

Commands are numbered from `[K/S]00` to `[K/S]99` . 

While classic Debian has many runlevel typically named `rc.[0-6]` ... in this router there is only one common runlevel named `S` .

Runlevel boot can be disabled at all typing: `nvram set anc_boot_disable=1`

Runlevel boot can be enabled at all typing: `nvram unset anc_boot_disable`

### **K runlevel**
`/etc/init.d/rcS.d/K*` commands are run with `stop` parameter and they are historically used to stop previous runlevel services: in this tiny stage, there is only one runlevel so it is generally used to kill unwanted or useless processes run at boot by the router itself. 

A common example of `K` runlevel usage is the usb **printserver/airprint**: this stuff is not present as rc service but it's run directly at the end of common boot stage. For this reason service inhibition script cannot be used and `K` runlevel comes in help.

Runlevel `K` stage boot can be disabled typing: `nvram set anc_kscripts_disable=1`

Runlevel `K` stage boot can be enabled typing: `nvram set anc_kscripts_disable=0`

### **S runlevel**
`/etc/init.d/rcS.d/S*` commands are run with 'start' parameter and they are historically used to run services at the current runlevel.

A common example of `S` runlevel usage is openssh `sshd` daemon startup at boot.

Runlevel `S` stage boot can be disabled typing: `nvram set anc_sscripts_disable=1`

Runlevel `S` stage boot can be enabled typing: `nvram set anc_sscripts_disable=0`

## **Services**
Running a router service (firewall, wan, wlan, schedule ...) through `rc` cmd the router is able to execute commands or scripts _before_ and _after_ the service itself: this allows a deeper integration with original firmware purposes, like service pre-configurations, service inhibitions or post-modifications on running services.

**service** can be one of these common: `wan` (connection), `wlan` (wifi), `firewall` (ruleset), `schedule` (cronjob events) but also the others can be treated.

### **PRE service scripts**
Located in: `/etc/init.d/rc.pre`

Stored in: `/usr/etc/init.d/rc.pre`

To add a command, edit with the internal editor `vi` the related pre script: 

`vi /etc/init.d/rc.pre/<service>_pre` 

Press `i` then make additions before `exit 0` then save it pressing <ESC> then `:wq` (press: `:q!` to exit without saving) .

Restart the service itself with: 

`rc <service> restart`

Store modifications permanently with: 

`cp -f /etc/init.d/rc.pre/<service>_pre /usr/etc/init.d/rc.pre/`

**Example:**

Add some command before **wifi restart** event:

`vi /etc/init.d/rc.post/wlan_pre`

Press `i` then make additions before `exit 0` then save it pressing <ESC> then `:wq` (press: `:q!` to exit without saving) .

Restart service with: 

`rc wlan restart`

Store modifications permanently with: 

`cp -f /etc/init.d/rc.pre/wlan_pre /usr/etc/init.d/rc.pre/`

### **POST service scripts**
Located in: `/etc/init.d/rc.post`

Stored in: `/usr/etc/init.d/rc.post`

To add a command, edit with the internal editor `vi` the related post script: 

`vi /etc/init.d/rc.post/<service>_post` 

Press `i` then make additions before `exit 0` then save it pressing <ESC> then `:wq` (press: `:q!` to exit without saving) .

Restart service with: 

`rc <service> restart`

Store modifications permanently with: 

`cp -f /etc/init.d/rc.post/<service>_post /usr/etc/init.d/rc.post/`

**Examples:**

Add some command after **wifi restart** event:

`vi /etc/init.d/rc.post/wlan_post`

Press `i` then make additions before `exit 0` then save it pressing <ESC> then `:wq` (press: `:q!` to exit without saving) .

Restart service with: 

`rc wlan restart`

Store modifications permanently with: 

`cp -f /etc/init.d/rc.post/wlan_post /usr/etc/init.d/rc.post/`

## **Service Inhibitions** 
Some services can be already disabled from web gui so no need to use this. Not all services can be disabled because essentials. 

Services available for disabling are: 

`check_conn check_fw dnrd dnshj apple iserver ntp potcounter printk schedule show_mem_log syslogd xCloud led_ctrl printserver`

### **check_conn**
Connection checking: ping randomly remote host and so on to check if router is connected properly.

### **check_fw**
Check the firewall rules every Monday night at a certain random time pinging some Netgear remote hosts and so on.

### **dnrd**
**Domain Name Relay Daemon** for caching, forwarding DNS proxy server. It can be disabled only if dhcp is disabled/unused and all the host machines connected to the router makes dns detection by themselves or in a different way.

### **dnshj**
Dns hijacking: used by the router to fetch some overrides aliases for internal/external Netgear own services.

### **apple**
Apple time machine service for IOS. If no Apple/IOS devices are present this stuff can be disabled saving some resources.

### **iserver**
Apple Itunes service. If no Apple/IOS client devices running Itunes are present this stuff can be disabled saving some resources.

### **led_ctrl**
Led control (blink/unblink/off): note that power led isn't under control of this service.

For a complete led control use the [led.sh treatment script](https://github.com/negan07/ancistrus/wiki/Board-leds-treatment) script.

### **ntp**
This service activates netgear's own ntp client used to fetch & mantain/sync local time. Note that disabling this service the cron schedule functionalities like `wlan/led schedule` can't work properly.

### **potcounter**
A traffic measurement counter. Note that this service is disabled as default.

### **printk**
This service activates Kernel messages for debug or alert purposes.

### **schedule**
This service activates cron daemon service for schedule events. Note that disabling this service all the related periodically running services  like dynamic dns/noip or wlan/led schedule can't work properly.

### **show_mem_log**
This service writes every hour the status of ram memory on router logging events.

### **syslogd**
This service fills proper messages onto the router logging events. Note that disabling this service no warning/alert messages can be read in the `Logs` web GUI page too.

### **xCloud**
This service activates the Netgear XCloud agent. If unused can be disabled to save some resources.

### **printserver**
This service activates the usb **printserver/airprint** : this stuff is not present as rc service but it's run directly at the end of common boot stage. It can be disabled if no printers are connected to the usb ports saving a good amount of resources. Printers connected through lan/wlan are not affected by this running service.

Type:

`nvram set printserver_disable=1` 

`/etc/init.d/printserverkill.sh enablekill`

to disable printserver/airprint.

Type:

`nvram set printserver_disable=0` 

`/etc/init.d/printserverkill.sh disablekill`

to enable printserver/airprint again.

### **Usage**
Type: `rc_<service> disable` to disable a service. 

Type: `rc_<service> enable` to enable a service. 

Example: to disable `show_mem_log` service that writes every hour the status of ram memory on router logging events, type: `rc_show_mem_log disable` .

## **Firewall**
Virtual server rules & port translation for host machines can already be done with the original web GUI so no need for this.

### **Inbound rules for router**
Add/delete an inbound firewall ruleset redirected to the router itself with the command:

`anc fw <router|remote> <add|del> <ls|pf> <chainname> <udp|tcp|tcp/udp> <remport> <locport>` .

**Explanation:**

`<router|remote>` : **router** for no inbound restriction, **remote** to follow the **Remote Management** web GUI page restrictions: in this case, go to the web interface **Remote Management** page and choose one of the **Allow Remote Access By** selection modes: **single ip range ip list ip** (fill the empty fields) or choose **Everyone** (default). Then **Apply**.

`<add|del>` : **add** or **remove** the ruleset.

`<ls|pf>` : **local service** or **port forwarding** (generally only the first is used).

`<chainname>` : **name** of the iptables **chains** you want to give (max 32 chars): typically the name of the service to be created.

`<udp|tcp|tcp/udp>` : the connection protocol: **tcp**, **udp** or both **tcp/udp**

`<remport>` : the **remote port range connection** in the form: **startport-endport** . If the port is single startport is equal to endport.

`<locport>` : the internal **local port range connection** in the form: **startport-endport** . If the port is single startport is equal to endport. This portrange can be equal to remport range if no port translation is needed or same port is required.

**Example:**

Create a ruleset for an inbound ssh connection to the router (Note: **openssh package** does already this):

`anc fw add ls tcp SSH 8222-8222 22-22` .

## **Schedule**
### **Remove a service cronjob event**
To remove an unwanted scheduled cronjob created by the original firmware, locate the exact name of one or more unwanted services present on `/etc/crontab` .

To **remove** a service from cronjob type:

`anc nvram add anc_sch_rem <servicename>`

`nvram commit`

`rc schedule start`

To **reactivate** the service cronjob event type:

`anc nvram delete anc_sch_rem <servicename>`

`nvram commit`

`rc schedule start`

**Example:**

Remove both the hourly cronjob event related to service: `show_mem_log` (showing ram state on log event every hour) and `check_fw` service (checking firewall rulesets every monday at a random hour in the night):

`anc nvram add anc_sch_rem show_mem_log check_fw`

`nvram commit`

`rc schedule start`

To reactivate `check_fw` service only:

`anc nvram delete check_fw`

`nvram commit`

`rc schedule start`

### **Add an user cronjob trigger event**
Create here a new cronjob trigger event (usually a script or command to be run at a certain time).

To create a new cronjob event add the entire **cronjob string** ready to be added to **crontab** typing:

`anc nvram add anc_sch_opt "<min> <hour> * * <weekday(s)> root <fullcommand>"`

`nvram commit`

`rc schedule start`

To remove it type:

`anc nvram delete anc_sch_opt "<min> <hour> * * <weekday(s)> root <fullcommand>"`

`nvram commit`

`rc schedule start`

For more explanations about **crontab**:

**https://www.unix.com/man-page/linux/5/crontab/**

**Example:**

Create 2 trigger cronjob events for router leds management (turn off in the night, turn on on daylight).

`anc nvram add anc_sch_opt "0 23 * * * root /usr/sbin/scripts/led.sh stop" "0 8 * * * root /usr/sbin/scripts/led.sh start"`

`nvram commit`

`rc schedule start`

## **Dsl Tweaking**
See the related [**wiki**](https://github.com/negan07/ancistrus/wiki/Dsl-Tweaking) page.

## **Web GUI**
To come...

## **Nvram**

Use `anc nvram < option >` for generic setting manipulation and permanent storage. 

Type `anc nvram` for nvram detailed help.

See the related usage help next.

### **Examples**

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

To empty a setting, reverting it to its default value, type:

`anc nvram set VARN "" `

`anc nvram commit` .

Or as well, to remove a setting completely, reverting it to its default value, type:

`anc nvram unset VARN`

`anc nvram commit` .

If you wanna look for previously stored value, type: 

`anc nvram get qos_enable qos_uplink_rate qos_dwlink_rate ... VARN`


or singularly with 


`anc nvram get qos_enable`

`anc nvram get qos_uplink_rate`

`anc nvram get qos_dwlink_rate`

...

`anc nvram get VARN` .

## **Nvram structure explanation**

**libscnvram** has been updated with more internal options making setting treatment easier & more flexible.

Nvram settings are included into a binary file ( `/tmp/nvram` ) containing a list of var=value separated by **NULL** endofstring (**\0**) char. 

This file is loaded from a dedicated flash partition (mounted in `/config/nvram` ) by `nvram init` and then mounted into ram ( `/tmp` ).

At the end of the nvram file there's another **NULL** (so last 2 chars are **NULLNULL**).

`var1=val1NULLvar2=val2NULL...NULLqos_dwlink_rate=15000NULLqos_disc=fq_codelNULLqos_llam=tc_stabNULLqos_ignore_dscp_ingress=1NULLNULL`


### **Nvram subvalues**

Each nvram var can also be compound of **subvars**.

Each subvar is separated by **\1** char (separator) at the end: 
first subval doesn't start with **\1** and the last doesn't finish with **\1**. 

So a var with a single subvar is equivalent to a simple var.

`varlist=var1\1var2\1var3\1...varn`


### **Nvram commit changes**

The volatile settings `/tmp/nvram` are saved permanently into its flash partition by `nvram commit` .


### **Other nvram files**

There is also another nvram file, volatile only, called `/tmp/nvram.bcm` dedicated to broadcom settings: generally not needed for this usage.

Some other nvram temporary files are located in `/tmp/nv/` and they are referred to internal system usage (firewall, wan connection, web interface ... ).


### **Options**

**anc nvram show**: nvram name=value list & status.

**anc nvram get var1 var2 ... varn**: get a var series: output is `var1=val1 var2=val2 ... varn=valn`

**anc nvram rget var1**: get the value of a single var: output is `val1` only: useful to obtain the value only.

**anc nvram set var1 val1 var2 val2 ... varn valn**: set vars.

**anc nvram unset var1 var2 ... varn**: unset vars.

**anc nvram add varlist subval1 subval2 .. subvaln**: append subvars at the end of the queue: if var not existing, create it, if val already existing shift at last.

**anc nvram append varlist subval1 subval2 .. subvaln**: same as `anc nvram add` .
	
**anc nvram delete varlist subval1 subval2 .. subvaln**: delete a subvar: if not existing, do nothing.

**anc nvram insert varlist subval1 subval2 .. subvaln**: insert a subvar at the beginning of the queue: if varlist not existing, create it, if subval already existing, shift as first.

**anc nvram change varlist subval1 subval2 ... subvalm subvaln**: make a substitution of a subval1 with a new one subval2: if varlist or subval1 not existing or subval1==subval2, do nothing.
		
**anc nvram reset**: reset to default settings.

**anc nvram init**: load nvram from flash: use with caution, will delete all settings not already committed.

**anc nvram commit**: save settings permanently to flash (equivalent of `nvram commit`).
