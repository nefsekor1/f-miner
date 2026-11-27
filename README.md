# F Miner (`f-miner`) — Pearl (PRL) HiveOS CUDA Miner

High-performance NVIDIA CUDA Tensor Core miner for **Pearl (`PRL`)** (`pearlhash` / NoisyGEMM `Int7xInt7ToInt32`) packaged as a **HiveOS Custom Miner**.

- Supported GPUs: NVIDIA RTX 20 / 30 / 40 / 50 series, A100, H100 (`sm_75` – `sm_120`)
- Supported Protocols: Pearl Certificate v3 (Salted) & v2 (Legacy), `stratum+tcp://`, `stratum+ssl://`, `stratum+ssl-insecure://`, gzip+base64 (`v2`)
- Dev Fee: **0.5%**

## HiveOS Kurulumu (Flight Sheet)

1. HiveOS panelinde **Flight Sheets -> Miner: Custom -> Setup Miner Config** alanını açın:
   - **Miner name:** `f-miner`
   - **Installation URL:** `https://github.com/nefsekor1/f-miner/releases/latest/download/f-miner-1.0.0-linux-x86_64.tar.gz` *(RTX 50xx Blackwell için `f-miner-1.0.0-cuda128-ubuntu22.04-linux-x86_64.tar.gz` de [Releases](https://github.com/nefsekor1/f-miner/releases) altındadır)*
   - **Hash algorithm:** `pearl`
   - **Wallet and worker template:** `%WAL%.%WORKER_NAME%`
   - **Pool URL:** `%URL%` (ör. `stratum+tcp://havuz:port` veya `stratum+ssl://havuz:port`)
   - **Pass:** `x`
   - **Extra config arguments:** `--cert-version auto --log-interval 10`
2. Riginize uygulayın; canlı loglar için Hive Shell'de `miner log` çalıştırın.
