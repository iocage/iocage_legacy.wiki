### What is a jail package?
A jail package is basically a small differential image template which can be deployed on top of vanilla jails.
The RELEASE and patch level has to match between the package and vanilla jail.

1. create a new jail `iocage create -c tag=nginx`
2. start jail `iocage start UUID` 
3. configure networking to enable internet access for this jail
4. issue `iocage record start UUID`, from now on every change will be recorded under `/iocage/jails/UUID/recorded`
5. install nginx with `pkg install nginx`
6. install any other software you might require
7. customize configuration files
8. stop recording changes with `iocage record stop UUID` optionally stop jail



