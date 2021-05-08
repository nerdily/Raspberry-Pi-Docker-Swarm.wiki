Ok, this is cool as shit. Basically RAID across cluster nodes instead of across local disks. Sweet.

`apt install glusterfs-server`

And then to make sure it starts on boot (on each node):
`systemctl enable glusterd`