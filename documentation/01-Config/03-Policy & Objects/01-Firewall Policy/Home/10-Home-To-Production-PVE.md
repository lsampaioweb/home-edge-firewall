```text
Name                : Home-To-Production-PVE
Incoming Interface  : zone-home
Outgoing Interface  : zone-production
Source              : LAG-Home address
Destination         : LAG-Production address, vp-mgmt-subnet
Schedule            : always
Service             : PING, SSH, HTTPS, Proxmox-Server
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

Enable this policy: Unchecked
```