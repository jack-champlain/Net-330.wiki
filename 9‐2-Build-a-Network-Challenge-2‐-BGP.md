**Vermont ISP**
```
enable
conf t
hostname Vermont-Isp
interface fastethernet0/0
ip address 192.168.1.1 255.255.255.252
no shutdown
interface fastethernet0/1
ip address 192.168.2.1 255.255.255.252
no shutdown
router bgp 1010
neighbor 192.168.2.2 remote-as 3033
neighbor 192.168.1.2 remote-as 2054
network 192.168.1.0 mask 255.255.255.252
```
**BTV Router**
```
enable
conf t
interface fastethernet0/1
ip address 192.168.2.2 255.255.255.0 
ip route 0.0.0.0 0.0.0.0 192.168.2.1
router bgp 3033
neighbor 192.168.2.1 remote-as 1010
redistribute ospf 1
network 192.168.2.0 mask 255.255.255.252
```
**Pacific ISP**
```
enable
conf t
hostname Pacific-Router
interface FastEthernet 0/0
ip address 192.168.1.2 255.255.255.252
no shutdown
interface fastethernet0/1
ip address 192.168.3.1 255.255.255.252
no shutdown
interface serial0/1/0
ip address 192.168.4.1 255.255.255.252
no shutdown
router bgp 2054
neighbor 192.168.1.1 remote-as 1010
neighbor 192.168.3.2 remote-as 34908
neighbor 192.168.4.2 remote-as 5132
network 192.168.3.0 mask 255.255.255.252
network 192.168.4.0 mask 255.255.255.252
```
**Customer Router**
```
enable
conf t
hostname Customer-Router
interface fastethernet0/0
ip address 10.200.24.1 255.255.255.0
no shutdown
interface serial0/1/0
ip address 192.168.4.2 255.255.255.252
no shutdown
router bgp 5132
neighbor 192.168.4.1 remote-as 2054
network 10.200.24.0 mask 255.255.255.0
```
**Partner Router**
```
enable
conf t
hostname Partner-Router
interface fastethernet0/0
ip address 192.168.3.2 255.255.255.252
no shutdown
interface fastethernet0/1
ip address 10.15.6.1 255.255.255.0
no shutdown
router bgp 34908
neighbor 192.168.3.1 remote-as 2054
network 10.15.6.0 mask 255.255.255.0
```