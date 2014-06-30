**This is a tested real world set up with VNET jails running IPFW and the host running both PF and IPFW. IPFW was set to allow all traffic to simplify this example.**

### The host

The host has the following relevant configuration needed to support VNET jails **(these are relevant snippets only)**:

**`/etc/sysctl.conf`:**

        net.inet.ip.forwarding=1
        net.link.bridge.pfil_onlyip=0
        net.link.bridge.pfil_bridge=0
        net.link.bridge.pfil_member=0
        security.bsd.unprivileged_read_msgbuf=0
        security.jail.allow_raw_sockets=1
        # Required for postgres
        security.jail.sysvipc_allowed=1
        # Required for smb
        security.jail.mount_allowed=1
        # This is only for routing tables if any 
        # (do not create default routing tables for all FIB's)
        net.add_addr_allfibs=0

**`/etc/rc.conf`:**

        cloned_interfaces="bridge0 bridge1"
        ifconfig_bridge0="inet 10.1.1.254 netmask 255.255.255.0 up"
        pf_enable="YES"
        pflog_enable="YES"
        firewall_enable="YES"
        firewall_type="open"
        iocage_enable="YES"

`/etc/pf.conf`:

        # MACROS --------------------------------
        if  = "{" em0 "}"
        int_if = "{" bridge epair vnet "}"

        # TABLES --------------------------------
        table <abusive_hosts> persist
        table <ssh_abusers> persist

        # don't filter on the loopback, VNET and bridge
        set skip on lo
        set skip on vnet
        set skip on bridge
        set skip on epair

        set loginterface em0

        # TRAFFIC NORMALIZATION ------------------
        scrub on $if all fragment reassemble

        # QUEUEING -------------------------------

        # TRANSLATION ----------------------------
        nat on em0 inet from ! em0 to any -> em0

        # port forward http to jail (varnish)
        rdr on $if inet proto tcp to port 80 -> 10.1.1.10 port 80

        # PACKET FILTERING -----------------------
        # setup a default deny policy
        block log all
        block in quick from <abusive_hosts>
 

