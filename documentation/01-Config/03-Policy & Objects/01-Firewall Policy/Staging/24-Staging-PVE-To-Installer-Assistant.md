```text
Name                : Staging-PVE-To-Installer-Assistant
Incoming Interface  : zone-staging
Outgoing Interface  : zone-home
Source              : SS-S-CLSTR address, vs-mgmt-subnet
Destination         : notebook-luciano-ip
Schedule            : always
Service             : SpringBoot-HTTP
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