# Example
### Centos7.7
```vim
# System authorization information
auth --enableshadow --passalgo=sha512

# Use Network installation media
url --url="http://http://192.168.1.234/centos/centos7/7.7.1908/os/x86_64/"

# Use textual install
text

# Run the Setup Agent on first boot
firstboot --disable
ignoredisk --only-use=sda

# Keyboard layouts
keyboard --vckeymap=us --xlayouts='us'

# System language
lang en_US.UTF-8

# Network information
network --bootproto=dhcp --device=ens192 --onboot=on --noipv6 --activate
network --hostname=test-ks

# Root password
rootpw --iscrypted $6$KJZyk69x.zBpRub9$7Thk.iBpOd/0E0.a6sB0pf49cC3I5zgv9NAepBcHVLLKAHFVUYjR7VmBmHQ9lPkgsrU6PpC/pE.bfm.yuw.rg/

# System services
services --enabled="chronyd"

# System timezone
timezone Europe/Paris --isUtc

# System bootloader configuration
bootloader --append=" crashkernel=auto" --location=mbr --boot-drive=sda

# Partition clearing information
clearpart --none --initlabel
autopart --type=plain --fstype=ext4

%packages
@^infrastructure-server-environment
@base
@core
chrony
kexec-tools


%end

%post
yum -y install python3 python3-pip
pip3 install ansible
%end


# Reboot after installation

reboot
```

# Post-Install
if ansible is not installed in `%post` section
```
pip3 install ansible --user
```





# Links
- https://www.golinuxcloud.com/configure-pxe-boot-server-centos-redhat-7-linux/
- https://github.com/pykickstart/pykickstart/blob/master/docs/kickstart-docs.rst#halt
- [Kickstart: Automate PXE Client Installations](https://ahmermansoor.blogspot.com/2018/10/automate-pxe-client-installations-with-kickstart.html)
- [RHCE Training Video-Kickstart and PXE](https://www.youtube.com/watch?v=Ege95Z42kBI)