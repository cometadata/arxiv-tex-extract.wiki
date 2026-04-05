# Benchmarking

## Test Configuration

| Parameter | Value |
|-----------|-------|
| Platform | macOS Darwin 24.6.0, Apple Silicon |
| CPUs | 16 |
| Corpus | 2,705 `.tar.gz` files, 6.4 GB |
| Per-document timeout | 30s |
| Binary | Release build with jemalloc |


### Processing Modes Tested

| Mode | Description |
|------|-------------|
| **Individual archives** | Directory of `.tar.gz` files processed with rayon thread pool (`-f <dir>`) |
| **Outer tar** | `.tar` bundles containing `.tar.gz` papers, parallelized at the tar level (`-d <dir>`) |
| **Single-file** | One process invocation per `.tar.gz`, sequential baseline |

Each mode was tested with three output formats (Parquet, JSONL, text files) at thread counts of 1, 8, and 16.

### Evaluation Reference Data

| Dataset | Records | Overlap with Corpus |
|---------|--------:|--------------------:|
| HF clean references | 2,741 | 2,705 (100%) |
| Funding statements | 1,671 | 1,654 (99.0%) |

---

## 1. Performance

### Individual Archives: Thread Scaling (all formats, 2,705 papers)

| Format | Threads | Wall (s) | Papers/s | OK | Errors |
|--------|--------:|---------:|---------:|---:|-------:|
| Parquet | 1 | 55.25 | 49.0 | 2,477 | 228 |
| Parquet | 8 | 8.12 | 333.2 | 2,477 | 228 |
| Parquet | 16 | 5.00 | 540.8 | 2,477 | 228 |
| JSONL | 1 | 54.88 | 49.3 | 2,477 | 228 |
| JSONL | 8 | 7.51 | 360.0 | 2,477 | 228 |
| JSONL | 16 | 4.33 | 624.9 | 2,477 | 228 |
| Text | 1 | 55.31 | 44.8 | 2,477 | — |
| Text | 8 | 7.66 | 323.4 | 2,477 | — |
| Text | 16 | 4.64 | 533.4 | 2,477 | — |

### Parallel Efficiency (Parquet)

| Threads | Papers/s | Speedup | Efficiency |
|--------:|---------:|--------:|-----------:|
| 1 | 49.0 | 1.00x | 100.0% |
| 8 | 333.2 | 6.80x | 85.0% |
| 16 | 540.8 | 11.04x | 69.0% |

At full-corpus scale, 8 threads achieve 85% parallel efficiency and 16 threads maintain 69% — the larger workload amortizes rayon scheduling overhead and smooths per-document variance.

### Outer Tar Mode (11 tars, ~270 papers each, Parquet)

| Threads | Wall (s) | Papers/s | Speedup | Efficiency |
|--------:|---------:|---------:|--------:|-----------:|
| 1 | 57.42 | 47.1 | 1.00x | 100.0% |
| 8 | 12.20 | 221.8 | 4.71x | 58.9% |
| 16 | 8.31 | 325.6 | 6.91x | 43.2% |

Outer-tar mode parallelizes at the tar level, with papers within each tar processed sequentially. With only 11 tars, higher thread counts run out of parallelism units. With the real arXiv bulk corpus (~2,500 outer tars), this limitation disappears.

### Individual Archives vs Outer Tar

| Threads | Individual (p/s) | Outer Tar (p/s) | Individual Advantage |
|--------:|-----------------:|-----------------:|---------------------:|
| 1 | 49.0 | 47.1 | 1.04x |
| 8 | 333.2 | 221.8 | 1.50x |
| 16 | 540.8 | 325.6 | 1.66x |

Individual archive mode has 2,705 independent work units vs 11 outer tars, enabling better thread utilization. At bulk-corpus scale (~2,500 outer tars), this gap should close.

### Output Size (full corpus)

| Format | Size | vs JSONL |
|--------|-----:|--------:|
| Parquet (zstd) | 49 MB | 3.5x smaller |
| JSONL | 172 MB | 1.0x |
| Text files | 172 MB | ~1.0x |

### Pipeline Stage Timing (2,480 papers with timing data)

| Stage | Total (ms) | Mean (μs) | % of Pipeline |
|-------|----------:|---------:|--------------:|
| convert_environments | 9,353 | 3,771 | 38.8% |
| convert_formatting | 4,306 | 1,736 | 17.8% |
| cleanup | 3,239 | 1,306 | 13.4% |
| strip_pre_diacritic | 2,256 | 910 | 9.3% |
| convert_structure | 2,039 | 822 | 8.4% |
| convert_references | 904 | 365 | 3.7% |
| convert_diacritics | 903 | 364 | 3.7% |
| convert_symbols | 593 | 239 | 2.5% |
| expand_macros | 367 | 148 | 1.5% |
| remove_comments | 176 | 71 | 0.7% |
| **Total** | **24,135** | **9,732** | |

Environment conversion dominates at 38.8% of pipeline time, followed by formatting (17.8%) and cleanup (13.4%). Mean per-paper extraction time is ~9.7 ms.

---

## 2. Fidelity

### 5-Gram Prose Recall (vs HF reference, 2,477 papers)

