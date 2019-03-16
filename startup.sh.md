The **startup.sh** script must be downloaded into running router at the `/etc` dir.

See also the [**documentation**](https://raw.githubusercontent.com/negan07/ancistrus/master/scripts/startup.sh) inside the script itself.

The script can be executed once and only once and it should be deleted after being run successfully.

It initializes router for package installations downloading and installing the essential packages including [**opkg**](https://github.com/negan07/ancistrus/wiki/opkg-package) itself and [**ancistrus-core**](https://github.com/negan07/ancistrus/wiki/ancistrus-core-package) .

## How to obtain startup.sh script
Web-login the router and enable **debug mode**. 

With the default lan ip setting:

[http://192.168.0.1/setup.cgi?todo=debug](http://192.168.0.1/setup.cgi?todo=debug)

**telnet** the router ( login: **admin** or **root** on older firmwares; password, if required, is the same set on the web gui interface):

Execute the following console commands:

    cd /etc
    curl -k -O https://raw.githubusercontent.com/negan07/ancistrus/master/scripts/startup.sh
    chmod 755 startup.sh
    ./startup.sh

Follow the instructions on terminal.

## Behaviour
The script acts in this way:

1. Remove some **orphan files and dirs** present into the **router filesystem** to improve **free space** available for packages.

2. Download a file called **opkg.zip** from this repository and extract it on router ram: 
the **opkg.zip** archive contains [**opkg**](https://github.com/negan07/ancistrus/wiki/opkg-package) binary executable and the related config file **opkg.conf** .

3. Update the repository packages **index list**.

4. Install the essential packages including [**ancistrus-core**](https://github.com/negan07/ancistrus/wiki/ancistrus-core-package) and [**opkg**](https://github.com/negan07/ancistrus/wiki/opkg-package) itself to flash.

5. Delete the **temporary files** from router ram.

6. The **startup.sh** script can be deleted after finishing.
