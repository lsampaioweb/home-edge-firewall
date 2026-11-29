```text
Name                : Staging-Database-To-Loki
Incoming Interface  : zone-staging
Outgoing Interface  : zone-staging
Source              : vs-database-subnet
Destination         : vs-monitor-subnet
Schedule            : always
Service             : Grafana-Loki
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