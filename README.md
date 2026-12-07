# lhttp — Hyper-fast parallel HTTP/1.1 Server in LisaacΩ

**lhttp** is a zero-allocation, multi-threaded HTTP/1.1 Keep-Alive + Pipelined server written in **LisaacΩ** using its **COP (`-cop`)** actor model (8 active workers, zero manual locks).

---

## Visual Performance Comparison (Windows Localhost, 8 Concurrent Connections)

```text
Throughput (Requests/sec) — Higher is better
──────────────────────────────────────────────────────────────────────
lhttp (LisaacΩ -cop, Pipelined)   ████████████████████████████████████  485,599 req/s  [80x faster!]
lhttp (LisaacΩ -cop, Keep-Alive)  ███                                    36,362 req/s  [6x faster]
Python ThreadingHTTPServer        ▏                                       6,081 req/s
```

| Server / Mode | Total Requests | Time | Throughput |
| :--- | :---: | :---: | :---: |
| **Python `ThreadingHTTPServer`** (Keep-Alive) | 16,000 | 2.631 s | 6,081 req/s |
| **`lhttp` (LisaacΩ `-cop`, Keep-Alive)** | 80,000 | 2.200 s | **36,362 req/s** (**6x**) |
| **`lhttp` (LisaacΩ `-cop`, Pipelined batch=16)** | 256,000 | 0.527 s | **485,599 req/s** (**80x**) |

---

## Build & Run

From `Lisaac/`:

```powershell
.\bin\lisaac.exe projects\lhttp\lhttp.li -cop -hyper_boost -cc_option "-march=native -lws2_32" -q
.\projects\lhttp\lhttp.exe 8080
```
