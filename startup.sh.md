The **startup.sh** script must be downloaded into running router at the `/etc` dir.

See also the documentation inside the script itself.

The script can be executed once and only once and it should be deleted after being run successfully.

It initializes router for package installations downloading and installing **opkg** packages.


## How to obtain startup.sh script

Web-login the router and enable **debug mode**. 

With the default lan ip setting:

[http://192.168.0.1/setup.cgi?todo=debug](http://192.168.0.1/setup.cgi?todo=debug)

**telnet** the router ( login: **root** ):

Execute the following console commands:

`cd /etc`

`curl -k -O https://raw.githubusercontent.com/negan07/ancistrus/master/scripts/startup.sh`

`chmod 755 startup.sh`

`./startup.sh`


Follow the instructions on terminal.


## Behaviour

The script acts in this way:

* Download a file called **opkg.zip** from this repository and extract it on router ram: 
the **opkg.zip** archive contains **opkg** binary executable and the related config file **opkg.conf** .

* Update the repository packages index list.

* Install **opkg** itself to flash.

* Deletes the temporary files from router ram.

* The **startup.sh** script can be deleted after finishing.

