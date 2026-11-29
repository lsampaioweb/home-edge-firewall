```text
Name                : Staging-Telemetry-To-Firewall-SNMP
Incoming Interface  : zone-staging
Outgoing Interface  : INT-loopback
Source              : vs-monitor-subnet
Destination         : int-loopback address
Schedule            : always
Service             : SNMP
Action              : ACCEPT

Firewall/Network Options
  Passive Health Check  : Unchecked
  Protocol Options      : default

Security Profiles
  AntiVirus               : Unchecked
  Web Filter              : Unchecked
  DNS Filter              : Unchecked
  Application Control     : Unchecked
  IPS                     : Unchecked
  File Filter             : Unchecked
  SSL Inspection          : Unchecked
  certificate-inspection  : Unchecked

Logging Options
  Log Allowed Traffic : All Sessions

Enable this policy: Checked
```