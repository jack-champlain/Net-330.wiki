**IP TABLE**

<img width="689" height="406" alt="image" src="https://github.com/user-attachments/assets/b7a69692-b517-4edc-92a1-cdc8f785ec9a" />

**Border-Router-1**
```
enable
conf t
hostname Jack-Border-Router1
interface GigabitEthernet0/0
ip address 10.1.1.1 255.255.255.248
no shutdown
exit
exit
copy run start 
```
**Data-Center-Router3**
```
enable
conf t
hostname Jack-DataCenter-Router3
interface GigabitEthernet0/0
ip address 10.1.1.22 255.255.255.252
no shutdown
interface GigabitEthernet0/1
ip address 10.1.1.33 255.255.255.252
no shutdown
interface GigabitEthernet0/2
ip address 10.1.1.2 255.255.255.248
no shutdown
exit
exit 
```
**East-Router-2**
```
enable
conf t
hostname Jack-East-Router2
interface GigabitEthernet0/0
ip address 10.1.1.21 255.255.255.252
no shutdown
interface GigabitEthernet0/1
ip address 10.1.20.1 255.255.255.0
no shutdown
exit
exit
```
**West-Router4**
```
enable
conf t
hostname Jack-west-Router4
interface GigabitEthernet0/0
ip address 10.1.1.34 255.255.255.252
no shutdown
interface GigabitEthernet0/1
ip address 10.1.40.1 255.255.255.0
no shutdown
exit
exit
```
**East PC**
```
IP address is 10.19.20.2
Subnet is 255.255.255.0
Default is 10.19.20.1
```
**West PC**
```
IP is 10.19.40.2
Subnet is 255.255.255.0
Default is 10.19.40.2
```
**OSPF Config**

Border-Router1
```
enable
conf t
router ospf 1
network 10.1.1.0 0.0.0.7 area 0
exit
exit
```
West-Router-4
```
enable
conf t
router ospf 1
network 10.1.1.32 0.0.0.3 area 0
network 10.1.40.0 0.0.0.255 area 0
exit
exit
```
East Router
```
enable
conf t
router ospf 1
network 10.1.1.20 0.0.0.3 area 0
network 10.1.20.0 0.0.0.255 area 0
exit
exit
```