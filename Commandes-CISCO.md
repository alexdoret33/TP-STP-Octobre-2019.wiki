Commandes TP Spanning Tree :

### Router 0 :
```
enable
conf t
hostname lerouter
interface fa 0/0
ip add 10.0.10.1 255.255.255.0
no shut
exit
interface fa 0/1
ip add 10.0.20.1 255.255.255.0
no shut
exit
```
### Vlans sur le routeur :
```
vlan 10 name Vlan10
vlan 20 name Vlan20
vlan 30 name Vlan30
vlan 40 name Vlan40
vlan 50 name Vlan50
vlan 60 name Vlan60
vlan 70 name Vlan70
vlan 80 name Vlan80
exit
wr
```
### Mode Trunk :

### Switch 1:
```
conf t
interface range fa0/1-7
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40,50,60,70,80
exit
exit
wr
```
### Switch 2:
```
conf t
interface range fa0/1-5
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40,50,60,70,80
exit
exit
wr
```

### Switchs d'accès :
### S1:
```
conf t
interface fa0/2
switchport access vlan 10
exit
interface fa0/3
switchport access vlan 20
exit
interface fa0/1
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
exit
interface fa0/4
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
exit
exit
wr
```
### S2:
```
conf t
interface fa0/2
switchport access vlan 30
exit
interface fa0/3
switchport access vlan 40
exit
interface fa0/1
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
exit
interface fa0/4
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
exit
interface fa0/5
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
exit
exit
wr
```
### S3:
``` 
conf t
interface fa0/1
switchport access vlan 50
exit
interface fa0/2
switchport access vlan 60
exit
interface range fa0/3-5
switchport mode trunk
switchport trunk allowed vlan 50,60,70,80
exit
exit
wr
```
### S4:
```
conf t
interface fa0/1
switchport access vlan 70
exit
interface fa0/2
switchport access vlan 80
exit
interface range fa0/3-6
switchport mode trunk
switchport trunk allowed vlan 50,60,70,80
exit
exit
wr
```

### LACP Switch de Distri :

### Mêmes commandes sur les deux Switchs de Distri :
```
conf t
interface range fa0/2-3
channel-protocol lacp
channel-group 1 mode active
no shut
exit
exit
wr
```
### Spanning tree (à appliquer sur tous les routeurs, en changeant les VLANs):
```
conf t
spanning-tree mode rapid-pvst
spanning-tree vlan 10-80 root primary
```
### Sur les Switchs d'accès (uniquement les interfaces reliées à un pc) :
```
conf t
int range fa0/1-2
spanning-tree portfast
exit
exit
wr
```