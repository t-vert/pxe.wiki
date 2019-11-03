# Install CentOS 7/8

cf. https://www.if-not-true-then-false.com/2014/centos-7-netinstall-guide/

## CentOS mirror
- Activate Network & HOSTNAME
   - ON
   - Host name
- INSTALATION SOURCE : Use mirror : http://mirror.centos.org/centos/7.7.1908/os/x86_64/

## Local mirror

### Create mirror
cf. https://wiki.centos.org/HowTos/CreatePublicMirrors

**RSYNC**
- For your first mirror synchronization, you must use one of the external mirrors providing rsync access. You can find that list here: https://centos.org/download/mirrors/

**COPY from DVD**
- https://docs.centos.org/en-US/centos/install-guide/Install_Source_Network/

```bash
# mount /dev/cdrom /mnt/media
```

```bash
# mkdir -p /var/www/html/centos/centos7/7.7.1908/os/x86_64/
```

```bash
# rsync -avHPS /mnt/media/ /var/www/html/centos/centos7/7.7.1908/os/x86_64/
```

```bash
# umount /mnt/media
```


**WIP**

On mirror open firewall:

```bash
# iptables -L
[...]
Chain IN_public_allow (1 references)
target     prot opt source               destination         
ACCEPT     tcp  --  anywhere             anywhere             tcp dpt:ssh ctstate NEW,UNTRACKED
[...]

```

```bash
# firewall-cmd --zone=public --add-port=80/tcp --permanent
```

```bash
# firewall-cmd --reload
```

```bash
# iptables -L
[...]
Chain IN_public_allow (1 references)
target     prot opt source               destination         
ACCEPT     tcp  --  anywhere             anywhere             tcp dpt:ssh ctstate NEW,UNTRACKED
ACCEPT     tcp  --  anywhere             anywhere             tcp dpt:http ctstate NEW,UNTRACKED
[...]
```

```bash
# firewall-cmd --list-all 
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: ens160
  sources: 
  services: dhcpv6-client ssh
  ports: 80/tcp
  protocols: 
  masquerade: no
  forward-ports: 
  source-ports: 
  icmp-blocks: 
  rich rules: 
```

```bash

```
## DVD

## Benchmark

- 2 CPUs x Intel(R) Core(TM) i3-6100U CPU @ 2.30GHz

OS | type |install duration (till reboot in min)| resources | comments
---|------|-|-|-
CentOS 7 | CentOS-7-x86_64-NetInstall-1908.iso | 30 | 1CPU / 2GB RAM | ADSL 8 Mbit/s - Minimal 
CentOS 7 | CentOS-7-x86_64-NetInstall-1908.iso | **5** | 2CPU / 2GB RAM | with **local** mirror - From `Begin Installation` to `Reboot`
CentOS 8 | CentOS-8-x86_64-1905-dvd1.iso | 15 | 1CPU / 2GB RAM | CPU full - GUI
CentOS 8 | CentOS-8-x86_64-1905-dvd1.iso | 14 | 4CPU / 2GB RAM | CPU 25% - GUI


- https://www.centos.org/keys/#centos-7-signing-key

```bash
yum -y install net-tools
```

```bash

```

# Install PXE

[PXE Setup on CentOS](https://wiki.centos.org/HowTos/PXE/PXE_Setup)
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

```bash
vi /var/lib/tftpboot/pxelinux.cfg/default
```

```bash
yum -y install dnsmasq
vi /etc/dnsmasq.conf
systemctl enable dnsmasq
systemctl start dnsmasq
```


- Confgure /etc/dhcpd.conf
- Restart DHCP server 

```bash
yum -y install dhcp
vi /etc/dhcp/dhcpd.conf
```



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







