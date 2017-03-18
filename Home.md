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


### Namespaces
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

Install LXC in ubuntu Xenial

`sudo apt install lxc`




























