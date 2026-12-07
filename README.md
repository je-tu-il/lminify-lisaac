# lminify — Parallel JS/TS Minifier in LisaacΩ

**lminify** minifies **100 JavaScript files (17.6 MB → 12.8 MB)** in **28.82 ms (582.3 MB/s)** using **LisaacΩ**'s **COP (`-cop`)** actor model (8 active workers, zero manual locks) and single-pass lexing.

---

## Visual Performance Comparison (100 JS files, 17.6 MB)

```text
Execution Time (ms) — Lower is better
──────────────────────────────────────────────────────────────────────
lminify (LisaacΩ -cop, 8 workers)  █                                      28.8 ms  [582.3 MB/s | 51.3x faster!]
Python regex minifier              ████████████████████████████████████ 1,478.4 ms
```

| Minifier | Files / Size | Time | Throughput |
| :--- | :---: | :---: | :---: |
| **Python `re.sub` minifier** | 100 files (17.6 MB) | 1,478.4 ms | 11.9 MB/s |
| **`lminify` (LisaacΩ `-cop`, 8 workers)** | **100 files (17.6 MB)** | **28.82 ms** | **582.3 MB/s (51.3x)** |

---

## Build & Run

From `Lisaac/`:

```powershell
.\bin\lisaac.exe projects\lminify\lminify.li -cop -hyper_boost -cc_option "-march=native" -q
.\projects\lminify\lminify.exe path\to\js_dir
```
