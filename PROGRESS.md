# 📈 Progress Belajar SOC — Ferdiansyah

Halaman ini mencatat seluruh progres belajar, daftar topik per fase, serta rencana materi/lab/project yang akan dipelajari ke depannya.

---

## 1. Log Aktivitas & Write-Up

| Tanggal | Fase | Platform / Sumber | Judul Materi / Case | Klasifikasi / Status | Write-Up |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-12-01 | Fase 1 | LetsDefend (SOC Fundamentals) | SOC Types and Roles | Materi Konsep (Selesai Baca) | [WU: SOC Types and Roles](./write-ups/fase-1-fondasi-triage/2026-12-01-soc-types-and-roles-letsdefend.md) |

---

## 2. Roadmap & Checklist Belajar (Ke Depannya Mau Belajar Apa)

### 🟦 Fase 1: Fondasi & Triage (SOC Analyst L1 Core)
Fokus: Memahami cara kerja SOC, dasar jaringan, log OS, email phishing, dan alur triage alert.

- [x] **Konsep Operasional SOC:** SOC Types and Roles (*LetsDefend*)
- [ ] **Konsep Operasional SOC:** SOC Analyst and Their Responsibilities (*LetsDefend*)
- [ ] **SIEM & Log Fundamentals:** SIEM and Analyst Relationship (*LetsDefend*)
- [ ] **Networking Dasar untuk SOC:** OSI/TCP-IP, Port & Protokol umum, HTTP/DNS/SMB
- [ ] **Windows & Linux Fundamentals:** Windows Event ID penting (4624, 4625, 4688, dll.), Linux auth/syslog
- [ ] **Phishing & Email Analysis:** Header analysis (SPF, DKIM, DMARC), attachment & URL triage
- [ ] **Dasar Alert Triage:** Membedakan True Positive vs False Positive & dokumentasi eskalasi

### 🟨 Fase 2: Investigasi & Analisis Ancaman (L1 → L2)
Fokus: Investigasi endpoint, traffic jaringan, serangan web, dan pemetaan teknik serangan.

- [ ] **Endpoint Investigation:** Process tree, Sysmon Event IDs, LOLBins, Persistence mechanisms
- [ ] **Network Traffic Analysis:** Membaca PCAP di Wireshark & Zeek, deteksi C2 & exfiltration
- [ ] **Web Attack Analysis:** SQL Injection, XSS, LFI/RFI, Command Injection, Brute Force di access log
- [ ] **Malware Analysis Dasar:** Static triage (hash, strings, PE header) & dynamic sandbox (Any.Run)
- [ ] **Framework Pemetaan:** MITRE ATT&CK & Cyber Kill Chain

### 🟧 Fase 3: Detection Engineering, Threat Hunting & Incident Response
Fokus: Membuat rule deteksi, query hunting, dan menjalankan siklus respons insiden.

- [ ] **SIEM Querying:** KQL / SPL / Lucene dasar untuk korelasi log
- [ ] **Detection Rules:** Menulis dan membaca Sigma Rules & YARA Rules dasar
- [ ] **Threat Intelligence (CTI):** IOC enrichment, TIP (MISP / OpenCTI), pivot indikator
- [ ] **Incident Response:** Siklus PICERL / NIST SP 800-61, containment & eradication playbook
- [ ] **Threat Hunting:** Menyusun hipotesis hunting dari TTP MITRE ATT&CK

### 🟪 Fase 4: Home Lab & Portfolio Projects
Fokus: Membangun environment nyata untuk simulasi serangan dan pembuktian deteksi.

- [ ] **Project 1:** Home Lab Mini SOC (Wazuh/Splunk + Windows Endpoint + Sysmon)
- [ ] **Project 2:** Phishing Analysis & Email Investigation Playbook
- [ ] **Project 3:** Kumpulan Custom Sigma Rules + Simulasi Deteksi
- [ ] **Project 4:** Case Study PCAP & Incident Response Report lengkap

---

## 3. Antrean Belajar Terdekat (Next Up)
1. Menyelesaikan kuis/latihan modul *SOC Types and Roles* di LetsDefend.
2. Mempelajari modul **SOC Analyst and Their Responsibilities** (LetsDefend).
3. Mempelajari modul **SIEM and Analyst Relationship** (LetsDefend).
4. Memperjelas batasan praktis antara **SOC Analyst L2** dan **Incident Responder** dalam alur eskalasi insiden.