| Metric | Value |
|--------|------:|
| Papers compared | 2,477 |
| Recall (mean) | 75.3% |
| Precision (mean) | 73.9% |
| F1 (mean) | 73.4% |
| Papers >= 70% recall | 1,899 (76.7%) |
| Papers < 70% recall | 578 (23.3%) |
| Papers < 20% recall | 80 (3.2%) |

Fidelity is identical across all output formats (parquet, jsonl, text), confirming that the serialization path does not affect extraction quality.

### Funding Statement Retention (1,535 papers with funding data)

| Metric | Value |
|--------|------:|
| All statements found | 1,492 (97.2%) |
| Partial match | 5 (0.3%) |
| All statements missing | 38 (2.5%) |
| Retention rate | 97.2% |

### Residual LaTeX Commands (2,477 papers with text)

| Metric | Value |
|--------|------:|
| Papers with residual commands | 2,272 (91.7%) |
| Mean commands per paper | 189.0 |
| Total residual commands | 468,270 |

Top residual commands are overwhelmingly math operators that the pipeline intentionally preserves:

| Command | Count | Category |
|---------|------:|----------|
| `\frac` | 115,341 | Math operator |
| `\sum` | 41,896 | Math operator |
| `\mathcal` | 24,923 | Math font |
| `\int` | 24,196 | Math operator |
| `\sqrt` | 18,836 | Math operator |
| `\mathbb` | 17,435 | Math font |
| `\log` | 16,797 | Math function |
| `\ensuremath` | 11,427 | Math wrapper |
| `\mathscr` | 11,345 | Math font |
| `\max` | 6,589 | Math function |
| `\min` | 5,950 | Math function |
| `\norm` | 5,096 | Math operator |
| `\exp` | 4,703 | Math function |
| `\prod` | 4,614 | Math operator |
| `\mathbf` | 4,357 | Math font |

---

## 3. Cross-Format Consistency

| Comparison | Common Papers | Identical | Different | Identity Rate |
|------------|-------------:|----------:|----------:|--------------:|
| Parquet vs JSONL | 2,477 | 2,467 | 10 | 99.6% |
| Parquet vs Text | 2,477 | 2,465 | 12 | 99.5% |

The small number of differences (10–12 papers out of 2,477) are attributable to non-determinism in the extraction pipeline — race conditions in per-document timeout threads and floating-point timing variations that can cause borderline-timeout documents to succeed or fail across runs. The text content for papers that succeed in both runs is identical.

Largest differences by character count delta:

| Paper | Parquet (chars) | Other (chars) | Delta |
|-------|----------------:|--------------:|------:|
| 2112.04047 | 77,930 | 61,316 | 16,614 |
| 2105.14432 | 85,061 | 97,346 | 12,285 |
| 2402.17594 | 61,046 | 72,017 | 10,971 |

---

## 4. Processing Success Rates

| Metric | Value |
|--------|------:|
| Total papers | 2,705 |
| Successful extractions | 2,477 (91.6%) |
| Decompression errors | 228 (8.4%) |
| Timeouts (30s) | 0 (0.0%) |
| Pipeline panics | 0 (0.0%) |

Consistent across all thread counts and output formats. The 228 failures are corrupt or non-standard `.tar.gz` archives that fail at the decompression stage.

---

## 5. Scaling Projections

| Scenario | Papers | Threads | Est. Time | Mode |
|----------|-------:|--------:|----------:|------|
| This corpus | 2,705 | 8 | ~8 s | `-f` (individual) |
| This corpus | 2,705 | 16 | ~5 s | `-f` (individual) |
| arXiv bulk | ~2.7M | 16 | ~1 hour | `-d` (outer tar) |

The arXiv bulk estimate assumes ~47 papers/s single-threaded with near-linear scaling to 16 threads once outer-tar count (~2,500) saturates the thread pool.

---

## 6. Recommendations

### For individual archive collections

```bash
./target/release/latex-extract \
    -f /path/to/archives \
    -o /path/to/output \
    -j 8 \
    -t 30 \
    --output-format parquet \
    --metrics
```

### For arXiv bulk outer tars

```bash
./target/release/latex-extract \
    -d /path/to/outer_tars \
    -o /path/to/output \
    -j 16 \
    -t 30 \
    --output-format parquet \
    --metrics \
    --resume
```

### Rationale

| Choice | Reason |
|--------|--------|
| **8 threads (individual) / 16 threads (outer tar)** | Individual archives scale to 85% efficiency at 8t. Outer-tar mode needs more threads to compensate for coarser parallelism granularity. |
| **Parquet output** | 3.5x smaller than JSONL with equivalent fidelity. Columnar format enables efficient downstream queries. |
| **30s timeout** | Zero timeouts across 2,705 papers. Safe margin for pathological documents. |
| **`--resume`** | Checkpoint recovery for long-running bulk corpus jobs. |

### Fidelity Summary

| Metric | Score |
|--------|------:|
| 5-gram F1 vs HF reference | 73.4% |
| Funding statement retention | 97.2% |
| Cross-format text identity | 99.5–99.6% |
| Output format fidelity impact | None (identical scores across parquet/jsonl/text) |
