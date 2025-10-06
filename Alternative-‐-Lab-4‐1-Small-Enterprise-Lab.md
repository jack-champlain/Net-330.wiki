# NET-330 Lab 4-1: Complete Network Configuration Guide
# Small Enterprise Class Lab - Packet Tracer Build

## NETWORK TOPOLOGY OVERVIEW
===============================================
Distribution Layer: 3 MLS Switches (West-MLS, Central-MLS, East-MLS)
Edge Layer: 6 Access Switches (2 per hospital site)
End Devices: 6 PCs minimum (1 Clinic + 1 Admin per site)

## DEVICES NEEDED IN PACKET TRACER
===============================================
- 3x Multilayer Switches (3560-24PS for Distribution)
- 6x Access Switches (2960-24TT for Edge)
- 6x PCs (or more)
- Copper Straight-Through cables for connections

## PHYSICAL CONNECTIONS
===============================================
West Hospital Connections:
  - West-MLS Gi0/1 -> North-West-Wing-SW Gi0/1
  - West-MLS Gi0/2 -> South-West-Wing-SW Gi0/1
  - North-West-Wing-SW Fa0/1 -> West-Clinic PC
  - South-West-Wing-SW Fa0/1 -> West-Admin PC

Central Hospital Connections:
  - Central-MLS Gi0/1 -> North-Central-Wing-SW Gi0/1
  - Central-MLS Gi0/2 -> South-Central-Wing-SW Gi0/1
  - North-Central-Wing-SW Fa0/1 -> Central-Clinic PC
  - South-Central-Wing-SW Fa0/1 -> Central-Admin PC

East Hospital Connections:
  - East-MLS Gi0/1 -> North-East-Wing-SW Gi0/1
  - East-MLS Gi0/2 -> South-East-Wing-SW Gi0/1
  - North-East-Wing-SW Fa0/1 -> East-Clinic PC
  - South-East-Wing-SW Fa0/1 -> East-Admin PC

===============================================
## CONFIGURATION COMMANDS
===============================================

### 1. WEST-MLS CONFIGURATION
===============================================
enable
configure terminal

hostname West-MLS

! Enable Layer 3 routing
ip routing

! Create VLANs (only West VLANs needed)
vlan 100
 name West-Clinic
 exit
vlan 110
 name West-Admin
 exit

! Create VLAN interfaces (Default Gateways)
interface vlan 100
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit

interface vlan 110
 ip address 192.168.11.1 255.255.255.0
 no shutdown
 exit

! Configure trunk ports to edge switches
interface range GigabitEthernet 0/1-2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
 exit

end
copy running-config startup-config


### 2. CENTRAL-MLS CONFIGURATION
===============================================
enable
configure terminal

hostname Central-MLS

ip routing

! Create VLANs (only Central VLANs needed)
vlan 200
 name Central-Clinic
 exit
vlan 210
 name Central-Admin
 exit

interface vlan 200
 ip address 192.168.20.1 255.255.255.0
 no shutdown
 exit

interface vlan 210
 ip address 192.168.21.1 255.255.255.0
 no shutdown
 exit

interface range GigabitEthernet 0/1-2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
 exit

end
copy running-config startup-config


### 3. EAST-MLS CONFIGURATION
===============================================
enable
configure terminal

hostname East-MLS

ip routing

! Create VLANs (only East VLANs needed)
vlan 300
 name East-Clinic
 exit
vlan 310
 name East-Admin
 exit

interface vlan 300
 ip address 192.168.30.1 255.255.255.0
 no shutdown
 exit

interface vlan 310
 ip address 192.168.31.1 255.255.255.0
 no shutdown
 exit

interface range GigabitEthernet 0/1-2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
 exit

end
copy running-config startup-config


### 4. NORTH-WEST-WING-SW CONFIGURATION
===============================================
enable
configure terminal

hostname North-West-Wing-SW

vlan 100
 name West-Clinic
 exit
