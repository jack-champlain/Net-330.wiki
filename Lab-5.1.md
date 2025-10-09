## Hospital Router
enable 
configure terminal
hostname Hospital-Router
ip routing 

vlan 100

name Clinic

vlan 110

name Visitor

vlan 120

name Office

ip address 10.10.5.1 255.255.254.0

vlan 130

name Counseling

interface vlan 1

ip address 10.10.0.1 255.255.255.0

interface vlan 100

ip address 10.10.1.1 255.255.254.0

interface vlan 110

ip address 10.10.3.1 255.255.254.0

interface vlan 120

ip address 10.10.5.1 255.255.254.0

interface vlan 130

ip address 10.10.7.1 255.255.255.0

interface range FastEthernet0/1-3

switchport trunk encapsulation dot1q

switchport trunk allowed vlan add 1

switchport trunk allowed vlan add 100

switchport trunk allowed vlan add 110

switchport trunk allowed vlan add 120

switchport trunk allowed vlan add 130

## North Core Switch

enable
configuration terminal 
hostname North-Core

vlan 100
name Clinic

vlan 110 
name Visitor

vlan 120
name Office

vlan 130
name Counseling

exit 

interface vlan 1
ip address 10.10.0.1 255.255.255.0

interface vlan 100
ip address 10.10.1.1 255.255.254.0

interface vlan 110
ip address 10.10.3.1 255.255.254.0

interface vlan 120
ip address 10.10.5.1 255.255.254.0

interface vlan 130
ip address 10.10.7.1 255.255.255.0

interface range FastEthernet0/1-3

switchport mode trunk

switchport trunk allowed vlan add 1

switchport trunk allowed vlan add 100

switchport trunk allowed vlan add 110

switchport trunk allowed vlan add 120

switchport trunk allowed vlan add 130

## North Wing Switch

hostname North-Wing

vlan 100

name Clinic

vlan 110 

name Visitor

vlan 120

name Office

vlan 130

name Counseling

exit 

interface vlan 1

ip address 10.10.0.1 255.255.255.0

interface vlan 100

ip address 10.10.1.1 255.255.254.0

interface vlan 110

ip address 10.10.3.1 255.255.254.0

interface vlan 120

ip address 10.10.5.1 255.255.254.0

interface vlan 130

ip address 10.10.7.1 255.255.255.0

interface FastEthernet0/1

switchport mode trunk

switchport trunk allowed vlan add 1

switchport trunk allowed vlan add 100

switchport trunk allowed vlan add 110

switchport trunk allowed vlan add 120

switchport trunk allowed vlan add 130

# Set Clinic 

interface range FastEthernet0/2-7

switchport mode access 

switchport access vlan 100

# Set Visitor

interface range FastEthernet0/8-11

switchport mode access 

switchport access vlan 110

# Set Office

interface range FastEthernet0/12-17 

switchport mode access 

switchport access vlan 120

copy run start

## Data Core Switch

hostname Data-Center-Core

int vlan 1

ip address 10.10.0.1 255.255.255.0

no shutdown

## DHCP Server

<img width="880" height="284" alt="image" src="https://github.com/user-attachments/assets/c71b7ee9-4fd7-4593-aeb3-83c228779a9a" />

<img width="1758" height="620" alt="image" src="https://github.com/user-attachments/assets/fcc6acfd-c725-4e2f-8133-fb86cb05e5eb" />

