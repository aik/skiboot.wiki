Here is the test image:
[skiboot image](nosnarf/skiboot.lid.xz)

Installing:

`sshpass -p 0penBmc rsync -P p/skiboot/skiboot.lid.xz root@yc02gobmc.lalala.com:/usr/local/share/pnor/PAYLOAD`

where: yc02gobmc.lalala.com - BMC