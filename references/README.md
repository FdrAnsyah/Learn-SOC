# 📚 Referensi Belajar & Cheatsheet SOC

Kumpulan dokumentasi resmi, framework, tools investigasi (OSINT), dan sumber belajar Blue Team / SOC Analyst.

---

## 1. Framework & Standar Industri
- **MITRE ATT&CK:** Matriks taktik dan teknik serangan adversary — [attack.mitre.org](https://attack.mitre.org)
- **MITRE D3FEND:** Matriks teknik pertahanan & countermeasure — [d3fend.mitre.org](https://d3fend.mitre.org)
- **NIST SP 800-61:** Panduan Incident Handling / Incident Response Lifecycle — [csrc.nist.gov](https://csrc.nist.gov)
- **NIST Cybersecurity Framework (CSF):** Standar manajemen risiko keamanan siber — [nist.gov/cyberframework](https://www.nist.gov/cyberframework)
- **Cyber Kill Chain (Lockheed Martin):** Tahapan serangan siber dari *Reconnaissance* hingga *Actions on Objectives*.
- **OWASP Top 10:** Daftar risiko keamanan aplikasi web paling umum — [owasp.org](https://owasp.org)

---

## 2. Tools Investigasi & Threat Intelligence (OSINT)

| Kategori | Tool | Kegunaan di SOC |
| :--- | :--- | :--- |
| **File & Hash Reputation** | [VirusTotal](https://www.virustotal.com) / [MalwareBazaar](https://bazaar.abuse.ch) | Cek reputasi hash file, domain, IP, dan perilaku malware |
| **IP & Abuse Check** | [AbuseIPDB](https://www.abuseipdb.com) / [Cisco Talos](https://talosintelligence.com) | Cek reputasi IP sumber serangan (brute force, scanner, C2) |
| **URL & Phishing Sandbox** | [URLScan.io](https://urlscan.io) / [Browserling](https://www.browserling.com) | Mengamati halaman phishing dengan aman tanpa membuka langsung |
| **Malware Sandbox** | [ANY.RUN](https://app.any.run) / [Hybrid Analysis](https://www.hybrid-analysis.com) | Analisis perilaku malware dinamis (network, registry, process) |
| **Exposure / Asset Search** | [Shodan](https://www.shodan.io) / [Censys](https://search.censys.io) | Cek port terbuka, banner service, dan infrastruktur C2 |
| **Decoding & Parsing** | [CyberChef](https://gchq.github.io/CyberChef/) | Decode Base64/Hex/PowerShell encoded commands & defang IOC |
| **Email Header Analysis** | [MXToolbox](https://mxtoolbox.com/EmailHeaders.aspx) | Validasi SPF, DKIM, DMARC, dan jalur hop SMTP |

---

## 3. Referensi Log, Sistem Operasi & Detection Rules
- **Windows Event IDs:** [Ultimate Windows Security — Windows Security Log Encyclopedia](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/)
- **Sysmon Documentation:** [Microsoft Sysinternals Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) & [SwiftOnSecurity Sysmon Config](https://github.com/SwiftOnSecurity/sysmon-config)
- **LOLBAS (Living Off The Land Binaries):** [lolbas-project.github.io](https://lolbas-project.github.io) (Windows native binaries yang sering disalahgunakan)
- **GTFOBins:** [gtfobins.github.io](https://gtfobins.github.io) (Unix binaries untuk privilege escalation / abuse)
- **SigmaHQ Rules:** [github.com/SigmaHQ/sigma](https://github.com/SigmaHQ/sigma) (Standar open-source rule deteksi log SIEM)
- **The DFIR Report:** [thedfirreport.com](https://thedfirreport.com) (Studi kasus intrusi nyata dari akses awal hingga ransomware)

---

## 4. Channel & Bacaan Rekomendasi
- **13Cubed** (YouTube) — DFIR, Windows Forensics, Memory & Registry Analysis.
- **John Hammond** (YouTube) — Malware analysis, CTF, dan Blue Team walkthrough.
- **Simply Cyber / Gerald Auger** (YouTube) — Karier SOC Analyst, berita ancaman harian, dan praktik GRC/SOC.
- **SANS Cheat Sheets** — [sans.org/posters](https://www.sans.org/posters/) (Windows Forensics, DFIR, TCP/IP, Hunt Evil).

---

## 5. Catatan / Cheatsheet Pribadi
Cheatsheet ringkas pribadi akan ditambahkan di folder ini (misalnya catatan Event ID penting, port umum, atau command triage Linux/Windows).
