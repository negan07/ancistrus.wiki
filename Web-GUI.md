**Web-GUI** is included into [**ancistrus-core**](https://github.com/negan07/ancistrus/wiki/ancistrus-core-package) package since version **1.0.0** .

Language: _English_ (some inside javascripts may mantain the selected language).

Created to simplify all the router management like _service settings_, _configurations_, _tunings_, _packagings_. 

It can be reached at [**this link**](http://192.168.0.1/anc_index.htm) or through the **ANCISTRUS** top menu link.

Browser **cache regeneration** may be recommended at first usage (press: **F5**).

The **Package Manager** ([**opkg**](https://github.com/negan07/ancistrus/wiki/opkg-package)) web-GUI section is included since version **0.3.6** .

If [**opkg**](https://github.com/negan07/ancistrus/wiki/opkg-package) **0.3.6** already installed, force a reinstall typing:

`opkg update`

`opkg install --force-reinstall opkg`

If needed, do the same for the other packages (**qos-sqm**, **openssh**, ...).

Each page internally contains **help links** redirecting to the related section of this **wiki board**.

The left **Menu list** is compound of many links & sub-sections: each sub-menu is dynamically populated when installing/removing a package belonging to the relative section (press: **F5** to refresh the menu blocks).

**Home**

With general purpose informations.

**Package Manager**

Install/Remove/Update/Upgrade/View _.ipk_ packages.

**Core Setup**

With **ancistrus-core** package features like _dsl tweaking_ & more.

**Management**

Contains router **administration** management packages (_ssh_ & similar).

**Networking**

Contains **network** manipulation packages (_qos_, bandwidth measurements & more).

**Storage**

Contains packages involving the **usb storage devices** (disk monitor tools & download managers).

**General**

Contains general purpose packages **not classified** into the other categories.

**Footer** includes the project page links, Disclaimer and License.