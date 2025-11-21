**Champlain College Router**
```
enable
conf t
ipv6 general-prefix champ-pre 2620:E4:C000::/64
interface fastethernet0/1
ipv6 address 2620:E4:C000::1/64
no shutdown
exit
ipv6 unicast-routing
```
Go to Champlain Host and pick automatic for ipv6 address

**Middlebury Router**
```
enable
conf t
ipv6 general-prefix midd-pre 2001:1890:139D::/64
interface fastethernet0/1
ipv6 address 2001:1890:139D::/64
no shutdown
exit
ipv6 unicast-routing
```
Go to Middlebury host and pick automatic for ipv6 address

**VTEL**
```
enable
conf t
ipv6 unicast-routing
int FastEthernet 0/0
ipv6 address 1800:2200:185::/64 eui-64
no shutdown
exit
do show ipv6 interface brief
```
**CC Router**
```
enable
conf t
interface fastEthernet 0/0
ipv6 address autoconfig
no shutdown
exit
do show ipv6 interface brief
```
**M Router**
```
enable
conf t
interface fastEthernet 0/0
ipv6 address autoconfig
no shutdown
exit
do show ipv6 interface brief
```
**Enable Rip**

**CC Router**
```
enable
conf t
interface FastEthernet 0/0
ipv6 rip process1 enable
interface FastEthernet 0/1
ipv6 rip process1 enable
```
**M Router**
```
enable
conf t
interface FastEthernet 0/0
ipv6 rip process1 enable
interface FastEthernet 0/1
ipv6 rip process1 enable
```
**VTEL Router**
```
enable
conf t
interface FastEthernet 0/0
ipv6 rip process1 enable
```