Welcome to the navit wiki!

Running gpsfake on target

    $ means normal user on target (app)
    # means root on target (root)

1.) Login as a root (ssh root@TIZEN_IP)

    # systemctl stop gpsd
    # systemctl stop gpsd.socket

2.) Login as user 

    $ wget https://raw.githubusercontent.com/ukyg9e5r6k7gubiekd6/gpsd/master/gpsfake`
    $ chmod +x gpsfake`
    $ wget https://raw.githubusercontent.com/PDXostc/navit/develop/portland.nme`
    $ gpsfake -c 0.1 portland.nme`

3.) When run correctly you should see something like: 

    gpsd:ERROR: NTPD shmget(1314148402, 80, 666) fail: Permission denied
    gpsd:ERROR: NTPD shmget(1314148403, 80, 666) fail: Permission denied
    gpsd:ERROR: shmget(1196446532, 31532, 0666) failed: Permission denied
    gpsd:ERROR: shared-segment creation failed,
    gpsfake: log cycle of portland.nme begins.

