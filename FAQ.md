**What is iocage?**
* iocage is jail management script aiming to simplify jail administration tasks as much as possible.

**What is a jail?**
* Jail is a FreeBSD OS virtualization technology enabling to run multiple copies of the operating system.

**Can I run a firewall inside a jail?**
* Yes, IPFW is supported. PF is not supported inside the jail - though you can still enable PF for the host itself. If you plan on using **IPFW** inside a jail make sure **securelevel** is set to **2** (default is 3).

**Can I enable both IPFW and PF at the same time?**
* Yes, make sure you allow traffic on both in/out for your jails.

**Can I create custom jail templates?**
* Yes, and thin provision them too!

**What is a jail clone?**
* Clones are cloned with ZFS, these are fully writable copies of the source jail.

**Can I limit the CPU and Memory use?**
* Yes. 