# Pre-requisites
- installation source is accessible from: 
  - a [local repository/mirror](https://github.com/t-vert/pxe/wiki/_new#create-mirror)
  - [Chapter 5. Creating installation sources for Kickstart installations](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/performing_an_advanced_rhel_installation/creating-installation-sources-for-kickstart-installations_installing-rhel-as-an-experienced-user)
# PXE server installation

[PXE Setup on CentOS](https://wiki.centos.org/HowTos/PXE/PXE_Setup)
- [Chapter 12. Preparing to install from the network using PXE](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/performing_an_advanced_rhel_installation/preparing-for-a-network-install_installing-rhel-as-an-experienced-user)
- [RHEL7 - Chapter 23. Preparing for a Network Installation](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/installation_guide/chap-installation-server-setup)
- [CentOS - Installation Source on a Network](https://docs.centos.org/en-US/centos/install-guide/Install_Source_Network/)
- https://www.golinuxcloud.com/configure-pxe-boot-server-centos-redhat-7-linux/


```bash
yum install -y tftp-server syslinux httpd xinetd dhcp*
```

```bash
# sed -i '/disable/ s/yes/no/' /etc/xinetd.d/tftp
```

```bash
# systemctl enable xinetd
# systemctl start xinetd
```

Copy needed files from syslinux to the tftpboot directory;

```bash
cp -r /usr/share/syslinux/* /var/lib/tftpboot
mkdir /var/lib/tftpboot/centos7
cp /var/www/html/centos/centos7/7.7.1908/os/x86_64/images/pxeboot/{initrd.img,vmlinuz} /var/lib/tftpboot/centos7
mkdir /var/lib/tftpboot/pxelinux.cfg
```


[Edit the Boot Menu](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/anaconda_customization_guide/sect-boot-menu-customization)
```bash
vi /var/lib/tftpboot/pxelinux.cfg/default
```

`/var/lib/tftpboot/pxelinux.cfg/default` 
```vim
default menu.c32
prompt 0
timeout 300
ontimeout 2

menu title PXE Boot Menu
label 1
  menu label ^1 - Install CentOS 7 x64 with Local http Repo
  kernel centos7/vmlinuz
  append initrd=centos7/initrd.img showopts  method=http://192.168.1.234/centos/centos7/7.7.1908/os/x86_64/ devfs=nomount ks=http://192.168.1.234/kickstart/kickstart.conf 

label 2
  menu label ^2 - Boot from local media
  localboot 0xffff

```

- Confgure /etc/dhcpd.conf
- Restart DHCP server 

```bash
yum -y install dhcp
vi /etc/dhcp/dhcpd.conf
```

`/etc/dhcp/dhcpd.conf` 
- `192.168.1.234` is the IP of the PXE server
```vim
#
# DHCP Server Configuration file.
#   see /usr/share/doc/dhcp*/dhcpd.conf.example
#   see dhcpd.conf(5) man page
#

allow bootp;
allow booting;
max-lease-time 1200;
default-lease-time 900;
log-facility local7;

option ip-forwarding    false;
option mask-supplier    false;

   subnet 192.168.1.0 netmask 255.255.255.0 {

       option  routers   192.168.1.1;
       option  domain-name-servers  192.168.1.1;
       range 192.168.1.240 192.168.1.249;
       next-server 192.168.1.234;
       filename "pxelinux.0";
   }

```


add service to the firewall
```bash
firewall-cmd --add-service=dns --permanent
firewall-cmd --add-service=dhcp --permanent
firewall-cmd --add-service=tftp --permanent
firewall-cmd --reload
```

[Setup simple or multilevel PXE Menus](https://wiki.centos.org/HowTos/PXE/PXE_Setup/Menus)

```bash


```



```bash

```




```bash

```

# Post-Installation

- https://www.centos.org/keys/#centos-7-signing-key

```bash
yum -y install net-tools
```

```bash

```

# Links
- [Setup a PXE Boot Server in RHEL/CentOS 7](https://ahmermansoor.blogspot.com/2018/10/setup-pxe-boot-server-in-rhel-centos-7.html)
- [Preparing for a Network Installation](https://docs.centos.org/en-US/centos/install-guide/pxe-server/)
- [Install PXE Boot server for automated install RHEL 8 and CentOS 8](https://www.osradar.com/install-pxe-boot-server-for-automated-install-rhel-8-and-centos-8/)

## Localboot
- [The type specifies the local drive number to boot from; 0x00 is the primary floppy drive and 0x80 is the primary hard drive. ](https://wiki.syslinux.org/wiki/index.php?title=SYSLINUX)
- {0x80 specifies the primary hard drive. The default 0xffff is decimal minus 1 and is supposed to automatically boot the first drive but only on newer BIOSes](https://forums.fedoraforum.org/showthread.php?190666-Can-not-boot-windows-xp-after-installing-fedora-9)


