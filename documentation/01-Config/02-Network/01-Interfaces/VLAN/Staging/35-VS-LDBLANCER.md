```text
Interface:
  Name          : VS-LDBLANCER
  Type          : VLAN
  VLAN Protocol : 802.1Q
  Interface     : SS-S-VMS
  VLAN ID       : 1135
  Role          : LAN

Address:
  Addressing mode : Manual
  IP/Netmask      : 10.1.35.14/255.255.255.240

Create address object matching subnet: Checked

Administrative Access:
  PING                        : Checked
  Security Fabric Connection  : Checked

DHCP Server:
  DHCP status     : Enabled
  Address range   : 10.1.35.1-10.1.35.13
  Netmask         : 255.255.255.240
  Default gateway : Same as Interface IP
  DNS server      : Same as Interface IP
  Lease time      : 604800

Advanced:
  NTP server : Local

Network:
  Device detection                : Checked
  Automatically authorize devices : Unchecked
  Security mode                   : Unchecked

Miscellaneous:
  Status: Enabled

CLI:
config system dhcp server
  edit 1135
    set domain "lan.home"
  next
end
```
