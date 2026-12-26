# F Miner (`f-miner`) — NVIDIA CUDA Miner for HiveOS

NVIDIA CUDA madenci, **HiveOS Custom Miner** paketi olarak, **%1 dev fee** ile. Birincil coin **Pearl (`PRL`)** (`pearlhash` / NoisyGEMM `Int7xInt7ToInt32`); aynı binary ayrıca Qubitcoin, Decred, Quantus ve Nebius (NEB) modlarını da içerir (aşağıdaki **Algoritmalar** bölümüne bakın).

> **Durum / olgunluk:** PRL sahada kullanılıyor ve gerçek rig'lerde kabul edilmiş paylarla doğrulandı. QBC, DCR, QTC ve NEB kodda var ama canlı bir havuzda kabul edilmiş pay henüz doğrulanmadı; bunları deneysel sayın.

## Özellikler / Features
- **%1 Dev Fee**: Madenci açılışta bir kez ve sonra **saatte bir 36 saniye** geliştirici adresine yönlendirilir (1 saatlik döngünün %1'i). Kazım cüzdanı dev adresiyle aynıysa fee oturumu otomatik devre dışı kalır. PRL dev adresi: `prl1p8jvnu779jkuhm3s7f05vjsmwe82cnmrw86fqss2hpaf0aljajrzse8y3e2`.
- **Tensor Core Kernels**:
  - `sm_80 / sm_86 / sm_89 / sm_90 / sm_120` (RTX 30xx / 40xx / 50xx, A100, H100): `cp.async` 3-stage pipeline + XOR-swizzled shared memory + `ldmatrix.x4` + `mma.sync.aligned.m16n8k32.s32.s8.s8.s32` + warp-level BLAKE3 jackpot hashing.
  - `sm_75` (RTX 20xx Turing & GTX 16xx Turing): `nvcuda::wmma` `16x16x16` Tensor Core kernel.
  - Fallback `__dp4a` kernel for generic/older CUDA architectures.
- **Zero-Waste Jackpot Pipeline**: Evaluates jackpot folds and keyed BLAKE3 digests in registers/shared memory without a large global transcript buffer (~275 MiB VRAM per GPU for `32768x32768x4096`).
- **Dual Protocol Support (PRL)**: Certificate **v3 (Salted)** and **v2 (Legacy)** via `--cert-version auto|2|3`.
- **Multi-Pool Stratum Client (PRL)**:
  - `stratum+tcp://`, `stratum+ssl://`, `stratum+tls://`, `stratum+ssl-insecure://`, ve şemasız `host:port`.
  - gzip+base64 (`type="v2"`) pazarlığı, düz v1 yanıtı veren havuzlarla da uyumlu.
  - Kryptex için `wallet.worker` biçimlemesi, failover `-o` havuzlar, `mining.set_difficulty`, `client.reconnect`, TCP keepalive.
  - Her GPU bulgusu gönderilmeden önce CPU'da doğrulanır.
- **HiveOS Integration**: `h-manifest.conf`, `h-config.sh`, `h-run.sh`, `h-stats.sh`, atomik `/run/hive/f-miner-stats.json` (`hs_units: "khs"`, NVML sıcaklık/fan/güç, decimal `bus_numbers`, bayatlık kontrolü).
- **Canlı Terminal Paneli**: Shell'de `MADENCI` tablosu (GPU başına Hız / Sıcak / Fan / Güç / Verim / Kabul-Red / Havuz / En iyi). HiveOS logunda `--table-log` ile aynı tablo (varsayılan), `--no-tui` düz satır log.
- **GPU hatası kalıcı kaydı**: Bir kart CUDA hatası verip madenci çıktığında (kod 3, HiveOS yeniden başlatır) sebep ve saat `$HOME/.f-miner-faults.log` dosyasına yazılır (restart'ta silinmez).

---

## Algoritmalar / Coinler

Aynı binary birden çok coin içerir. Coin, Flight Sheet'in **Extra config** alanında `-a` ile seçilir. `-a` verilmezse **PRL** kazılır (mevcut PRL kurulumları aynen çalışmaya devam eder). Bilinmeyen bir `-a` değeri verilirse madenci sessizce PRL'e düşmez; net bir hata verip durur.

| Coin | `-a` değerleri | Varsayılan havuz | Durum |
|---|---|---|---|
| Pearl (PRL) | `pearl`, `prl` (veya `-a` yok) | `stratum+ssl://prl.kryptex.network:8048` | Çalışıyor (kabul edilmiş pay var) |
| Qubitcoin (QBC) | `qubitcoin`, `qbc`, `qhash` | `stratum+tcp://ru.luckypool.io:8610` | Deneysel (canlı pay doğrulanmadı) |
| Decred (DCR) | `decred`, `dcr`, `blake3` | `stratum+tcp://dcr.suprnova.cc:9333` | Deneysel (canlı pay doğrulanmadı) |
| Quantus (QTC) | `quantus`, `qtc`, `qpow` | `stratum+tcp://qtc.kryptex.network:7049` | Deneysel (canlı pay doğrulanmadı) |
| Nebius (NEB) | `neb`, `nebhash`, `nebhash2` | `stratum+tcp://neb-eu-1.pearlhash.io:10001` | Deneysel (canlı pay doğrulanmadı) |

**NEB için ek adım:** veri seti paketle birlikte gelmez. `--neb-dataset /yol/neb-datasets.bin` ile dosyayı verin (indirme: SilasEigen/neb sürümleri).

---

## HiveOS Kurulumu (Flight Sheet)

| Alan | Değer |
|---|---|
| **Miner name** | `f-miner` |
| **Installation URL** | `https://github.com/nefsekor1/f-miner/releases/latest/download/f-miner-x86_64.tar.gz` |
| **Hash algorithm** | `pearl` |
| **Wallet and worker template** | `%WAL%.%WORKER_NAME%` |
| **Pool URL** | Coin'in havuzu (PRL için aşağıya bakın). Birden çok havuzu boşluk **veya virgül** ile ayırabilirsiniz. |
| **Pass** | `x` |
| **Extra config arguments** | PRL için boş bırakılabilir; başka coin için `-a <coin>`, NEB için ayrıca `--neb-dataset <yol>`. Otomatik güncellemeyi kapatmak için `--no-update`. |

> **Sürüm / güncelleme:** HiveOS klasörü önbelleğe aldığı için yeni sürümü zorlamak isterseniz kurulum URL'sini sürümlü dosyaya çevirin veya rig'de `/hive/miners/custom/f-miner` klasörünü silip miner'ı yeniden başlatın. Madenci açılışta `releases/latest`'i kontrol edip kendini günceller (`--no-update` ile kapatılır).

### PRL havuzları

f-miner, Pearl havuzlarının ortak kullandığı **nesne tabanlı Pearl stratum** lehçesini konuşur (`mining.subscribe` yok; nesne authorize/notify/submit, v2'de gzip). Aynı lehçeyi kullanan her havuz olduğu gibi çalışır.

- **Test edildi (kabul edilmiş pay görüldü):** Kryptex — `stratum+ssl://prl.kryptex.network:8048` (TCP: `:7048`, Avrupa: `prl-eu.kryptex.network`); 2Miners — SOLO havuzunda doğrulandı, paylar kredilendi (PPLNS `stratum+tcp://prl.2miners.com:1818` henüz canlı görülmedi).
- **Çalışması beklenir, henüz pay doğrulanmadı (aynı lehçe):** Suprnova (`prl.suprnova.cc`), LuckyPool (`stratum+ssl://pearl-eu1.luckypool.io:3360`, sertifika sabit), HeroMiners (`stratum+ssl://<bölge>.pearl.herominers.com:1200`; bölgeler: us, ca, de, fr, fi, ru, hk, sg, **tr**, au, br …), pearlhash.io (`pearl-eu-1.pearlhash.io:9000`), PearlFortune (`global.pearlfortune.org:8888`, SSL).
- **Uyumluluğu henüz doğrulanmadı:** pearlhash.xyz, Peryn, JetSki.
- **F2Pool** (`pearl.f2pool.com:5500`): hesap gerektirir ve boşta bağlantıyı düşürür; Extra config'e `--keepalive 15` ekleyerek kullanın (aşağıya bakın).

Şemasız adres (`host:port`) yazılırsa önce TLS, olmazsa düz TCP denenir. Birden fazla `-o` / Pool URL yedek olarak sırayla kullanılır.

**İleri havuz uyumu (yalnız PRL).** Flight Sheet'in Extra config alanına ekleyebileceğin bayraklar (ortam değişkeni olarak da çalışır):
- `--keepalive <sn>` (veya `PRL_KEEPALIVE=<sn>`): boşta bağlantıyı düşüren havuzlar için her `<sn>` saniyede bir uygulama-içi `mining.ping` gönderir. Varsayılan kapalı; açılmadıkça dev-fee dahil tüm bağlantılar eskisi gibi davranır. F2Pool için ör. `--keepalive 15`.
- `--legacy-auth` (veya `PRL_LEGACY_AUTH=1`): authorize'ı doğrudan eski dizi `["user","password"]` biçimiyle başlatır. Normalde gerekmez: f-miner önce nesne biçimini dener, havuz reddederse aynı bağlantıda diziyi dener ve çalışanı sonraki bağlantılar için hatırlar.

---

## CLI Parametreleri

```text
-a, --algo <coin>           pearl|prl (varsayılan) | qubitcoin|qbc|qhash | decred|dcr|blake3
                            | quantus|qtc|qpow | neb|nebhash
-o, --pool <url>            Havuz URL'si (birden fazla -o ile yedek havuz)
-u, --wallet <address>      Cüzdan adresi (seçili coin'e göre)
-w, --worker <name>         Worker adı (varsayılan: hostname)
-p, --pass <password>       Havuz şifresi / zorluk ipucu (varsayılan: x)
-d, --gpus <0,1,...>        Kullanılacak CUDA GPU ID listesi (varsayılan: tümü)
    --neb-dataset <path>    (yalnız NEB) nebhash veri seti dosyası yolu
    --keepalive <sec>       (yalnız PRL) boşta atan havuzlar için mining.ping (varsayılan: kapalı)
    --legacy-auth           (yalnız PRL) authorize'ı eski dizi biçimiyle başlat (normalde gerekmez)
    --cert-version <mode>   (yalnız PRL) auto | 2 | 3 (varsayılan: auto)
    --m / --n / --k / --rank  (yalnız PRL) Matris boyutları (32768 / 32768 / 4096 / 128)
    --stats-file <path>     HiveOS istatistik JSON dosya yolu
    --log-interval <sec>    Düz log istatistik aralığı (varsayılan: 10)
    --no-tui                Canlı tabloyu kapat, düz satır log kullan
    --table-log             MADENCI tablosunu düz loga bas (HiveOS `miner log`)
    --tune                  (yalnız PRL) GEMM çekirdek varyantlarını yeniden ölç
    --self-test             CPU + GPU doğrulama testini çalıştır
    --bench [sn]            Çevrimdışı çoklu GPU TH/s performans testi
```

> Canlı `MADENCI` tablosu yalnızca gerçek bir terminalde (TTY, en az 100 sütun) görünür. HiveOS `miner log` ve `--no-tui` her zaman düz satır log kullanır.
