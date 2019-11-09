- https://www.cyberciti.biz/faq/how-to-install-kvm-on-centos-7-rhel-7-headless-server/

Download [CentOS cloud image](https://cloud.centos.org/centos/7/images/CentOS-7-x86_64-GenericCloud.qcow2.xz)
```
xz --decompress CentOS-7-x86_64-GenericCloud.qcow2.xz
```

for `virt-resize`
```
yum install  libguestfs-tools
```
add a password in user-data:
```
ssh_pwauth: True
password: passw0rd
```

create VM
```
virt-install --import --name $VM \
 --memory 2048 --vcpus 1 --cpu host \
 --disk $VM.qcow2,format=qcow2,bus=virtio \
 --disk $VM-cidata.iso,device=cdrom \
 --network bridge=br0,model=virtio \
 --os-type=linux \
 --os-variant=rhel7 \
 --graphics vnc \
 --noautoconsole
```
