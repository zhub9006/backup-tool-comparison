# Open-Source Backup & Disaster Recovery Tool Comparison

> **Purpose:** Help businesses choose the safest, most reliable open-source backup tool by comparing the four leading options side by side — including features, maintenance health, and known data-loss / reliability risks.

---

## Executive Summary

| Criteria | 🏆 Recommendation |
|---|---|
| **Safest for general business file-server backup** | **Restic** — strongest cryptographic integrity model, largest community, most actively mature codebase |
| **Safest for Kubernetes disaster recovery** | **Velero** — purpose-built for K8s, CNCF-backed, but lacks backup integrity verification (being addressed) |
| **Best deduplication efficiency** | **BorgBackup** — excellent space savings, but borg 2 is still in beta; stick with borg 1.x for production |
| **Best GUI / cloud-storage UX** | **Duplicati** — friendliest interface, but carries the highest data-corruption risk profile |

---

## At-a-Glance Comparison

| | **Velero** | **Restic** | **BorgBackup** | **Duplicati** |
|---|---|---|---|---|
| **GitHub** | [velero-io/velero](https://github.com/velero-io/velero) | [restic/restic](https://github.com/restic/restic) | [borgbackup/borg](https://github.com/borgbackup/borg) | [duplicati/duplicati](https://github.com/duplicati/duplicati) |
| **Stars** | 10,043 ⭐ | 33,892 ⭐ | 13,399 ⭐ | 14,627 ⭐ |
| **Forks** | 1,538 | 1,769 | 854 | 1,045 |
| **Language** | Go | Go | Python (C/Cython hot paths) | C# |
| **License** | Apache-2.0 | BSD-2-Clause | BSD-3-Clause | MIT |
| **Latest commit** | June 5, 2026 | June 5, 2026 | June 6, 2026 | June 5, 2026 |
| **Primary use case** | Kubernetes backup & migration | General-purpose file backup | General-purpose file backup (dedup-focused) | Cloud-destinated backup with GUI |
| **Encryption** | Optional (SSE-C at rest) | Always-on (AES-256 + Poly1305) | Always-on (AES-OCB / ChaCha20-Poly1305) | Always-on (AES-256 or GPG) |
| **Deduplication** | No (snapshot-based) | Content-defined chunking | Content-defined chunking | Block-level incremental |
| **Compression** | No | No (planned) | Yes (lz4, zstd, zlib, lzma) | Yes (gzip, lzma, zstd) |
| **Cloud backends** | S3, Azure, GCS (via plugins) | 10+ native + rclone bridge | SSH/SFTP only (native) | 20+ cloud providers native |
| **GUI** | No (CLI + K8s API) | No (CLI; 3rd-party: Backrest, Vorta) | No (CLI; 3rd-party: Vorta, borg-ui) | Yes (web UI built-in) |
| **Verification / check** | Limited (no integrity checksums yet) | `restic check` — full repo verify | `borg check` — full repo verify | `repair` command (unreliable per issues) |
| **Reproducible builds** | N/A | Yes (since v0.6.1) | N/A | N/A |
| **Governance** | CNCF Sandbox | Community | Community | Community / Open Collective |

---

## Detailed Feature Breakdown

### 1. Velero

**Best for:** Organizations running Kubernetes who need cluster-level backup, migration, and disaster recovery.

| Feature | Details |
|---|---|
| **Scope** | Kubernetes resources (etcd snapshots) + persistent volumes (CSI snapshots, FS backup via Kopia) |
| **Scheduling** | Cron-based schedules via K8s CRDs |
| **Backup targets** | S3, Azure Blob, GCS (via provider plugins) |
| **Restore granularity** | Namespace-level, label-selector, resource-type filtering |
| **Hooks** | Pre/post backup and restore hooks |
| **Multi-cluster** | Yes (backup in one cluster, restore in another) |
| **RBAC** | Full K8s RBAC integration |

**Strengths:**
- CNCF Sandbox project with corporate backing (VMware-originated)
- Deep Kubernetes integration — understands CRDs, PVs, namespaces
- Active development with regular releases (v1.18 is current)
- Well-documented with a clear support policy and upgrade path
- CII Best Practices badge

**Weaknesses:**
- **No backup integrity verification** — no checksums or signatures are generated for backup artifacts. If an attacker or bit-rot corrupts the backup store, Velero cannot detect it before restore. ([Issue #9187](https://github.com/velero-io/velero/issues/9187), [#3875](https://github.com/velero-io/velero/issues/3875))
- Not a general-purpose file backup tool — only works within Kubernetes
- PVB (Pod Volume Backup) can get stuck indefinitely in edge cases ([Issue #9718](https://github.com/velero-io/velero/issues/9718))
- S3-compatible storage compatibility issues (e.g., Ceph) ([Issue #9804](https://github.com/velero-io/velero/issues/9804))

---

### 2. Restic

**Best for:** General-purpose, cross-platform file backup where data integrity and security are paramount.

| Feature | Details |
|---|---|
| **Scope** | Files and directories on Linux, macOS, Windows, FreeBSD, OpenBSD |
| **Scheduling** | External (cron, systemd timers, resticprofile, Backrest) |
| **Backup targets** | Local, SFTP, REST server, S3, B2, Azure, GCS, Swift, + rclone bridge |
| **Encryption** | Always-on, AES-256-CTR + Poly1305-AES per blob |
| **Dedup** | Content-defined chunking (min 512 KiB – 8 MiB variable) |
| **Verification** | `restic check` reads every blob and verifies cryptographic integrity |
| **Mount** | FUSE mount for browsing snapshots |
| **Reproducible builds** | Yes, since v0.6.1 |

**Strengths:**
- **Strongest integrity guarantees** of all four tools — every blob is authenticated-encrypted; any corruption is detected on `check` or `restore`
- Largest community (33.9k stars) and most mature Go codebase
- Reproducible builds allow independent binary verification
- Cross-platform and backend-agnostic
- `restic check` provides full repository verification
- Active, responsive maintainers

**Weaknesses:**
- No built-in compression (planned for future version)
- No built-in scheduling or GUI (requires external tools like resticprofile or Backrest)
- No redundancy / error-correction coding in the repository format — if a blob is lost, affected files cannot be recovered ([Issue #256](https://github.com/restic/restic/issues/256), [#804](https://github.com/restic/restic/issues/804))
- Rare reports of hash-mismatch corruption during backup, often traced to hardware issues or filesystem quirks (e.g., mergerfs) ([Issue #5417](https://github.com/restic/restic/issues/5417))
- `restore --delete` flag can unexpectedly delete files outside snapshot data ([Issue #21819](https://github.com/restic/restic/issues/21819))
- No native cloud-storage support beyond the listed backends (rclone bridge fills the gap)

---

### 3. BorgBackup

**Best for:** Linux/macBSD servers where deduplication efficiency and compression are critical, and an SSH-based workflow is acceptable.

| Feature | Details |
|---|---|
| **Scope** | Files and directories on Linux, macOS, FreeBSD, OpenBSD, WSL |
| **Scheduling** | External (cron, systemd, borgmatic) |
| **Backup targets** | Local, SSH/SFTP (remote Borg required for efficient transfer) |
| **Encryption** | Always-on option: AES-OCB or ChaCha20-Poly1305 (authenticated) |
| **Dedup** | Content-defined chunking (variable length, same-repo cross-machine) |
| **Compression** | lz4, zstd, zlib, lzma |
| **Verification** | `borg check` — verifies repo and archive integrity |
| **Mount** | FUSE mount for browsing archives |
| **Obfuscation** | Optional size obfuscation to resist fingerprinting |

**Strengths:**
- Best-in-class deduplication — cross-machine, cross-archive, content-defined
- Compression built-in (zstd offers excellent speed/ratio trade-off)
- Authenticated encryption with obfuscation options
- Efficient remote backups via SSH (only new chunks transferred)
- Long track record (borg 1.x is battle-tested)
- CII Best Practices badge

**Weaknesses:**
- **Borg 2 is still in beta** — the project explicitly warns: "DO NOT USE BORG2 FOR YOUR PRODUCTION BACKUPS!" Stick with borg 1.x for now
- **Sporadic repository corruption** has been reported, especially with certain remote storage backends (Hetzner StorageBox). The root cause is debated but often attributed to hardware or filesystem issues. Recovery requires `borg check --repair`, which replaces missing chunks with zeros — data is permanently lost for those chunks. ([Issue #6140](https://github.com/borgbackup/borg/issues/6140) — 76 comments, open since 2022)
- Archive authentication verification failures reported by users ([Issue #7802](https://github.com/borgbackup/borg/issues/7802) — 36 comments)
- No native cloud backend support — requires SSH, which limits remote storage options
- No built-in redundancy / error correction ([Issue #225](https://github.com/borgbackup/borg/issues/225) — open since 2015)
- BTRFS subvolume handling can silently skip data ([Issue #4009](https://github.com/borgbackup/borg/issues/4009) — 35 comments)
- `borg check` can crash in certain corruption scenarios ([Issue #3225](https://github.com/borgbackup/borg/issues/3225))
- Python-based — more resource-intensive than Go-based alternatives for very large repos

---

### 4. Duplicati

**Best for:** Non-technical users who need a GUI-driven backup to cloud storage with built-in scheduling.

| Feature | Details |
|---|---|
| **Scope** | Files and directories on Windows, macOS, Linux |
| **Scheduling** | Built-in scheduler |
| **Backup targets** | 20+ cloud providers (S3, B2, Azure, OneDrive, GCS, Dropbox, MEGA, SFTP, WebDAV, etc.) |
| **Encryption** | AES-256 or GPG |
| **Dedup** | Block-level incremental |
| **Compression** | gzip, lzma, zstd |
| **Verification** | `repair` command, but reliability is questionable (see issues) |
| **GUI** | Built-in web UI |
| **VSS/LVM** | Supports Volume Snapshot Service (Windows) and LVM (Linux) for open files |

**Strengths:**
- Most user-friendly — built-in web UI, scheduler, and auto-updater
- Broadest cloud backend support (20+ providers out of the box)
- AES-256 encryption with GPG option
- VSS/LVM support for backing up open/locked files
- MIT licensed

**Weaknesses:**
- **⚠️ Highest data-corruption risk profile of all four tools.** Multiple long-standing, unresolved issues report database corruption and failed restores:
  - DB corruption: "Unexpected difference in fileset" after interrupted backups — open since 2019, labeled `bug` + `core logic` ([Issue #3644](https://github.com/duplicati/duplicati/issues/3644) — 19 comments, still open)
  - Restore fails with missing blocks after dblock upload failure ([Issue #6626](https://github.com/duplicati/duplicati/issues/6626))
  - "Corrupt backup cannot be repaired" ([Issue #3037](https://github.com/duplicati/duplicati/issues/3037) — 16 comments)
  - "Can't repair after crash" ([Issue #2501](https://github.com/duplicati/duplicati/issues/2501))
  - Restore function does not work ([Issue #4827](https://github.com/duplicati/duplicati/issues/4827))
- Local SQLite database is a single point of failure — corruption requires full database rebuild
- No authenticated encryption (unlike Restic/Borg) — integrity is checked via hash but not cryptographically authenticated
- Still in "beta" / "canary" release channel — no stable v2 release after many years
- Smaller contributor base compared to Restic/Borg

---

## Maintenance & Community Health

| Metric | Velero | Restic | BorgBackup | Duplicati |
|---|---|---|---|---|
| **Last commit** | June 5, 2026 | June 5, 2026 | June 6, 2026 | June 5, 2026 |
| **Release cadence** | Regular (v1.18 current) | Regular (v0.18 current) | Steady (borg 1.x stable; 2.x beta) | Continuous canary builds |
| **Open issues** | ~267 related to data/integrity | ~238 related to data/integrity | ~127 related to data/integrity | ~266 related to data/integrity |
| **Governance** | CNCF Sandbox (corporate backing) | Community (core team) | Community (solo primary maintainer) | Community (solo primary maintainer) |
| **Security policy** | Yes (SECURITY.md) | Yes (via HackerOne) | Yes (SECURITY.md) | Yes (SECURITY.md) |
| **Bus factor risk** | Low (multiple maintainers) | Medium (small core team) | High (ThomasWaldmann is primary) | High (Kenneth Skovhede is primary) |

---

## Data-Loss & Reliability Risk Summary

| Risk Category | Velero | Restic | BorgBackup | Duplicati |
|---|---|---|---|---|
| **Silent data corruption** | ⚠️ Possible — no integrity checksums on backup artifacts | ✅ Detected — every blob is authenticated | ⚠️ Possible — rare but reported sporadic repo corruption | 🔴 Likely — multiple DB corruption reports |
| **Restore failure** | Low risk (K8s-native restore) | Low risk (`restic check` catches issues) | Medium risk (some corruption requires `--repair` with zero-fill) | 🔴 High risk — multiple reports of restore failures |
| **Backup interruption safety** | Good (K8s job management) | Good (atomic snapshots) | Good (transactions) | 🔴 Poor — interrupted backups can corrupt local DB |
| **Error correction / redundancy** | None | None (feature requested since 2015) | None (feature requested since 2015) | None |
| **Cryptographic integrity** | No | Yes (per-blob AEAD) | Yes (per-chunk AEAD) | Partial (hash-based, not AEAD) |
| **Disaster: lost repository chunks** | N/A (depends on storage backend) | Affected files unrecoverable | `--repair` replaces with zeros | Affected files unrecoverable |

---

## Recommendations

### 🥇 For General Business File/Server Backup → **Restic**

Restic offers the strongest safety guarantees for business data:
- **Authenticated encryption on every blob** means any tampering or bit-rot is immediately detected
- `restic check` provides comprehensive repository verification
- Largest community and most battle-tested codebase (33.9k stars)
- Reproducible builds allow supply-chain verification
- Pair with **Backrest** (web UI) or **resticprofile** (scheduler) for a complete solution

**Caveat:** No built-in redundancy — follow the 3-2-1 rule and maintain multiple backup repositories.

### 🥈 For Kubernetes Disaster Recovery → **Velero**

If your infrastructure is Kubernetes-first, Velero is the only purpose-built option:
- CNCF-backed with corporate governance
- Understands K8s resources, CRDs, and persistent volumes
- **Critical gap:** No backup integrity verification yet. Monitor [Issue #9187](https://github.com/velero-io/velero/issues/9187) for progress.
- Mitigate by running periodic test restores into a staging cluster

### 🥉 For Maximum Deduplication Savings → **BorgBackup 1.x**

Choose Borg if you need the best dedup ratios and compression, and SSH-based storage works for you:
- Stick with **borg 1.x** — borg 2 is explicitly not production-ready
- Run `borg check` regularly (weekly recommended)
- Be aware of sporadic corruption reports — use ECC RAM and reliable storage
- Pair with **borgmatic** for easy configuration and scheduling

### ⚠️ Use Duplicati With Caution → **Not Recommended for Business-Critical Data**

While Duplicati has the friendliest UI, its data-corruption track record is concerning:
- Multiple unresolved `core logic` bugs related to DB corruption and restore failures
- Still in canary/beta after years — no stable release
- If you must use Duplicati, maintain a **secondary backup** with a different tool and verify restores frequently

---

## Defense-in-Depth Recommendations

Regardless of which tool you choose, follow these practices:

1. **3-2-1 Rule:** 3 copies, 2 different media, 1 off-site
2. **Verify restores regularly** — schedule monthly test restores to a staging environment
3. **Monitor backup jobs** — alert on failures immediately
4. **Use ECC RAM** on backup servers to prevent silent corruption
5. **Encrypt at rest** — even if your tool encrypts, add storage-layer encryption for defense-in-depth
6. **Maintain a secondary backup** with a different tool — if your primary tool has a bug, the secondary may still work
7. **Test disaster recovery procedures** — document and rehearse your restore process quarterly

---

*This comparison was compiled on June 6, 2026, based on public GitHub data, issue trackers, and project documentation. Issue counts and statuses may change over time — always verify current status before making decisions.*
