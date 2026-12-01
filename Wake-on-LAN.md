The Magic Packet is an Ethernet frame consisting of 6 bytes of the same value:

```
FF FF FF FF FF FF.
```

This is followed by 16 repetitions of the target MAC address.

For this to work, the sending and target maching must be on the same network, as the packet is sent to broadcast address 255.255.255.255.

- Get the MAC address of the target machine.
- Create a string of the MAC address x16.

Generic network technology.

WakleOnLAN is the name for 'Magic Packet' technology that enables the starting up of a remote system.

The 'Magic Packet' has the following values:  

```
Protocol: UDP
Synchronisation Stream: 6
Dest. MAC Address: 96
Password: 0, 4 or 6
```


## Sources
[[WireShark Documentation: WakeOnLAN](https://wiki.wireshark.org/WakeOnLAN)](https://wiki.wireshark.org/WakeOnLAN)

[#WOL](https://github.com/emma-scarbrough/emma-scarbrough.github.io/wiki/_new#WOL) [#WakeOnLAN](https://github.com/emma-scarbrough/emma-scarbrough.github.io/wiki/_new#WakeOnLAN) [#Ethernet](https://github.com/emma-scarbrough/emma-scarbrough.github.io/wiki/_new#Ethernet)