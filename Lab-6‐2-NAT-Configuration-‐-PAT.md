## Router 1 Config

R1(config)#interface FastEthernet0/0

R1(config-if)#ip address 192.168.0.1 255.255.255.0

R1(config-if)#no shutdown

R1(config)#interface Serial0/0/0

R1(config-if)#ip address 30.0.0.1 255.0.0.0

## Router 2 Config

R1(config-if)#no shutdown

R2(config)#interface FastEthernet0/0

R2(config-if)#ip address 20.0.0.1 255.0.0.0

R2(config-if)#no shutdown

R2(config)#interface Serial0/0/0

R2(config-if)#ip address 30.0.0.2 255.0.0.0

R2(config-if)#no shutdown

## Set IP Route

R1(config)#ip route 0.0.0.0 0.0.0.0 30.0.0.2

## Config Inside and Outside

R1(config)#interface FastEthernet0/0

R1(config-if)#ip nat inside

R1(config)#interface Serial0/0/0

R1(config-if)#ip nat outside

## Set IP Nat Pool and source list

R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0

R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255

R1(config)#ip nat inside source list 1 pool test overload

## Show NAT Table

R1#show ip nat translations