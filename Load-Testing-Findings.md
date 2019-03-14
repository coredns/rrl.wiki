```
Test: Fill caches to capacity

             %CPU   RSIZE     QPS   Latency
cache only    621  39620K  103356  0.000960
cache + rrl   722  68768K   99834  0.000994

             +16%    +74%     -3%       +4%

Notes:
  cache and rrl table size both = 100000
  100000 distinct queries sent 50 times
  erratic (drop 0) used to create records
  No rate limiting occurs during the test (0 packet loss).

  client packet.io c2.medium.x86 dnsperf
  server packet.io c2.medium.x86 coredns 1.4.0 + rrl (b1acdf7)
```