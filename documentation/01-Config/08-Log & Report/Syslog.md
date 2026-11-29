```text
01 - config log syslogd setting
  status              : enable
  server              : stg-telemetry-01.lan.home
  mode                : udp
  port                : 1514
  facility            : local7
  source-ip           : 10.1.55.14
  format              : default
  priority            : default
  max-log-rate        : 0
  interface-select-method: auto

02 - config log syslogd filter
  severity            : notification
  forward-traffic     : enable
  local-traffic       : enable
  multicast-traffic   : enable
  sniffer-traffic     : enable
  ztna-traffic        : enable
  anomaly             : enable
  voip                : enable
  free-style:
```