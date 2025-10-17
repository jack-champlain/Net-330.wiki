### Part 01 - Configuring the end devices
To start this lab I had to configure each end device with an IP address, subnet mask, and default gateway. I did this by making use of the provided subnet info:
<img width="466" height="300" alt="image" src="https://github.com/user-attachments/assets/6fb73c75-d59a-43f8-aca6-63df96abee0e" />

# Elevate and enter the configuration terminal
enable

configuration terminal

# Allow Foster network (192.168.3.0/24)
access-list 1 permit 192.168.3.0 0.0.0.255

# Allow Skiff network (192.168.1.0/24)
access-list 1 permit 192.168.1.0 0.0.0.255

# Make FastEthernet0/0 (192.168.100.1) the inside interface
interface FastEthernet0/0

ip nat inside

# Make FastEthernet0/1 (219.93.144.1) the outside interface
interface FastEthernet0/1

ip nat outside

# Configure NAT overload (PAT) using the public IP on FastEthernet0/1
ip nat inside source list 1 interface FastEthernet0/1 overload