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
# mount /dev/cdrom /mnt
```

```bash
# mkdir -p /var/www/centos7/7.7.1908/os/x86_64/
```

```bash
# rsync -avHPS /mnt/ /var/www/centos7/7.7.1908/os/x86_64/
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


If a dir is unaccessible you may need to tweak your SE linux :

```bash
# tail -f /var/log/httpd/error_log
[Sun Nov 03 16:42:28.463730 2019] [autoindex:error] [pid 11375] (13)Permission denied: [client 192.168.1.21:40664] AH01275: Can't open directory for index: /var/www/centos7/7.7.1908/os/x86_64/repodata/, referer: http://192.168.1.234/centos7/7.7.1908/os/x86_64/
```

```bash
# setenforce 0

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

```bash
yum install -y tftp-server syslinux httpd xinetd dhcp*
```

```bash
vi /etc/xinetd.d/tftp
```
 and change disable to 'no'

```bash
service xinetd restart
```

Copy needed files from syslinux to the tftpboot directory;

```bash
:mkdir /tftpboot/pxelinux.cfg
```

Create a base directory for images. Create directories for each CentOS release you are supporting;
For each "Release" and "ARCH" Copy vmlinuz and initrd.img from /images/pxeboot/ directory on "disc 1" of that $Release/$ARCH to /tftpboot/images/centos/$ARCH/$RELEASE

- Confgure /etc/dhcpd.conf
- Restart DHCP server 

[Setup simple or multilevel PXE Menus](https://wiki.centos.org/HowTos/PXE/PXE_Setup/Menus)

```bash
mount xx.iso /mnt
mkdir /var/www/rhel7
cp -var /mnt/* /var/www/rhel7/
chmod -R 755 /var/www/rhel7/
vi /etc/httpd/conf.d/pxe.conf
```

```vim
Alias /rhel7 /var/www/rhel7/

<Directory /var/www/rhel7/>
Options Indexes FollowSymLinks
Order Deny,Allow
Allow from all
</Directory>
```

```bash
cp -a /usr/share/syslinux/* /var/lib/tftpboot
mkdir /var/lib/tftpboot/rhel7
cp /mnt/images/pxeboot/vmlinuz /var/lib/tftpboot/rhel7/
cp /mnt/images/pxeboot/initrd.img /var/lib/tftpboot/rhel7/
mkdir /var/lib/tftpboot/pxelinux.cfg
```


```vim

```

```bash

```







