# Benchmarks

Load-test results for the single-threaded, `poll()`-based HTTP server in [`main.cpp`](main.cpp).
All numbers below come from measured runs in [`bench/results/final/`](bench/results/final/); nothing is extrapolated.
The server source was **not modified** for benchmarking.

## Results

`GET /` (serves `public/index.html`, 194-byte body), 30 s per run, 3 runs per level, a new TCP connection per request.
Req/s counts **only HTTP 200 responses with the correct body**. Throughput is the **median of 3 runs**; latency columns are the median of the 3 runs' values.

| Concurrent connections | Median req/s | Req/s range (3 runs) | Successful (200) responses, 3 runs | Failed requests, 3 runs | Failure rate | Avg latency | P50 | P90 | P99 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 10  | **20,664** | 20,631 – 20,685 | 1,860,817 | **0** | 0% | 0.48 ms | 0.41 ms | 0.47 ms | 0.54 ms |
| 50  | **19,690** | 19,663 – 19,827 | 1,876,796 | 9 | 0.0005% | 2.38 ms | 0.70 ms | 0.82 ms | 31.3 ms |
| 100 | **19,840** | 19,698 – 19,916 | 1,883,420 | 253 | 0.013% | 4.12 ms | 0.72 ms | 0.84 ms | 61.0 ms |
| 250 | **19,544** | 19,508 – 19,715 | 1,876,652 | 1,635 | 0.087% | 7.77 ms | 0.73 ms | 0.89 ms | 91.5 ms |
| 500 | **19,333** | 19,001 – 19,430 | 1,856,888 | 4,783 | 0.26% | 11.59 ms | 0.75 ms | 0.94 ms | 121.7 ms |

| Concurrent connections | Non-200 responses | Body size check | Hash verifier (ok / failed) | Server crashed? | Server CPU (median) | Server peak RSS |
|---:|---:|:--:|:--:|:--:|---:|---:|
| 10  | 0 | pass | 674 / 0 | no | 69% | 1.75 MB |
| 50  | 0 | pass | 668 / 0 | no | 66% | 1.72 MB |
| 100 | 0 | pass | 637 / 0 | no | 66% | 1.72 MB |
| 250 | 0 | pass | 506 / 2 | no | 65% | 1.72 MB |
| 500 | 0 | pass | 483 / 1 | no | 65% | 1.72 MB |

**Totals:** 9,354,573 successful responses across 15 runs; 0 non-200 responses; 0 incorrect bodies; 0 server crashes.

**Maximum tested concurrency with zero failed requests: 10.** At every level from 50 up, a small and growing share of
connection attempts timed out (see *Limitations*). Every request that **did** connect got a correct `200 OK`.

### What "failed" means here

- **Failed request** = oha could not complete the request. Every failure in the final runs was `timeout`: the TCP
  connection was not accepted within oha's default **5 s connect timeout**. There were **zero** socket read/write errors,
  zero connection resets and zero non-200 status codes.
- **Hash verifier failures** (3 total, at c=250/500) are the independent `curl` checker hitting its own 5 s limit for
  the same reason. No checker response ever had a wrong body.

## Limitations observed

