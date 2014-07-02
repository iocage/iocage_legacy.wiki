### To start a jail with a shared IP based networking (non VNET) follow these steps.

**Assumptions:**

You either have a working NAT or shared IP set up which is part of your LAN.

**Turn VNET off:**

`iocage set vnet=off UUID`

**Set the shared IP and pin it to the right interface:**

`iocage set ip4_addr="em0|10.1.1.10/24"`

**Start jail:**

`iocage start UUID`

**Drop into jail and try to install some package:**

`iocage console UUID`
`pkg install tmux`

If your network is set up the right way pkg will fetch the package from an online repo.
For non VNET jails you don't need to specify a default gateway.

