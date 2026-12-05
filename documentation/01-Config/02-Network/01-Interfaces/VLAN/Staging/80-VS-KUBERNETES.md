```text
Interface:
  Name          : VS-KUBERNETES
  Type          : VLAN
  VLAN Protocol : 802.1Q
  Interface     : SS-S-VMS
  VLAN ID       : 1180
  Role          : LAN

Address:
  Addressing mode : Manual
  IP/Netmask      : 10.1.80.14/255.255.255.240

Administrative Access:
  PING                        : Checked
  Security Fabric Connection  : Checked

DHCP Server:
  DHCP status     : Enabled
  Address range   : 10.1.80.1-10.1.80.13
  Netmask         : 255.255.255.240
  Default gateway : Same as Interface IP
  DNS server      : Same as Interface IP
  Lease time      : 604800

Advanced:
  NTP server : Local

Network:
  Device detection : Checked
  Security mode    : Unchecked

Miscellaneous:
  Status: Enabled

CLI:
config system dhcp server
  edit 1180
    set domain "lan.home"
  next
end
```