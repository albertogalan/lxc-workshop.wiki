# Welcome to the lxc-workshop !

### Information 
* http://linuxcontainers.org
* [Power Point introduction containers](https://www.socallinuxexpo.org/sites/default/files/presentations/Jerome-Scale11x%20LXC%20Talk.pdf)
* [Video Introduction to containers](https://sysadmincasts.com/episodes/24-introduction-to-containers-on-linux-using-lxc)

LXC is a userspace interface for the Linux kernel containment features.
Through a powerful API and simple tools, it lets Linux users easily create and manage system or application containers

# Containers // OS level virtualization

LXC and Dockers is a set of tools manage Containers (concept) is composed by three elements
* namespaces
* cgroups
* chroot

### Namespaces
* https://en.wikipedia.org/wiki/Linux_namespaces
* https://lwn.net/Articles/531114/
* http://www.haifux.org/lectures/299/netLec7.pdf
* http://rhelblog.redhat.com/2015/07/29/architecting-containers-part-1-user-space-vs-kernel-space/

Lightweight process virtualization and Isolation of a collection of processes
Resources than can virtualiezed
* mnt  ==> mount points, filesystems
* pid ==> processes
* net ==> network stack
* ipc ==> System V IPC
* uts ==> hostname
* user ==> UIDs

### Cgroups
Isolate resources usage (memory, CPU, disk I/O, network) of a collection of processes
* https://en.wikipedia.org/wiki/Cgroups
* [Video Cgroups](https://sysadmincasts.com/episodes/14-introduction-to-linux-control-groups-cgroups)
* [LXC with Cgroups configuration, limiting the resources](http://foaa.de/old-blog/2010/05/lxc-on-debian-squeeze/trackback/index.html)

### Chroot
https://en.wikipedia.org/wiki/Chroot


## Additional information of virtualization tools 
Difference between docker and lxc
http://unix.stackexchange.com/questions/254956/what-is-the-difference-between-docker-lxd-and-lxc/

## LXC Tutorials
https://stgraber.org/2013/12/20/lxc-1-0-blog-post-series/


## Exercise

#### Install LXC in ubuntu Xenial

`sudo apt install lxc`

Check all the available commands
`lxc- (TAB)`

#### See configuration files
First is privilege containers , second is unprivilage containers

    /etc/lxc/lxc.conf ~/.config/lxc/lxc.conf new configuration
    /etc/lxc/default.conf  ~/.config/lxc/default.conf  # default configuration
    /var/lib/lxc  ~/.local/share/lxc  #where containers are located
    /var/lib/lxcsnaps  ~/.local/share/lxcsnaps
    /var/cache/lxc  ~/.cache/lxc

Container Configuration
    http://manpages.ubuntu.com/manpages/zesty/man5/lxc.container.conf.5.html

List if current installation is correctly done
    `lxc-checkconfig`

List all the available templates
    `ls /usr/share/lxc/templates/`

Create default configuration file ~.config/lxc/default.conf

    lxc.mount.entry = /data  data  none bind,create=dir 0 0
    lxc.network.type = veth
    lxc.network.link = lxcbr0
    lxc.network.flags = up
    lxc.network.hwaddr = 00:16:3e:xx:xx:xx
    lxc.id_map = u 0 100000 65536
    lxc.id_map = g 0 100000 65536
    lxc.start.auto = 0


#### MOUNT FILE SYSTEM 
    lxc.mount.entry = /data       data     none bind,create=dir 0 0
    We can create mount point from the host to the container similar as /etc/fstab

#### NETWORK
    lxc.network.type = veth
    lxc.network.flags = up
    lxc.network.link = lxcbr0
    lxc.network.ipv4 = 10.3.0.24
    lxc.network.ipv4.gateway = auto
    We can create a static ip or dynamic one, in this case is a static one.

####  UID Mappings
    lxc.id_map   
    u user
    g group
    0 the first userid as seen in the user namespace on the container
    100000 the translation in the host
    65536 range of users
    UID Mapping is used to "translate the userid in the container to the userid in the host"

#### options to have in the container
    lxc.ephemeral
    ephmeral properties when a container is shutdown automatically is eliminated.

#### INCLUDE
    lxc.include = /usr/share/lxc/config/ubuntu.common.conf
    lxc.include = /usr/share/lxc/config/basic.conf
    we also can include other configuration from other files

#### Start automatically
    lxc.start.auto = 1
    when host boot automatically start

##### Container Hooks // start scripts
hooks are programs or scripts which can be execute at various times in a container
    lxc.hook.pre-start (called before any initialization is done)
    lxc.hook.pre-mount (called after creating the mount namespace but before mounting anything)
    lxc.hook.mount (called after the mounts but before pivot_root)
    lxc.hook.autodev (identical to mount but only called if using autodev)
    lxc.hook.start (called in the container right before /sbin/init)
    lxc.hook.post-stop (run after the container has been shutdown)
    lxc.hook.clone (called when cloning a container into a new one

## Continue with exercise

Create a container
    lxc-create -t download -n base01 -- -d ubuntu -r xenial -a amd64

#### Chroot   add user
    sudo chroot ./.local/share/lxc/base01/rootfs
    userdel ubuntu
    adduser username

if this doesnt work try this
    lxc-start -n base01
    lxc-attach -n base01
    adduser username

### Next steps
* Install sshd service
* Copy a ssh-key
* Test that we can enter with our user and ssh-key
* Clone and start the container with `lxc-clone -o base01 -n u1`
* Ping u1.lxc
* Ssh in new container created u1 (start if not started) , 
* Install an graphical application ie (firefox, chrome, gimp or libreoffice)
* Install graphical minimal graphical environment with "xorg" package 
* X11 Fordportwarding with "ssh -Y container.lxc"
* open the program created in the container

### Next steps cloning with aufs
* stop container u1
* create a snapshot with aufs filesystem with "lxc-clone -s aufs -o u1 -n uu1
* start new container created

### Next steps automating process through bash scripts
* 

### Network LXC
https://gist.github.com/maxivak/1e197ca600499ae2a0b60d8dfa207864