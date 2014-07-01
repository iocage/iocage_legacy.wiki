### Some samples below to show iocage in action.
        
        # iocage list
        UUID                                  BOOT  STATE  TAG
        8cc4f2d1-0001-11e4-a88a-3c970ea3222f  on    up     test2
        99938f02-0001-11e4-a88a-3c970ea3222f  on    up     test4
        9af21f0a-0001-11e4-a88a-3c970ea3222f  on    up     test5
        9c23895d-0001-11e4-a88a-3c970ea3222f  on    up     test6
        9d6ac4a1-0001-11e4-a88a-3c970ea3222f  on    down   test7
        9f10ed9f-0001-11e4-a88a-3c970ea3222f  on    down   test8
        a0a39f77-0001-11e4-a88a-3c970ea3222f  on    down   test9
        a243684a-0001-11e4-a88a-3c970ea3222f  on    down   test10
        a3b7b527-0001-11e4-a88a-3c970ea3222f  on    up     test11
        a5298875-0001-11e4-a88a-3c970ea3222f  on    down   test12
        a67a8139-0001-11e4-a88a-3c970ea3222f  on    down   test13
        a86cbf8b-0001-11e4-a88a-3c970ea3222f  on    up     test14
        a9b06570-0001-11e4-a88a-3c970ea3222f  on    down   test15
        ab4cd375-0001-11e4-a88a-3c970ea3222f  on    down   test16
        ae7d32ce-0001-11e4-a88a-3c970ea3222f  on    down   test18
        b00c44b0-0001-11e4-a88a-3c970ea3222f  on    down   test19
        b265e238-0001-11e4-a88a-3c970ea3222f  on    down   test20

***

        # iocage start b00c44b0-0001-11e4-a88a-3c970ea3222f
        * Starting b00c44b0-0001-11e4-a88a-3c970ea3222f (test19)

***

        # iocage stop b00c44b0-0001-11e4-a88a-3c970ea3222f
        * Stopping b00c44b0-0001-11e4-a88a-3c970ea3222f (test19)

***

        # iocage console a86cbf8b-0001-11e4-a88a-3c970ea3222f
        Last login: Mon Jun 30 03:01:54 on pts/4
        FreeBSD 10.0-RELEASE (x230) #7: Fri Mar  7 15:06:01 NZDT 2014

        Welcome to FreeBSD!

        Before seeking technical support, please use the following resources:

        o  Security advisories and updated errata information for all releases are
        at http://www.FreeBSD.org/releases/ - always consult the ERRATA section
        for your release first as it's updated frequently.

        o  The Handbook and FAQ documents are at http://www.FreeBSD.org/ and,
        along with the mailing lists, can be searched by going to
        http://www.FreeBSD.org/search/.  If the doc package has been installed
        (or fetched via pkg install lang-freebsd-doc, where lang is the
        2-letter language code, e.g. en), they are also available formatted
        in /usr/local/share/doc/freebsd.

        If you still have a question or problem, please take the output of
        `uname -a', along with any relevant error messages, and email it
        as a question to the questions@FreeBSD.org mailing list.  If you are
        unfamiliar with FreeBSD's directory layout, please refer to the hier(7)
        manual page.  If you are not familiar with manual pages, type `man man'.

        Edit /etc/motd to change this login announcement.

        root@a86cbf8b-0001-11e4-a88a-3c970ea3222f:~ # 

***

        root@a86cbf8b-0001-11e4-a88a-3c970ea3222f:~ # ifconfig
        lo0: flags=8049<UP,LOOPBACK,RUNNING,MULTICAST> metric 0 mtu 16384
                options=600003<RXCSUM,TXCSUM,RXCSUM_IPV6,TXCSUM_IPV6>
                inet6 ::1 prefixlen 128 
                inet6 fe80::1%lo0 prefixlen 64 scopeid 0x1 
                inet 127.0.0.1 netmask 0xff000000 
                nd6 options=21<PERFORMNUD,AUTO_LINKLOCAL>
        vnet0: flags=8842<BROADCAST,RUNNING,SIMPLEX,MULTICAST> metric 0 mtu 1500
                options=8<VLAN_MTU>
                ether 02:ff:10:00:0d:0b
                nd6 options=29<PERFORMNUD,IFDISABLED,AUTO_LINKLOCAL>
                media: Ethernet 10Gbase-T (10Gbase-T <full-duplex>)
                status: active
        vnet1: flags=8842<BROADCAST,RUNNING,SIMPLEX,MULTICAST> metric 0 mtu 1500
                options=8<VLAN_MTU>
                ether 02:ff:10:00:0e:0b
                nd6 options=29<PERFORMNUD,IFDISABLED,AUTO_LINKLOCAL>
                media: Ethernet 10Gbase-T (10Gbase-T <full-duplex>)
                status: active
        root@a86cbf8b-0001-11e4-a88a-3c970ea3222f:~ # exit

***

        # iocage create -c tag=mysql01
        # iocage list|grep mysql
        cd8c71ff-00c0-11e4-b858-3c970ea3222f  off   down   mysql01

***

        # iocage df
        UUID                                  CRT     RES    QTA    USE    AVA  
        854643b9-0001-11e4-a88a-3c970ea3222f  1.00x   none   15G    604K   15.0G
        8cc4f2d1-0001-11e4-a88a-3c970ea3222f  1.00x   none   15G    592K   15.0G
        99938f02-0001-11e4-a88a-3c970ea3222f  1.00x   none   15G    592K   15.0G
        9a6f5fee-00bf-11e4-b858-3c970ea3222f  1.00x   none   15G    220K   15.0G
        9af21f0a-0001-11e4-a88a-3c970ea3222f  1.00x   none   15G    592K   15.0G
        9c23895d-0001-11e4-a88a-3c970ea3222f  1.00x   none   15G    592K   15.0G
        9d6ac4a1-0001-11e4-a88a-3c970ea3222f  1.00x   none   15G    592K   15.0G
        9f10ed9f-0001-11e4-a88a-3c970ea3222f  1.00x   none   15G    592K   15.0G
        a0a39f77-0001-11e4-a88a-3c970ea3222f  1.00x   none   15G    588K   15.0G
        a243684a-0001-11e4-a88a-3c970ea3222f  1.00x   none   15G    600K   15.0G
        a3b7b527-0001-11e4-a88a-3c970ea3222f  1.00x   none   15G    588K   15.0G
        a5298875-0001-11e4-a88a-3c970ea3222f  1.00x   none   15G    588K   15.0G
        a67a8139-0001-11e4-a88a-3c970ea3222f  1.00x   none   15G    588K   15.0G
        a86cbf8b-0001-11e4-a88a-3c970ea3222f  1.00x   none   15G    628K   15.0G
        a9b06570-0001-11e4-a88a-3c970ea3222f  1.00x   none   15G    588K   15.0G
        ab4cd375-0001-11e4-a88a-3c970ea3222f  1.00x   none   15G    588K   15.0G
        ae7d32ce-0001-11e4-a88a-3c970ea3222f  1.00x   none   15G    600K   15.0G
        b00c44b0-0001-11e4-a88a-3c970ea3222f  1.00x   none   15G    596K   15.0G
        b265e238-0001-11e4-a88a-3c970ea3222f  1.00x   none   15G    616K   15.0G
        cd8c71ff-00c0-11e4-b858-3c970ea3222f  1.00x   none   15G    204K   15.0G
