The steps below are for a VNET jail.
There are two options to get internet connectivity for jails:

* NAT
* Routed traffic

NAT is probably the easiest method for most cases.

Follow these steps to get internet connectivity inside a jail with NAT (handled in PF):

1. Enable the following sysctl's:

        net.inet.ip.forwarding=1       # Enable IP forwarding between interfaces
        net.link.bridge.pfil_onlyip=0  # Only pass IP packets when pfil is enabled
        net.link.bridge.pfil_bridge=0  # Packet filter on the bridge interface
        net.link.bridge.pfil_member=0  # Packet filter on the member interface

2. Assign an IP to your bridge0 `ifconfig 10.1.1.254/24 up` (this will become the default GW for the jail)
3. Add your physical interface (example em0) to bridge0 `ifconfig bridge0 addm em0 up`
4. Chroot to jail `iocage chroot UUID` and configure networking in `/etc/rc.conf`

        ifconfig_vnet0="10.1.1.10/24"
        defaultrouter="10.1.1.254"

5. Add nameservers to `/etc/resolv.conf`

        nameserver 8.8.4.4
        nameserver 8.8.8.8

**If you prefer to use non-logging DNS nameservers in your resolver visit [OpenNIC](http://www.opennicproject.org/nearest-servers/)** 

6. Exit from chroot
7. Configure NAT refer to [NAT-outgoing-jail-traffic-with-PF](https://github.com/pannon/iocage/wiki/NAT-outgoing-jail-traffic-with-PF)
8. Start jail `iocage start UUID`
9. Drop into jail `iocage console UUID`
10. ping default gateway 10.1.1.254, you should have a reply!
11. ping internet addresses, if all is good you should have internet access!
