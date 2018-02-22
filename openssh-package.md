# Openssh package

`opkg update && opkg install openssh`

Dependencies: `ancistrus-core, zlib`

Binaries included: `sshd, ssh-keygen, scp`

Config files: `/etc/sshd_config` (sshd)

## Nvram variables: 

`ssh_enable = 0|1 (0)`

`ssh_remote_enable = 0|1 (0)`

`ssh_remote_port=1-65534 (?)`

## Tested clients

Unix: `openssh-client` (ssh 7.4p1@Debian)

Windows: `putty` 0.70 .

IOS: `Termius`, `Iterminal` .

## Docs:

[**SSHD**](https://man.openbsd.org/sshd)

[**SSH-KEYGEN**](https://man.openbsd.org/ssh-keygen)

[**SCP**](https://man.openbsd.org/scp)