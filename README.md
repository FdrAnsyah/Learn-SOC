# 🛡️ Learn-SOC

Repository dokumentasi perjalanan belajar **Security Operations Center (SOC) Analyst** oleh **Ferdiansyah** — mencakup catatan materi, laporan investigasi alert/lab (*write-up*), daftar platform praktik, referensi, serta portfolio *home lab & project*.

---

## 📊 Ringkasan Progress Saat Ini

| Fase | Fokus Materi | Status | Progres |
| :--- | :--- | :--- | :--- |
| **Fase 1** | Fondasi & Triage (SOC L1 Core) | 🟢 Sedang Berjalan | 1 / 7 topik |
| **Fase 2** | Investigasi & Analisis Ancaman (L1 → L2) | ⏳ Berikutnya | 0 / 5 topik |
| **Fase 3** | Detection Engineering, Hunting & IR | ⏳ Direncanakan | 0 / 5 topik |
| **Fase 4** | Home Lab & Portfolio Projects | ⏳ Direncanakan | 0 / 4 project |

- **Fokus Aktif:** *LetsDefend — SOC Fundamentals*
- **Update Terbaru:** [`WU: SOC Types and Roles — LetsDefend`](./write-ups/fase-1-fondasi-triage/2026-12-01-soc-types-and-roles-letsdefend.md) (2026-12-01)
- **Detail Progress & Backlog:** Lihat [`PROGRESS.md`](./PROGRESS.md)

---

## 📁 Struktur Repository

```text
Learn-SOC/
├── README.md                          # Ringkasan utama, roadmap, & navigasi repo
├── PROGRESS.md                        # Log aktivitas belajar & checklist topik ke depan
├── .gitignore                         # Filter artefak sensitif/dump besar (.pcap, .evtx, dll.)
├── platforms/
│   └── README.md                      # Daftar platform lab Blue Team & status penggunaan
├── references/
│   └── README.md                      # Framework, OSINT tools, log guide, & bahan belajar
├── projects/
│   └── README.md                      # Rencana & dokumentasi project portfolio / home lab
├── templates/
│   ├── wu-materi-konsep.md            # Template write-up materi konsep
│   ├── wu-alert-investigation.md      # Template write-up investigasi alert/case SOC
│   └── project-readme.md              # Template dokumentasi project SOC
└── write-ups/
    ├── README.md                      # Indeks write-up & aturan penamaan file
    ├── fase-1-fondasi-triage/         # Materi & lab Fase 1 (Konsep SOC, SIEM, Log, Phishing)
    ├── fase-2-investigasi-ancaman/    # Materi & lab Fase 2 (Endpoint, PCAP, Web, Malware)
    ├── fase-3-detection-ir-hunting/   # Materi & lab Fase 3 (Sigma, CTI, IR, Hunting)
    └── case-investigations/           # Laporan investigasi alert/case (LetsDefend, BTLO, dll.)
```

---

## 🗺️ Roadmap Belajar (Ke Depannya)

1. **Fase 1 — Fondasi & Triage (SOC L1):** Konsep operasional SOC, hubungan analis & SIEM, dasar jaringan/protokol, Windows & Linux Event Logs, analisis email phishing, serta validasi *True Positive* vs *False Positive*.
2. **Fase 2 — Investigasi & Analisis Ancaman:** Analisis proses endpoint (Sysmon/EDR), pembacaan PCAP (Wireshark/Zeek), deteksi serangan web di access log, triage malware dasar, dan pemetaan MITRE ATT&CK.
3. **Fase 3 — Detection Engineering, Threat Hunting & IR:** Querying SIEM (SPL/KQL/Lucene), penulisan rule Sigma & YARA, Threat Intelligence (CTI), siklus Incident Response (NIST/PICERL), dan Threat Hunting.
4. **Fase 4 — Home Lab & Portfolio Projects:** Membangun Mini SOC Lab (Wazuh/Splunk + Sysmon), simulasi deteksi serangan, playbook investigasi phishing, dan studi kasus analisis PCAP.

---

## 🧪 Platform Lab & Referensi Utama

- **Platform Lab ([`platforms/README.md`](./platforms/README.md)):** LetsDefend *(Aktif)*, TryHackMe (SOC L1/L2), Blue Team Labs Online, CyberDefenders, Hack The Box (Sherlocks), KC7 Cyber.
- **Referensi & Tools ([`references/README.md`](./references/README.md)):** MITRE ATT&CK, NIST SP 800-61, VirusTotal, AbuseIPDB, URLScan, ANY.RUN, CyberChef, SigmaHQ, Ultimate Windows Security.
- **Portfolio Projects ([`projects/README.md`](./projects/README.md)):** Daftar rencana project praktik *hands-on* dan standar dokumentasinya.

---

## ✍️ Alur Dokumentasi Setiap Sesi Belajar

1. Salin template yang sesuai dari [`templates/`](./templates/).
2. Simpan write-up di folder fase terkait atau [`write-ups/case-investigations/`](./write-ups/case-investigations/) dengan format `YYYY-MM-DD-judul-platform.md`.
3. Perbarui tabel log & checklist di [`PROGRESS.md`](./PROGRESS.md) serta ringkasan di [`README.md`](./README.md).
4. Commit dan push ke GitHub secara berkala sebagai rekam jejak belajar dan portfolio.
