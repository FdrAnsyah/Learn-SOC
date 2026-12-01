# WU: <Alert / Case Name> — <Platform>
- **Penulis:** Ferdiansyah
- **Tanggal:** YYYY-MM-DD
- **Sumber / Platform:** <LetsDefend / BTLO / CyberDefenders / TryHackMe> (<Case / Alert ID>)
- **Fase & Kategori:** Fase <X>: <Nama Fase> — Investigasi Alert / Case
- **Severity / Tingkat Keparahan:** <Low / Medium / High / Critical>
- **Verdict / Klasifikasi:** <True Positive / False Positive / Benign True Positive>

## 1. Ringkasan Insiden / Alert
<Jelaskan pemicu alert (siapa, apa, kapan, di host/IP mana) dan ringkasan hasil investigasi.>

## 2. Detail Alert & Artefak (IOC)
| Tipe Artefak | Nilai (Defanged) | Konteks / Reputasi |
| :--- | :--- | :--- |
| Source IP | `x.x.x[.]x` | <Internal / External / Malicious (AbuseIPDB, VT)> |
| Destination IP / Host | `hostname / x.x.x[.]x` | <Target aset> |
| Domain / URL | `hxxps://example[.]com` | <Hasil cek URLScan / VT> |
| File Hash (SHA256) | `<hash>` | <Hasil cek VirusTotal / MalwareBazaar> |
| User / Process | `<username / process.exe>` | <Parent process / command line> |

## 3. Kronologi & Langkah Analisis
1. **Validasi Awal:** <Cek log SIEM, endpoint, atau email header.>
2. **Analisis Endpoint / Network:** <Temuan dari process tree, network connection, payload, atau PCAP.>
3. **Korelasi & Enrich IOC:** <Verifikasi reputasi IP/hash/domain menggunakan tools OSINT.>
4. **Pemetaan MITRE ATT&CK:** <Contoh: `T1566.001 - Spearphishing Attachment`, `T1059.001 - PowerShell`.>

## 4. Keputusan & Tindakan (Response)
- **Verdict:** <True Positive / False Positive> karena <alasan berbasis bukti log>.
- **Containment / Eskalasi:** <Isolasi host, blokir IP/domain, reset kredensial, atau eskalasi ke Tier 2 / IR.>

## 5. Lessons Learned & Rekomendasi
- <Apa yang bisa ditingkatkan pada rule deteksi atau playbook?>
- **Langkah Berikutnya:** <Topik/case serupa yang perlu dilatih lagi.>