1. **No persistent connections.** The server closes every socket after one response
   ([`main.cpp:525-526`](main.cpp#L525-L526)) but sends `HTTP/1.1` without `Connection: close`. A keep-alive client
   treats that as a reusable connection. So every number above includes a full TCP handshake and teardown per
   request, which measures connection-per-request performance, not keep-alive throughput.
2. **Listen backlog of 10** (`int backlog = 10;`). During runs, at most about 12 connections were `ESTABLISHED` at once.
   Roughly *(concurrency − 10)* client sockets sat in `SYN_SENT` waiting for the accept queue (sampled every second
   with `netstat`; for example c=500 peaked at 496 `SYN_SENT` / 12 `ESTABLISHED`). This explains why throughput stays
   flat above 10 connections while tail latency grows (P99 rises from 0.54 ms to 122 ms) and connect timeouts
   appear (0.26% at c=500).
3. **Single thread.** Throughput levels off at about 19–21k req/s. The server process used about 65–69% of one core
   (user+sys CPU time ÷ wall time); the load generator, running on the same machine, used about 134–161% CPU.
   The client and the kernel's loopback TCP work compete with the server for CPU, so these figures are specific
   to running client and server on one machine.

## Methodology

### Environment

| | |
|---|---|
| Hardware | Apple M2 Pro, 10 cores (6 performance + 4 efficiency), 16 GB RAM |
| OS | macOS 26.6.2 (Darwin 25.6.0), arm64 |
| Power | On battery, Low Power Mode **off** |
| Compiler | Apple clang 21.0.0 (`g++` alias) |
| Flags | `-std=c++17 -Wall -Wextra -pedantic -O2 -DNDEBUG` (the Makefile flags plus `-O2 -DNDEBUG`) |
| Load generator | [oha](https://github.com/hatoo/oha) 1.17.0, default 10 worker threads |
| Server commit | `a3ca1f5` |
| Network | Loopback (`127.0.0.1:8080`); client and server on the same machine |

### Request and response

- `GET /` → `HTTP/1.1 200 OK`, `Content-Type: text/html`, `Content-Length: 194`.
- Response size: **259 bytes** (65 bytes of headers + 194-byte body).
- Expected body SHA-256: `b21a8904adb95478c217c834d3334b143951fee4828d527c38e7c8c6ee8f306f`.

### Procedure ([`bench/run_benchmarks.sh`](bench/run_benchmarks.sh))

1. Compile `main.cpp` with the flags above into a temporary directory (your existing `server` binary is untouched).
2. For each run, start a **fresh server process** with stdout sent to `/dev/null`. The server logs every request with
   `std::cout`; that logging still runs and is part of the measured cost, but terminal rendering is not.
3. Run `oha -z 30s -c <N> -w --disable-keepalive --no-tui --output-format json http://127.0.0.1:8080/`.
   - `--disable-keepalive` opens a new connection per request, matching the server's behavior.
   - `-w` waits for requests still in flight at the 30 s deadline, so the client's cutoff isn't counted as a server
     failure. Req/s = 200 responses ÷ oha's total elapsed time, including that wait (up to 32.7 s), which slightly
     understates throughput.
4. While oha runs, the script samples once per second:
   - server memory (`ps -o rss`)
   - TCP connection states for port 8080 (`netstat`)
   - an independent `curl` checker that fetches `/` and compares the body's SHA-256 with `public/index.html`.
5. It records server CPU as the change in `ps -o cputime` divided by wall time, and checks the server is still alive.
6. Repetitions are **interleaved** (all five levels, then repeat ×3), so any drift (thermal, battery) is spread across
   levels. A 10 s pause between runs lets TIME_WAIT sockets clear.
7. [`bench/summarize.py`](bench/summarize.py) produces the tables. A run's body check passes only if it had zero
   non-200s and total bytes received = 194 × (number of 200s).

Reproduce:

```bash
brew install oha
sudo sysctl -w net.inet.tcp.msl=1000 net.inet.ip.portrange.first=16384   # see next section
COOLDOWN=10 bench/run_benchmarks.sh
sudo sysctl -w net.inet.tcp.msl=15000 net.inet.ip.portrange.first=49152  # restore macOS defaults
```

### Required OS tuning (client-side port exhaustion)

Because every request opens a new connection, closed client sockets wait in `TIME_WAIT` for 2 × MSL. With macOS
defaults (MSL = 15 s → 30 s TIME_WAIT, 16,384 ephemeral ports), client TIME_WAIT sockets reached about 16,360 after
**about 9 s** of every run. After that, **every** new connection failed with `EADDRNOTAVAIL` (*Can't assign requested
address*), even at 10 connections.

That first attempt measured the client machine's port supply, not the server, so it is **not** used in the results.
Its raw data is kept in
[`bench/results/attempt1-port-exhausted-default-os/`](bench/results/attempt1-port-exhausted-default-os/).

For the final runs, two macOS settings were changed temporarily:

| sysctl | Default | Benchmark |
|---|---|---|
| `net.inet.tcp.msl` | 15000 ms | 1000 ms (TIME_WAIT 30 s → 2 s) |
| `net.inet.ip.portrange.first` | 49152 | 16384 (≈16k → ≈49k ephemeral ports) |

With these settings, client TIME_WAIT sockets peaked at about 5.6k–8.3k per run and there were **zero**
`EADDRNOTAVAIL` errors. Neither setting affects how the server handles a connection.

### Why not wrk?

`wrk` 4.2.0 always reuses connections when the response says HTTP/1.1 without `Connection: close`. Against this server,
a 5 s run at 10 connections reported **138,782 requests and 138,782 socket read errors**: every request counted as an
error, because the server had already closed the socket. Adding a `Connection: close` request header did not change
this. oha with `--disable-keepalive` handles connection-per-request servers correctly.

## Raw data

- [`bench/results/final/summary.md`](bench/results/final/summary.md): per-run table (all 15 runs) and error breakdown.
- `bench/results/final/c<N>_run<R>/`:
  - `oha.json`: full oha output
  - `server_rss_kb.txt`, `tcp_states.txt`: per-second samples
  - `verifier.txt`: body-hash checks
  - `meta.json`: CPU time, wall time, server-alive flag
  - `oha_time.txt`: oha's own resource usage
- [`bench/results/final/environment.txt`](bench/results/final/environment.txt): captured environment.
