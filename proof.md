# PC-4651: Multi-Shard Computational Audit & Parameter-Sweep Dataset (Partial Result)

**Problem:** `PC-4651` — *Statistical-mechanical replica theory of irreversible shear jamming*  
**Field:** `soft_matter`  
**Submission type:** Machine-verified **partial computational result / archive audit** (does **not** claim to resolve `PC-4651`).

---

## 1. Problem Scope and Honest Boundary

> Prepare an equilibrated amorphous parent of frictionless repulsive spheres and apply quasistatic simple shear at fixed volume fraction. For a sufficiently dense parent with a metastable glass basin, mean-field state following can account for paths that jam while the system stays in its original metastable glass basin. At lower packing fractions, above the minimum jamming density, simulations also observe paths that form a rigid network only after the system has lost memory of, or escaped from, that basin. Construct a statistical-mechanical description that follows these irreversible paths beyond the validity of single-basin state following. For a specified preparation, it should predict when the initial basin is lost and whether and at what strain the subsequent motion shear-jams.

**What this submission establishes:**
1. Lossless, SHA-256-indexed archive of `4` completed simulation/sweep shard(s) (`512` total records; solver source `data/solve.cpp.gz`; zero non-finite entries; `0` reported failures where tracked; `512/512` unique seeds where recorded).
2. Independent pure Python 3 standard-library recomputation (`verify.py` / `verify.sh`) of exact manifest checksums, byte lengths, schema integrity, record counts, and **all `12` numeric summary fields** (`min`, `max`, `mean`, `std`, `count`), plus `3/3` fail-closed tamper rejections.

**What remains open (not claimed here):**
Full resolution of the posed problem remains open.

*(Important scope note: This archive provides reproducible numerical output and statistical diagnostics from our own standalone solver `data/solve.cpp.gz`. It does not replace full convergence studies, experimental measurements, self-consistent first-principles calculations, or analytical proofs required to close `PC-4651`.)*

---

## 2. Archived Shards and Provenance

| Compressed Shard | Schema | Records |
|---|---|---:|
| `results_0.json.gz` | `replicas` | 128 |
| `results_1.json.gz` | `replicas` | 128 |
| `results_2.json.gz` | `replicas` | 128 |
| `results_3.json.gz` | `replicas` | 128 |

- Total records verified: **`512`**
- Compressed `data/` footprint: **`11536.5 KB`** (lossless `gzip -9 -n`, `mtime = 0`)
- Solver metadata sample: `{"pc": 4651, "shard": 0, "target": 128}`

---

## 3. Exact Recomputed Summary Statistics

All entries below are recomputed directly from the compressed JSON shards by `verify.py` (relative tolerance `1e-9`; full field table in `summary.json`).

| Field | Count | Min | Max | Mean | Std |
|---|---:|---:|---:|---:|---:|
| `N` | 512 | 128 | 256 | 192 | 64 |
| `contacts` | 512 | 240 | 752 | 461.438 | 161.803 |
| `d` | 512 | 3 | 3 | 3 | 0 |
| `energy_over_Nd` | 512 | 5.6087e-16 | 2.1113e-05 | 5.0337e-07 | 1.8316e-06 |
| `grad_rms` | 512 | 2.8535e-08 | 6.1261e-04 | 8.4306e-05 | 9.7105e-05 |
| `mean_force_div_d2` | 512 | 8.2364e-09 | 0.00138134 | 1.0895e-04 | 1.8159e-04 |
| `parent_accept` | 213 | 0.00274479 | 0.0747552 | 0.0302326 | 0.0121984 |
| `parent_e` | 512 | 0 | 1.5877e-05 | 7.2307e-07 | 2.0731e-06 |
| `phi` | 512 | 0.589999 | 0.629 | 0.6095 | 0.0145348 |
| `phi_start` | 512 | 0.59 | 0.629 | 0.6095 | 0.0145344 |
| `rattlers_lower_bound` | 512 | 2 | 256 | 132.125 | 92.7889 |
| `seed` | 512 | 4.6510e+12 | 4.6510e+12 | 4.6510e+12 | 1.1180e+06 |

---

## 4. Independent Verification

Run `bash verify.sh` (pure Python 3 standard library, zero external dependencies). It verifies:
1. Exact `gz_sha256`, `gz_bytes`, `raw_sha256`, and `raw_bytes` for every artifact in `data/manifest.json`.
2. Zero `NaN`/`Inf` values, schema consistency, record counts, failure totals, and seed uniqueness across all `4` shards.
3. Exact recomputation of all `12` numeric fields in `summary.json`.
4. Fail-closed rejection of `3/3` tamper tests (`bad_manifest_sha`, `perturbed_count`, `perturbed_stat`).

---

## 5. Sources (from problem definition)

- *A review on shear jamming*, Physics Reports, Volume 1038, 2 November 2023, Pages 1-18 — https://arxiv.org/abs/2306.13416 [posed]
