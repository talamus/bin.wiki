Install `sshfs` and test that mounting works from command line.

Add the following to `/etc/fstab`:

```text
sshfs#deluge@192.168.0.99: /mnt/RaspberryDeluge fuse defaults,user,uid=1000,gid=1000,allow_other,reconnect,delay_connect,ConnectTimeout=5,ServerAliveInterval=5,ServerAliveCountMax=0,IdentityFile=/root/.ssh/deluge_id_rsa 0 0
```