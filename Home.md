# Welcome to the lxc-workshop !

### information 
http://linuxcontainers.org

[Video Introduction to containers](https://sysadmincasts.com/episodes/24-introduction-to-containers-on-linux-using-lxc)

LXC is a userspace interface for the Linux kernel containment features.
Through a powerful API and simple tools, it lets Linux users easily create and manage system or application containers


# Containers // OS level virtualization
[Video Introduction](https://sysadmincasts.com/episodes/24-introduction-to-containers-on-linux-using-lxc)

LXC and Dockers is a set of tools manage Containers (concept) is composed by three elements
* namespaces
* cgroups
* chroot


#### Namespaces
https://en.wikipedia.org/wiki/Linux_namespaces
https://lwn.net/Articles/531114/
http://www.haifux.org/lectures/299/netLec7.pdf

Lightweight process virtualization and Isolation of a collection of processes
Resources than can virtualiezed
* mnt  ==> mount points, filesystems
* pid ==> processes
* net ==> network stack
* ipc ==> System V IPC
* uts ==> hostname
* user ==> UIDs

#### Cgroups
Isolate resources usage (memory, CPU, disk I/O, network) of a collection of processes

#### Chroot


## Exercise

#### Install LXC in ubuntu Xenial

`sudo apt install lxc`

check all the available commands

`lxc- (TAB)`

`
lxc-attach           lxc-create           lxc-snapshot
lxc-autostart        lxc-destroy          lxc-start
lxc-cgroup           lxc-device           lxc-start-ephemeral
lxc-checkconfig      lxc-execute          lxc-stop
lxc-checkpoint       lxc-freeze           lxc-top
lxc-clone            lxc-info             lxc-unfreeze
lxc-config           lxc-ls               lxc-unshare
lxc-console          lxc-monitor          lxc-usernsexec
lxc-copy             lxc-net              lxc-wait

`

List if current installation is correctly done

`lxc-checkconfig`




























