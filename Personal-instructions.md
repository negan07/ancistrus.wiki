# **Services**
Running a router service (firewall, wan, wlan, schedule ...) through `rc` cmd the router is able to execute commands or scripts _before_ and _after_ the service itself: this allows a deeper integration with original firmware purposes, like service pre-configurations, service inhibitions or post-modifications on running services.

**service** can be one of these common: `wan` (connection), `wlan` (wifi), `firewall` (ruleset), `schedule` (cronjob events) but also the others can be treated.

## **PRE service scripts**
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

## **POST service scripts**
Located in: `/etc/init.d/rc.post`

Stored in: `/usr/etc/init.d/rc.post`

To add a command, edit with the internal editor `vi` the related post script: 

`vi /etc/init.d/rc.post/<service>_post` 

Press `i` then make additions before `exit 0` then save it pressing <ESC> then `:wq` (press: `:q!` to exit without saving) .

Restart service with: 

`rc <service> restart`

Store modifications permanently with: 

`cp -f /etc/init.d/rc.post/<service>_post /usr/etc/init.d/rc.post/`

## **Personal Post wifi commands**
To add a post wifi command, type:

`anc nvram add anc_wlan_opt "<postcmdtorun>"`

To remove a previously inserted rule type:

`anc nvram del anc_wlan_opt "<postcmdtorun>"`

Empty command list typing:

`anc nvram unset anc_wlan_opt`

Store modificated settings typing:

`nvram commit`

Restart service with: 

`rc wlan restart`

## **Runlevel scripts**
Similar to classic Debian machines boot startup sequence, after running `/usr/etc/rcS` init script, the router executes `/etc/init.d/rcS/K[0-9][0-9]*` then `/etc/init.d/rcS/S[0-9][0-9]*` scripts present as symlinks in alphabetical order. 

Commands are numbered from `[K/S]00` to `[K/S]99` . 

While classic Debian has many runlevel typically named `rc.[0-6]` ... in this router there is only one common runlevel named `S` .

Runlevel boot can be disabled at all typing: `nvram set anc_boot_disable=1`

Runlevel boot can be enabled at all typing: `nvram unset anc_boot_disable`

### **K runlevel**
`/etc/init.d/rcS.d/K*` commands are run with `stop` parameter and they are historically used to stop previous runlevel services: in this tiny stage, there is only one runlevel so it is generally used to kill unwanted or useless processes run at boot by the router itself. 

A common example of `K` runlevel usage is the usb [**printserver/airprint**](https://github.com/negan07/ancistrus/wiki/Service-Inhibitions#printserver) service: this stuff is not present as rc service but it's run directly at the end of common boot stage. For this reason service inhibition script cannot be used and `K` runlevel comes in help.

Runlevel `K` stage boot can be disabled typing: `nvram set anc_kscripts_disable=1`

Runlevel `K` stage boot can be enabled typing: `nvram set anc_kscripts_disable=0`

Add a kill command typing:

`anc nvram add anc_kill_opt <cmd>`

Remove a kill command typing:

`anc nvram del anc_kill_opt <cmd>`

Empty kill command list typing:

`anc nvram unset anc_kill_opt`

Store modificated settings typing:

`nvram commit`

Settings will be applied at next reboot.

### **S runlevel**
`/etc/init.d/rcS.d/S*` commands are run with 'start' parameter and they are historically used to run services at the current runlevel.

A common example of `S` runlevel usage is openssh `sshd` daemon startup at boot.

Runlevel `S` stage boot can be disabled typing: `nvram set anc_sscripts_disable=1`

Runlevel `S` stage boot can be enabled typing: `nvram set anc_sscripts_disable=0`

Add a kill command typing:

`anc nvram add anc_startup_opt <cmd>`

Remove a kill command typing:

`anc nvram del anc_startup_opt <cmd>`

Empty kill command list typing:

`anc nvram unset anc_startup_opt`

Store modificated settings typing:

`nvram commit`

Settings will be applied at next reboot.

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

Save rules permanently typing:

`anc nvram add anc_fwup_opt "<rule>"`

Delete a previously inserted rule typing:

`anc nvram del anc_fwup_opt "<rule>"`

Empty rules typing:

`anc nvram unset anc_fwup_opt`

**Example:**

Create a ruleset for an inbound ssh connection to the router (Note: **openssh package** does already this):

Create the ruleset typing:

`anc fw add ls tcp SSH 8222 22` .

Save rule with:

`anc nvram add anc_fwup_opt "anc fw add ls tcp SSH 8222 22"`

`nvram commit`