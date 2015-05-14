Welcome to the navit wiki!

Running gpsfake on target

$ means normal user on target (app)

\# means root on target (root)

1.) Login as a root (ssh root@TIZEN_IP)

`# systemctl stop gpsd`

`# systemctl stop gpsd.socket`

2.) Login as user 

`$ wget https://raw.githubusercontent.com/ukyg9e5r6k7gubiekd6/gpsd/master/gpsfake`

`$ chmod +x gpsfake`

`$ wget https://raw.githubusercontent.com/PDXostc/navit/develop/portland.nme`

`$ gpsfake -c 0.1 portland.nme`
