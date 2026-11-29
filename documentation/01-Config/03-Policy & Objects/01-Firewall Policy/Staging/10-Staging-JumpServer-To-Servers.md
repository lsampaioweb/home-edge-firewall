```text
Name                : Staging-JumpServer-To-Servers
Incoming Interface  : zone-staging
Outgoing Interface  : zone-staging
Source              : vs-jumpsrv-subnet
Destination         : vs-core-subnet, vs-backup-subnet, vs-repositr-subnet, vs-ldblancer-subnet, vs-template-subnet, vs-jumpsrv-subnet, vs-ldap-subnet, vs-mgmt-subnet, vs-monitor-subnet, vs-proxy-subnet, vs-cicd-subnet, vs-database-subnet, vs-kubernetes-subnet, vs-security-subnet
Schedule            : always
Service             : PING, SSH, HTTPS, Proxmox-Server
Action              : ACCEPT

Firewall/Network Options
  Protocol Options    : default

Security Profiles
  AntiVirus               : Unchecked
  Web Filter              : Unchecked
  DNS Filter              : Unchecked
  Application Control     : Unchecked
  IPS                     : Unchecked
  File Filter             : Unchecked
  SSL Inspection          : Unchecked

Logging Options
  Log Allowed Traffic : All Sessions

Enable this policy: Checked
```