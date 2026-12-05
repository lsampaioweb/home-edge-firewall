```text
DNS Entries
Zone: lan.home
  Type                                : Address (A) and IPv4 Pointer (PTR)
  Hostname                            : firewall-01-loopback
  IP Address                          : 10.1.0.1
  TTL                                 : Use Zone TTL
  Status                              : Enabled

  Type                                : Canonical Name (CNAME)
  Hostname                            : firewall-01-snmp
  Canonical Name (CNAME)              : firewall-01-loopback
  TTL                                 : Use Zone TTL
  Status                              : Enabled

  Type                                : Canonical Name (CNAME)
  Hostname                            : ntp-pool
  Canonical Name (CNAME)              : firewall-01-loopback
  TTL                                 : Use Zone TTL
  Status                              : Enabled

  Type                                : Address (A) and IPv4 Pointer (PTR)
  Hostname                            : firewall-01
  IP Address                          : 192.168.3.1
  TTL                                 : Use Zone TTL
  Status                              : Enabled

  Type                                : Address (A) and IPv4 Pointer (PTR)
  Hostname                            : pve-01
  IP Address                          : 10.1.10.1
  TTL                                 : Use Zone TTL
  Status                              : Enabled

  Type                                : Address (A) and IPv4 Pointer (PTR)
  Hostname                            : pve-02
  IP Address                          : 10.1.10.2
  TTL                                 : Use Zone TTL
  Status                              : Enabled

  Type                                : Address (A) and IPv4 Pointer (PTR)
  Hostname                            : stg-postgresql-01
  IP Address                          : 10.1.70.1
  TTL                                 : Use Zone TTL
  Status                              : Enabled

  Type                                : Address (A) and IPv4 Pointer (PTR)
  Hostname                            : stg-jumpserver-01
  IP Address                          : 10.1.25.1
  TTL                                 : Use Zone TTL
  Status                              : Enabled

  Type                                : Address (A) and IPv4 Pointer (PTR)
  Hostname                            : stg-grafana-01
  IP Address                          : 10.1.60.1
  TTL                                 : Use Zone TTL
  Status                              : Enabled

  Type                                : Address (A) and IPv4 Pointer (PTR)
  Hostname                            : stg-telemetry-01
  IP Address                          : 10.1.60.2
  TTL                                 : Use Zone TTL
  Status                              : Enabled

Zone: lan.homelab
  Type                                : Address (A)
  Hostname                            : firewall-01-loopback
  IP Address                          : 10.1.0.1
  TTL                                 : Use Zone TTL
  Status                              : Enabled

  Type                                : Canonical Name (CNAME)
  Hostname                            : firewall-01-snmp
  Canonical Name (CNAME)              : firewall-01-loopback
  TTL                                 : Use Zone TTL
  Status                              : Enabled

  Type                                : Canonical Name (CNAME)
  Hostname                            : ntp-pool
  Canonical Name (CNAME)              : firewall-01-loopback
  TTL                                 : Use Zone TTL
  Status                              : Enabled

  Type                                : Address (A) and IPv4 Pointer (PTR)
  Hostname                            : firewall-01-stg
  IP Address                          : 10.1.10.14
  TTL                                 : Use Zone TTL
  Status                              : Enabled

  Type                                : Address (A) and IPv4 Pointer (PTR)
  Hostname                            : firewall-01-prd
  IP Address                          : 20.1.10.14
  TTL                                 : Use Zone TTL
  Status                              : Enabled

  Type                                : Address (A) and IPv4 Pointer (PTR)
  Hostname                            : proxmox-auto-install-assistant
  IP Address                          : 192.168.3.3
  TTL                                 : Use Zone TTL
  Status                              : Enabled
```
