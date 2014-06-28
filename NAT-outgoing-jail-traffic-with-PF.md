The following is a very simple example PF configuration to NAT outgoing network traffic originating from jails. 

Sample `/etc/pf.conf`:

    # don't filter on the following interfaces
    set skip on lo
    set skip on vnet
    set skip on bridge
    set skip on epair

    set loginterface em0
    scrub on em0 all fragment reassemble
    nat on em0 inet from ! em0 to any -> em0
 
    # port forward 2222 to jail on IP 10.1.1.10
    rdr on $if inet proto tcp to port 2222 -> 10.1.1.10 port 22

    # setup a default deny policy
    block log all

    # pass all traffic to and from the local network.
    pass out quick on em0 from any to any modulate state

    # open port 2222 for SSH
    pass log on em0 proto tcp from any to any port 2222 keep state

