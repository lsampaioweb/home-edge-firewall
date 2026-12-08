```text
System Settings:
  Host name                       : firewall-01
  Time zone                       : (GMT-3:00 Brasilia)
  Set Time                        : NTP
  Select server                   : FortiGuard
  Sync interval                   : 60
  Setup device as local NTP server: Checked
    Listen on Interfaces          : INT-loopback, LAG-Home, SS-S-CLSTR, VP-BACKUP, VP-CORE, VP-JUMPSRV, VP-LDAP, VP-LDBLANCER, VP-MGMT, VP-MONITOR, VP-PROXY, VP-REPOSITR, VP-TEMPLATE, VS-BACKUP, VS-CORE, VS-JUMPSRV, VS-LDAP, VS-LDBLANCER, VS-MGMT, VS-MONITOR, VS-PROXY, VS-REPOSITR, VS-TEMPLATE, VS-TEMPLATE-D1, LAG-Production, VS-CICD, VS-DATABASE, VS-KUBERNETES, VS-SECURITY, port11, LAG-Gaming

Administration Settings:
  HTTP port               : 80
  Redirect to HTTPS       : Checked
  HTTPS port              : 443
  HTTPS server certificate: firewall-01.lan.home
  SSH port                : 22

Password Policy:
  Password scope : Both
  Minimum length : 8

Workflow Management:
  Configuration save mode : Automatic

View Settings:
  Language          : English
  Theme             : Onyx
  Date/Time display : Fortigate timezone
  NGFW Mode         : Profile-based
  Central SNAT      : Checked

Email Service:
  Use custom settings : Checked
  SMTP Server         : specify : smtp.gmail.com
  Port                : specify : 587
  Authentication      : Checked
  Username            : lsampaioweb@gmail.com
  Password            : Secret Manager Id: "firewall_01_smtp_password"
  Security Mode       : starttls
  Default Reply to    : lsampaioweb@gmail.com

CLI:
config alertemail setting
  set username "lsampaioweb@gmail.com"
  set mailto1 "lsampaioweb+firewall-01-alerts@gmail.com"
  set configuration-changes-logs enable
  set firewall-authentication-failure-logs enable
  set sslvpn-authentication-errors-logs enable
  set admin-login-logs enable
  set ssh-logs enable
end
  # To test:
    diagnose log alertmail test
```
