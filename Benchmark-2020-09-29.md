# Date
2020-08-29

# Benchmark Results
```
--------------------------------------------------------------------------------------------------------------------------------
| name               |   req/s |   avg. latency |        90 % in |        95 % in |        99 % in | avg. cpu |   avg. memory |
--------------------------------------------------------------------------------------------------------------------------------
| java_grpc_pgc      |   55486 |        0.84 ms |        1.58 ms |        2.26 ms |        5.66 ms |  164.57% |    134.58 MiB |
| java_grpc_g1gc     |   54115 |        0.87 ms |        1.68 ms |        2.42 ms |        5.89 ms |  171.91% |    110.13 MiB |
| java_grpc_zgc      |   54075 |        0.87 ms |        1.52 ms |        2.17 ms |        5.23 ms |  175.53% |    107.77 MiB |
| java_grpc_sgc      |   53398 |        0.88 ms |        1.62 ms |        2.22 ms |        5.26 ms |  167.64% |      59.1 MiB |
| java_grpc_she      |   52929 |        0.89 ms |        1.79 ms |        2.49 ms |        6.57 ms |   178.0% |    381.66 MiB |
| rust_tonic_st      |   43229 |        1.10 ms |        1.30 ms |        1.43 ms |        2.26 ms |   97.94% |      6.38 MiB |
| rust_tonic_mt      |   41065 |        1.16 ms |        1.71 ms |        1.94 ms |        2.85 ms |  188.47% |      7.13 MiB |
| rust_thruster_st   |   40947 |        1.16 ms |        1.36 ms |        1.51 ms |        2.40 ms |   99.03% |      5.17 MiB |
| rust_thruster_mt   |   40854 |        1.17 ms |        1.72 ms |        1.97 ms |        2.97 ms |  184.59% |       5.5 MiB |
| go_grpc            |   36835 |        1.30 ms |        1.86 ms |        2.57 ms |       11.25 ms |  199.78% |     12.53 MiB |
| dotnet_grpc        |   34098 |        1.41 ms |        1.93 ms |        2.31 ms |        4.70 ms |  174.56% |     78.23 MiB |
| cpp_grpc_st        |   28087 |        1.72 ms |        2.11 ms |        2.24 ms |        2.75 ms |  100.41% |      3.17 MiB |
| cpp_grpc_mt        |   27481 |        1.76 ms |        2.17 ms |        3.02 ms |       25.18 ms |  202.56% |      7.37 MiB |
| java_micronaut     |   21611 |        2.24 ms |        2.96 ms |        4.28 ms |       39.15 ms |  204.69% |     161.2 MiB |
| csharp_grpc        |   18796 |        2.60 ms |        3.06 ms |        4.63 ms |       37.11 ms |  205.08% |     75.76 MiB |
| kotlin_grpc        |   18187 |        2.68 ms |        3.44 ms |        5.66 ms |       54.59 ms |  204.24% |    173.85 MiB |
| lua_grpc_st        |   16007 |        3.07 ms |        4.03 ms |        4.37 ms |        4.90 ms |  101.83% |      7.79 MiB |
| node_grpc_st       |   12020 |        4.07 ms |        4.41 ms |        4.57 ms |        5.81 ms |  101.15% |     19.41 MiB |
| java_aot           |    8564 |        5.76 ms |        5.92 ms |       42.71 ms |       70.84 ms |  202.87% |    105.51 MiB |
| node_grpcjs_st     |    8316 |        5.91 ms |        7.18 ms |        8.31 ms |       11.33 ms |  115.08% |     28.65 MiB |
| dart_grpc          |    6819 |        7.27 ms |       26.62 ms |       61.10 ms |       65.90 ms |  109.95% |     28.56 MiB |
| scala_akka         |    5156 |        9.62 ms |       43.67 ms |       57.54 ms |       73.44 ms |  201.24% |    137.72 MiB |
| php_grpc           |    5063 |        9.80 ms |       11.72 ms |       58.55 ms |       61.00 ms |  203.72% |     38.46 MiB |
| elixir_grpc        |    4150 |       11.96 ms |       64.38 ms |       68.53 ms |       72.55 ms |  201.91% |     68.16 MiB |
| python_grpc        |    3259 |       15.26 ms |       17.53 ms |       18.42 ms |       20.42 ms |  149.94% |     19.49 MiB |
| ruby_grpc          |    2747 |       18.10 ms |       20.97 ms |       21.47 ms |       23.03 ms |  135.85% |     17.97 MiB |
| crystal_grpc       |    2029 |       24.52 ms |       44.16 ms |       44.39 ms |       47.74 ms |   16.98% |       5.6 MiB |
--------------------------------------------------------------------------------------------------------------------------------
```

# Benchmark Configuration Parameters
 - GRPC_BENCHMARK_DURATION=5m
 - GRPC_SERVER_CPUS=2
 - GRPC_SERVER_RAM=512m
 - GRPC_CLIENT_CONNECTIONS=5
 - GRPC_CLIENT_CONCURRENCY=50
 - GRPC_CLIENT_QPS=0
 - GRPC_CLIENT_CPUS=6
 - GRPC_REQUEST_PAYLOAD=100B

# Machine
```
Architecture:        x86_64
CPU op-mode(s):      32-bit, 64-bit
Byte Order:          Little Endian
CPU(s):              8
On-line CPU(s) list: 0-7
Thread(s) per core:  2
Core(s) per socket:  4
Socket(s):           1
NUMA node(s):        1
Vendor ID:           GenuineIntel
CPU family:          6
Model:               63
Model name:          Intel(R) Xeon(R) CPU E5-1620 v3 @ 3.50GHz
Stepping:            2
CPU MHz:             1358.511
CPU max MHz:         3600.0000
CPU min MHz:         1200.0000
BogoMIPS:            6984.05
Virtualization:      VT-x
L1d cache:           32K
L1i cache:           32K
L2 cache:            256K
L3 cache:            10240K
```

# Memory
16 GB RAM

# Docker
```
Client:
 Version:           19.03.6
 API version:       1.40
 Go version:        go1.12.17
 Git commit:        369ce74a3c
 Built:             Fri Feb 28 23:45:43 2020
 OS/Arch:           linux/amd64
 Experimental:      false

Server:
 Engine:
  Version:          19.03.6
  API version:      1.40 (minimum version 1.12)
  Go version:       go1.12.17
  Git commit:       369ce74a3c
  Built:            Wed Feb 19 01:06:16 2020
  OS/Arch:          linux/amd64
  Experimental:     false
 containerd:
  Version:          v1.2.13
  GitCommit:        7ad184331fa3e55e52b890ea95e65ba581ae3429
 runc:
  Version:          spec: 1.0.1-dev
  GitCommit:        
 docker-init:
  Version:          0.18.0
  GitCommit:        
```