## DHCP Setup Basic:

### ServerPool:

* Set the router address to the Default Gateway for that VLAN
* DNS is 0.0.0.0
* Start IP Address is the first available address set this to what ever you want
* Subnet Mask for the VLAN
* Maximum Users set it to whatever your subnet table says
* TFTP is 0.0.0.0

### Core Switch:

On the core switch VLAN interface you need to allow the use DHCP with this command for each VLAN interface:

```
interface vlan 100
ip helper-address 10.9.0.2
```
*Address is whatever your DHCP server address is*
