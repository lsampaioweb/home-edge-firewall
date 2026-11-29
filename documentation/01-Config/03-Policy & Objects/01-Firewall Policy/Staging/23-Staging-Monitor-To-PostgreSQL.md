```text
Name                : Staging-Monitor-To-PostgreSQL
Incoming Interface  : zone-staging
Outgoing Interface  : zone-staging
Source              : vs-monitor-subnet
Destination         : vs-database-subnet
Schedule            : always
Service             : PostgreSQL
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