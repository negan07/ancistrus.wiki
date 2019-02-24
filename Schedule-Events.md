This section treats scheduled cronjob events.

## **Add a personal cronjob trigger event**
Create a new cronjob trigger event (usually a script or command to be run at a certain time).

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

    anc nvram add anc_sch_opt "0 23 * * * root /usr/sbin/scripts/led.sh stop" "0 8 * * * root /usr/sbin/scripts/led.sh start"

`nvram commit`

`rc schedule start`

## **Disable an original cronjob service event**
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

    anc nvram add anc_sch_rem show_mem_log check_fw

`nvram commit`

`rc schedule start`

To reactivate `check_fw` service only:

`anc nvram delete check_fw`

`nvram commit`

`rc schedule start`