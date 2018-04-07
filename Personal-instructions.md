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

**Examples:**

Add some command after **wifi restart** event:

`vi /etc/init.d/rc.post/wlan_post`

Press `i` then make additions before `exit 0` then save it pressing <ESC> then `:wq` (press: `:q!` to exit without saving) .

Restart service with: 

`rc wlan restart`

Store modifications permanently with: 

`cp -f /etc/init.d/rc.post/wlan_post /usr/etc/init.d/rc.post/`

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