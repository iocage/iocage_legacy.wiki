### In this howto we will set up a Debian (gnu/kFreeBSD) jail. gnu/kFreeBSD is a Debian userland tailored for FreeBSD kernel.

Create an empty jail with linux specifics:

**`iocage create -e tag=debian-squeeze exec_start="/etc/init.d/rc " exec_stop="/etc/init.d/rc 0"`**

Install debootstrap on the host:

**`pkg install debootstrap`**

Grab the mountpoint for our empty jail, append /root/ to it and run debootstrap:

**`iocage get mountpoint UUID`**

**`debootstrap squeeze /iocage/jails/UUID/root/`**