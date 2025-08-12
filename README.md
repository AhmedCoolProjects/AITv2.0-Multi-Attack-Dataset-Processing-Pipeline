# AITv2.0 Multi-Attack Dataset Processing Pipeline

## Motivation

Intrusion detection research on heterogeneous enterprise logs is slowed by: (1) fragmented raw archives, (2) inconsistent timestamp formats, (3) dispersed ground‑truth labels, (4) noisy high‑variance tokens (paths, hashes, addresses), and (5) lack of a single normalized, analysis‑ready table. This pipeline consolidates the AITv2.0 multi‑attack datasets into a reproducible, uniform, labeled corpus to accelerate feature engineering, baselining, and model benchmarking.

![alt text](staticts_normal_anomalous.png)

## What This Notebook Provides

- Automated download & extraction of selected datasets.
- Programmatic path discovery + alignment of raw logs with label JSON lines.
- Construction of typed data objects (see [`LoadDataset`](github/AITv2.0 Multi-Attack Dataset Processing Pipeline/AITv2_datasets.ipynb)) wrapping per‑source log collections.
- Unified timestamp extraction across Apache access/error, syslog, auditd, OpenVPN, and JSON beats events.
- Optional JSON metricbeat flatten + human‑readable reformatting.
- Label presence → binary target (Normal=0 / Anomalous=1).
- Content cleaning to reduce sparsity (hex blobs, memory addrs, long numerics, IPs, deep paths, URLs, emails).
- Merging, ordering, and persistence of per‑dataset consolidated CSVs for downstream ML.
- Basic distribution plot of normal vs anomalous counts across hosts.

## Covered Sources

Intranet server (auth, apache access/error, audit, monitoring), internal file share (audit), firewall (DNS), VPN server (OpenVPN). Datasets selectable (e.g. `fox`, `russellmitchell`, etc.).

## Core Components

- Data classes: log + label containers.
- Loader / merger: [`LoadDataset`](github/AITv2.0 Multi-Attack Dataset Processing Pipeline/AITv2_datasets.ipynb) (methods: preprocess, extract_timestamp, reformat_json_like, save_merged).
- Cleaning utility producing normalized `Content` and `Label`.
- Simple analytics snippet for class balance visualization.

## Typical Workflow

1. Set `BASE_PATH`.
2. Choose `DATASETS`.
3. Run `download_dataset`.
4. Instantiate `LoadDataset` per target and call `.run()`.
5. Use produced `preprocess/<dataset>/*.csv` and `<dataset>_all.csv`.
6. Apply cleaning + label mapping and save to `prod/`.
7. Load `prod/*_all.csv` for modeling / EDA.

## Quick Start (Minimal)

```python
BASE_PATH = Path("/data/aitv2")
DATASETS = ["fox","russellmitchell"]
download_dataset(DATASETS)
fox = LoadDataset("fox"); fox.run()
```

## Extensibility Ideas

- Add parsing regex for additional timestamp formats.
- Plug anomaly scores alongside labels.
- Stream processing adapter for online experiments.
- Schema versioning + validation tests.

## Why It Helps Research

Reduces repetitive ETL boilerplate, enforces consistent temporal ordering, preserves label lineage, and outputs leaner textual content—lowering barrier to rapid model iteration and fair cross‑dataset evaluation.

## Citation

If you use the pipeline, cite original AITv2.0 dataset (Zenodo) plus this repository.

<!-- ## License

Add license statement here. -->

## Disclaimer

Ensure compliance with dataset usage terms and anonymization
