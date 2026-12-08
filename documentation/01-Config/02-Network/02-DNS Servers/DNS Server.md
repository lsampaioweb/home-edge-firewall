```text
DNS Service on Interface
  Edit DNS Service
    -
      Interface     : LAG-Home
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : LAG-Gaming
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VS-MGMT
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VS-CORE
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VS-LDAP
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VS-PROXY
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VS-BACKUP
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VS-REPOSITR
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VS-TEMPLATE
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VS-TEMPLATE-D1
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VS-JUMPSRV
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VS-LDBLANCER
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VS-MONITOR
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VP-MGMT
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VP-CORE
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VP-LDAP
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VP-PROXY
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VP-BACKUP
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VP-REPOSITR
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VP-TEMPLATE
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VP-JUMPSRV
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VP-LDBLANCER
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VP-MONITOR
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : LAG-Production
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : SS-S-CLSTR
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VS-CICD
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VS-DATABASE
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VS-KUBERNETES
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : VS-SECURITY
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked
    -
      Interface     : port11
      Mode          : Recursive
      DNS Filter    : Unchecked
      DNS over HTTPS: Unchecked

DNS Database
  New DNS Zone
    Type                    : Primary
    View                    : Shadow
    DNS Zone                : lan.home
    Domain Name             : lan.home
    Hostname of Primary DNS : firewall-01
    Contact Email Address   : lsampaio
    TTL (86400 seconds)     : 1 Day
    Authoritative           : Checked
```
