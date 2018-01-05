The **startup.sh** script must be downloaded into running router at the `/etc` dir.

See also the [documentation](https://raw.githubusercontent.com/negan07/ancistrus/master/scripts/startup.sh) inside the script itself.

The script can be executed once and only once and it should be deleted after being run successfully.

It initializes router for package installations downloading and installing **opkg** packages.


## How to obtain startup.sh script

Web-login the router and enable **debug mode**. 

With the default lan ip setting:

[http://192.168.0.1/setup.cgi?todo=debug](http://192.168.0.1/setup.cgi?todo=debug)

**telnet** the router ( login: **admin** or **root** on older firmwares, password, if required, is the same set on the web gui interface):

Execute the following console commands:

`cd /etc`

`curl -k -O https://raw.githubusercontent.com/negan07/ancistrus/master/scripts/startup.sh`

`chmod 755 startup.sh`

`./startup.sh`


Follow the instructions on terminal.


## Behaviour

The script acts in this way:

1. Remove some **orphan files** present into the **router filesystem** to obtain more **free space** available.

2. Download a file called **opkg.zip** from this repository and extract it on router ram: 
the **opkg.zip** archive contains **opkg** binary executable and the related config file **opkg.conf** .

3. Mount and free one of the unused local language flash partition: it will be used to contain the **opkg package infos & status** dir.

4. Enable console **auth login**.

5. Update the repository packages **index list**.

6. Install **opkg** itself to flash.

7. Delete the **temporary files** from router ram.

8. Download an auxiliary boot script called **rcS.anc** from this repository adding some features at boot stage.

9. Update the router main boot script **/usr/etc/rcS** simply appending the **rcS.anc** command invocation at the end.

10. The **startup.sh** script can be deleted after finishing.

## rcS.anc 

This auxiliary script will be run at the end of every router **boot/reboot** adding some features at boot stage. 
The most important are: 
* **opkg info/status** dedicated partition mount.
* update of the **/etc/passwd** root password in place of no password login of the web gui debug mode.
* deactivation of the **non root user login** making the router console access more sure.
* activation of the **telnet** access directly without passing through the web gui debug mode.
* some other additional stuffs.