```text
Interface:
  Name          : VS-TEMPLATE
  Type          : VLAN
  VLAN Protocol : 802.1Q
  Interface     : SS-S-VMS
  VLAN ID       : 1115
  Role          : LAN

Address:
  IP/Netmask      : 10.1.15.14/255.255.255.240

Create address object matching subnet: Checked

  PING                        : Checked
  Security Fabric Connection  : Checked

DHCP Server:
  DHCP status     : Enabled
  Address range   : 10.1.15.1-10.1.15.13
  Netmask         : 255.255.255.240
  Default gateway : Same as Interface IP
  DNS server      : Same as Interface IP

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
  edit 1115
    set domain "lan.home"
  next
end
```
