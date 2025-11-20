**Block the 192.168.11.0/24 network from entering (inbound serial 0/0/0) on Router 3 using a Standard ACL R3**
```
enable
conf t
ip access-list standard STND-1


deny 192.168.11.0 0.0.0.255
permit any
exit
int serial 0/0/0

ip access-group STND-1 in

exit
```
**Block network 192.168.10.0/24 from reaching the Internet. R2**
```
enable
conf t

ip access-list extended Bonus1
deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210
exit
interface Serial 0/2/0
ip access-group Bonus1 in
```
**Config Network to deny ISP to file Server, but allow from any other device**
```
enable
configure t

ip access-list extended EXTRA-1
deny ip 200.200.200.0 0.0.0.3 host 192.168.20.210
permit ip any any
exit
interface serial 0/2/0
ip access-group EXTRA-1 in
```
**Only Web access to web server**
```
enable
configure t

ip access-list extended EXTRA-2
permit tcp any host 192.168.20.201 eq www
exit
interface FastEthernet 0/0
ip access-group EXTRA-2 out
```