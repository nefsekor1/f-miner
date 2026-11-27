# F Miner (`f-miner`) — Pearl (PRL) HiveOS CUDA Miner

High-performance NVIDIA CUDA Tensor Core miner for **Pearl (`PRL`)** (`pearlhash` / NoisyGEMM `Int7xInt7ToInt32`) packaged as a **HiveOS Custom Miner** and preconfigured for **Kryptex Pool (`pool.kryptex.com`)**.

- Supported GPUs: NVIDIA RTX 20 / 30 / 40 / 50 series, A100, H100 (`sm_75` – `sm_120`)
- Supported Protocols: Pearl Certificate v3 (Salted) & v2 (Legacy), `stratum+tcp://`, `stratum+ssl://`, `stratum+ssl-insecure://`, gzip+base64 (`v2`)
- Default Pool: **Kryptex** (`stratum+ssl://prl.kryptex.network:8048` / `stratum+tcp://prl.kryptex.network:7048`)
- Dev Fee: **0.5%**

## HiveOS Kurulumu (Flight Sheet)

1. HiveOS panelinde **Flight Sheets -> Miner: Custom -> Setup Miner Config** alanını açın:
   - **Miner name:** `f-miner`
   - **Installation URL:** `https://github.com/nefsekor1/f-miner/releases/latest/download/f-miner-1.0.1-linux-x86_64.tar.gz` *(RTX 50xx için CUDA 12.8 / Ubuntu 22.04+ paketi de [Releases](https://github.com/nefsekor1/f-miner/releases) altındadır)*
   - **Hash algorithm:** `pearl`
   - **Wallet and worker template:** `%WAL%.%WORKER_NAME%`
   - **Pool URL:** `stratum+ssl://prl.kryptex.network:8048` *(veya TCP için `stratum+tcp://prl.kryptex.network:7048`, Avrupa sunucusu `prl-eu.kryptex.network`)*
   - **Pass:** `x`
   - **Extra config arguments:** `--cert-version auto --log-interval 10`
2. Riginize uygulayın; canlı loglar için Hive Shell'de `miner log` çalıştırın.
