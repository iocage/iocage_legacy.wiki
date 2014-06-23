1. Make sure your kernel is **VIMAGE/VNET** enabled (check man page for details)
2. Enable IP forwarding with: `sysctl net.inet.ip.forwarding=1`
3. Add the physical interface to **bridge0** and assign an IP address, example: `ifconfig bridge0 addm em0 192.168.1.254 up`
In this case the IP **192.168.1.254** will become the default gateway for all jails attached to **bridge0**
4. Configure either **routing** or **NAT** to handle jail traffic
5. Configure interfaces inside jail, example: `ifconfig vnet0 192.168.1.10/24 up` `route add default 192.168.1.254`
6. Test whether you can ping the default gateway and reach any external hosts

Watch out for PF or IPFW! Traffic originating from jails needs to be allowed in/out!