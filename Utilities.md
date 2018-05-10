### **Router Infos**
Show some useful informations from the router.

### **File Editing**
Edit a specific text file (script, config, ...). 

File must have an absolute path. If file name not existing a new file will be created on given path with `0755` attributes. 

Note that editing a binary file obtains a file failure. Moreover, a wrong editing may bring failure or unwanted results.

### **Download Nvram Settings**
Download full raw `/tmp/nvram` file settings. 

Note that this form differs from the original [**Backup Settings**](http://192.168.0.1/BAK_backup.htm&todo=cfg_init) web gui page because the obtained file is not parsed as text and contains also the additional packages project settings.

The obtained `nvram` file cannot be read/edited with a normal text viewer but only through an hex-editor or with router's `nvram show` command.

### **Restore Nvram Settings**
Restore a previously saved `nvram` settings file. File must be named `nvram` . Note that no file content check is made.