vlan 110
 name West-Admin
 exit

! Trunk port to MLS
interface GigabitEthernet 0/1
 switchport mode trunk
 no shutdown
 exit

! Access port for Clinic PC
interface FastEthernet 0/1
 switchport mode access
 switchport access vlan 100
 no shutdown
 exit

end
copy running-config startup-config


### 5. SOUTH-WEST-WING-SW CONFIGURATION
===============================================
enable
configure terminal

hostname South-West-Wing-SW

vlan 100
 name West-Clinic
 exit
vlan 110
 name West-Admin
 exit

interface GigabitEthernet 0/1
 switchport mode trunk
 no shutdown
 exit

! Access port for Admin PC
interface FastEthernet 0/1
 switchport mode access
 switchport access vlan 110
 no shutdown
 exit

end
copy running-config startup-config


### 6. NORTH-CENTRAL-WING-SW CONFIGURATION
===============================================
enable
configure terminal

hostname North-Central-Wing-SW

vlan 200
 name Central-Clinic
 exit
vlan 210
 name Central-Admin
 exit

interface GigabitEthernet 0/1
 switchport mode trunk
 no shutdown
 exit

interface FastEthernet 0/1
 switchport mode access
 switchport access vlan 200
 no shutdown
 exit

end
copy running-config startup-config


### 7. SOUTH-CENTRAL-WING-SW CONFIGURATION
===============================================
enable
configure terminal

hostname South-Central-Wing-SW

vlan 200
 name Central-Clinic
 exit
vlan 210
 name Central-Admin
 exit

interface GigabitEthernet 0/1
 switchport mode trunk
 no shutdown
 exit

interface FastEthernet 0/1
 switchport mode access
 switchport access vlan 210
 no shutdown
 exit

end
copy running-config startup-config


### 8. NORTH-EAST-WING-SW CONFIGURATION
===============================================
enable
configure terminal

hostname North-East-Wing-SW

vlan 300
 name East-Clinic
 exit
vlan 310
 name East-Admin
 exit

interface GigabitEthernet 0/1
 switchport mode trunk
 no shutdown
 exit

interface FastEthernet 0/1
 switchport mode access
 switchport access vlan 300
 no shutdown
 exit

end
copy running-config startup-config


### 9. SOUTH-EAST-WING-SW CONFIGURATION
===============================================
enable
configure terminal

hostname South-East-Wing-SW

vlan 300
 name East-Clinic
 exit
vlan 310
 name East-Admin
 exit

interface GigabitEthernet 0/1
 switchport mode trunk
 no shutdown
 exit

interface FastEthernet 0/1
 switchport mode access
 switchport access vlan 310
 no shutdown
 exit

end
copy running-config startup-config


===============================================
## PC CONFIGURATIONS
===============================================

West-Clinic PC (connected to North-West-Wing-SW):
  IP Address: 192.168.10.10
  Subnet Mask: 255.255.255.0
  Default Gateway: 192.168.10.1

West-Admin PC (connected to South-West-Wing-SW):
  IP Address: 192.168.11.10
  Subnet Mask: 255.255.255.0
  Default Gateway: 192.168.11.1

Central-Clinic PC (connected to North-Central-Wing-SW):
  IP Address: 192.168.20.10
  Subnet Mask: 255.255.255.0
  Default Gateway: 192.168.20.1

Central-Admin PC (connected to South-Central-Wing-SW):
  IP Address: 192.168.21.10
  Subnet Mask: 255.255.255.0
  Default Gateway: 192.168.21.1

East-Clinic PC (connected to North-East-Wing-SW):
  IP Address: 192.168.30.10
  Subnet Mask: 255.255.255.0
  Default Gateway: 192.168.30.1

East-Admin PC (connected to South-East-Wing-SW):
  IP Address: 192.168.31.10
  Subnet Mask: 255.255.255.0
  Default Gateway: 192.168.31.1