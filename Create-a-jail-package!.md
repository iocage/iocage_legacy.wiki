**This is automated in version 1.3 - please refer to manual page (record,package,import)**

### What is a jail package?
A jail package is basically a small differential image template which can be deployed on top of vanilla jails.
The RELEASE and patch level has to match between the package and vanilla jail.

iocage uses the **record** function for this, which is a **unionfs** mount under the hood.

The resulting package can be stored on a web server with an optional MD5 checksum ready to be deployed anywhere.

1. create a new jail `iocage create -c tag=nginx`
2. start jail `iocage start UUID` 
3. configure networking to enable internet access for this jail
4. issue `iocage record start UUID`, from now on every change will be recorded under `/iocage/jails/UUID/recorded`
5. install nginx with `pkg install nginx`
6. install any other software you might require
7. customize configuration files
8. once finished, stop recording changes with `iocage record stop UUID` optionally stop jail
9. examine `/iocage/jails/UUID/recorded`, run `find /iocage/jails/UUID/recorded -type f`
10. remove any unnecessary files, make final customization/changes
11. tar up directory `tar -cvJf $home/nginx.tar.xz -C /iocage/jails/UUID/recorded .`
12. optionally create an MD5 checksum

**The resulting `nginx.tar.xz` can now be deployed on top of any new vanilla jail!**

1. create new jail `iocage create -c`
2. get full path `iocage get mountpoint UUID` (you will need to append /root in the next step)
3. deploy package `tar -xvf $home/nginx.tar.xz -C /iocage/jails/UUID/root`
4. start jail `iocage start UUID`
5. examine your changes and packages - they are all there!

Enjoy!
