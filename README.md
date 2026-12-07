# lhttp — Hyper-fast parallel HTTP/1.1 Server in LisaacΩ

**lhttp** is a zero-allocation, multi-threaded HTTP/1.1 Keep-Alive + Pipelined server written in **LisaacΩ** using its **COP (`-cop`)** actor model (8 active workers, zero manual locks).

---

## Benchmark Results

Measured on Windows localhost (8 concurrent TCP connections, `TCP_NODELAY`):

| Workload / Server | Total Requests | Time | Throughput |
| :--- | :---: | :---: | :---: |
| **Python `ThreadingHTTPServer`** (Keep-Alive) | 16,000 | 2.631 s | 6,081 req/s |
| **`lhttp` (LisaacΩ `-cop`, Keep-Alive)** | 80,000 | 2.200 s | **36,362 req/s** (**6x**) |
| **`lhttp` (LisaacΩ `-cop`, Pipelined batch=16)** | 256,000 | 0.527 s | **485,599 req/s** (**80x**) |

---

## Build & Run

From `Lisaac/`:

```powershell
# Compile with COP concurrency + -hyper_boost (-O3) + native arch + Winsock2
.\bin\lisaac.exe projects\lhttp\lhttp.li -cop -hyper_boost -cc_option "-march=native -lws2_32" -q

# Run on port 8080
.\projects\lhttp\lhttp.exe 8080
```
