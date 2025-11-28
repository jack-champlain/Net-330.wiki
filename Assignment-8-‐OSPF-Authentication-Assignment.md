# OSPF Authentication Configuration

**Router 1-3**
```
Router>enable
Router#configure terminal
Router(config)#interface GigabitEthernet0/0
Router(config-if)#ip ospf message-digest-key 1 md5 SecurePass123
Router(config-if)#ip ospf authentication message-digest
Router(config-if)#exit

Router(config)#interface GigabitEthernet0/1
Router(config-if)#ip ospf message-digest-key 1 md5 SecurePass123
Router(config-if)#ip ospf authentication message-digest
Router(config-if)#exit
```
**Router 4**
```
Router>enable
Router#configure terminal
Router(config)#interface GigabitEthernet0/0
Router(config-if)#ip ospf message-digest-key 1 md5 SecurePass123
Router(config-if)#ip ospf authentication message-digest
Router(config-if)#exit
```
