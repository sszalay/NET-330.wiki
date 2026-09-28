## Commands:

Key commands to always remember for the CLI:

```
enable
configure
no shutdown
interface x
ip address x.x.x.x x.x.x.x (ip & subnet mask)
```

The first command lets you configure multiple ports at a time.
The second defines VLANs for ports in a range

```
(config)interface range FastEthernet 0/x-y 
(config-if-range)switchport access vlan x 
```

These commands are for turning on routing on a core switch
and setting default gateway address for each VLAN.

You only need this to be on one of the core switchs, and also
make sure that the gigabit interface that is a trunk port that serves all
of the VLANs that you configured.

```
(config)ip routing 
(config)interface vlan 100
(config-if)ip address 10.25.100.1 255.255.255.0 
(config-if) no shutdown
```