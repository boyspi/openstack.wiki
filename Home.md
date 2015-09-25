Install open stack Controller,compute, Cinder(Storage)

- Config network for controller 


cd  /etc/sysconfig/network-scripts
cp ifcfg-eno1
cp ifcfg-eno1  ifcfg-br-ex

แก้ไขไฟล์ ifcfg-br-ex

TYPE=OVSBridge
BOOTPROTO=static
DEFROUTE="yes"
IPV4_FAILURE_FATAL="no"
IPV6INIT="yes"
IPV6_AUTOCONF="yes"
IPV6_DEFROUTE="yes"
IPV6_FAILURE_FATAL="no"
NAME="eno1"
UUID="51c84f95-8c37-444c-bfd7-afa69881a0c8"
HWADDR=80:c1:6e:e9:0f:f5
DEVICE="br-ex"
DEVICETYPE="ovs"
ONBOOT="yes"
DNS1=8.8.8.8
IPADDR=192.168.50.113
PREFIX=24
GATEWAY=192.168.50.95
IPV6_PEERDNS=yes
IPV6_PEERROUTES=yes


แก้ไข ifcfg-eno1

TYPE="OVSPort"
NAME="eno1"
UUID="51c84f95-8c37-444c-bfd7-afa69881a0c8"
DEVICE="eno1"
DEVICETYPE=ovs
OVS_BRIDGE=br-ex
ONBOOT="yes"
HWADDR=80:c1:6e:e9:0f:f5


