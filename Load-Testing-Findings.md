## Test: Fill caches to capacity
```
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
  server packet.io c2.medium.x86 coredns 1.4.0 + rrl (19459eb)
```


## Test: Limited Table Space (high rate of eviction)
```
             %CPU   RSIZE     QPS   Latency
cache only    525  39968K  104857  0.000945
cache + rrl   674  40408K  102575  0.000967   <- safe (non-random) eviction
             +28%    +1%     -2%       +2%
cache + rrl   665  41500K  101896  0.000973   <- unsafe (random) eviction
             +27%    +1%     -2%       +2%

When comparing safe vs unsafe/random evictions methods, 
there is not a significant performance difference.

Notes:
  cache and rrl table size both = 1000
  100000 distinct queries sent 50 times
  erratic (drop 0) used to create records
  No rate limiting occurs during the test (0 packet loss).

  client packet.io c2.medium.x86 dnsperf
  server packet.io c2.medium.x86 coredns 1.4.0 + rrl (b1acdf7)
```