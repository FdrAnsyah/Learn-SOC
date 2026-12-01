# WU: SOC Types and Roles — LetsDefend
- **Penulis:** Ferdiansyah
- **Tanggal:** 2026-12-01
- **Sumber / Platform:** LetsDefend (SOC Fundamentals)
- **Fase & Kategori:** Fase 1: Fondasi & Triage — Konsep Operasional SOC
- **Verdict / Klasifikasi:** Materi Konsep (Selesai Baca)

## 1. Ringkasan
Modul ini membahas empat model operasional SOC (In-house, Virtual, Co-Managed, Command), tiga pilar utama (People, Process, Technology), serta pembagian peran tim SOC dari analis teknis hingga level manajemen. Poin utamanya: efektivitas SOC bergantung pada keselarasan SDM, SOP/standar kepatuhan, dan pemilihan teknologi yang sesuai kebutuhan serta anggaran organisasi.

## 2. Poin Kunci & Pemetaan Peran
- **Model SOC:**
  - *In-house:* Tim internal penuh, butuh anggaran berkelanjutan.
  - *Virtual:* Tim tersebar/remote tanpa fasilitas fisik permanen.
  - *Co-Managed:* Kolaborasi tim internal dengan MSSP eksternal (koordinasi peran sangat krusial).
  - *Command SOC:* Mengawasi beberapa SOC lebih kecil di wilayah/skala luas.
- **Tiga Pilar:**
  - *People:* Adaptif terhadap serangan baru dan rajin riset.
  - *Process:* Terstandarisasi dan selaras dengan framework/regulasi (seperti NIST, PCI, HIPAA).
  - *Technology:* Menyesuaikan tools (SIEM, SOAR, EDR, dll.) dengan kapasitas tim dan budget.
- **Roles:**
  - *SOC Analyst (L1–L3):* Klasifikasi alert, analisis akar masalah, rekomendasi remediasi.
  - *Incident Responder:* Deteksi ancaman dan penilaian awal insiden/pelanggaran.
  - *Threat Hunter:* Proaktif mencari ancaman/APT tersembunyi tanpa menunggu alert.
  - *Security Engineer:* Merawat infrastruktur SIEM/SOAR dan integrasi antar-tools.
  - *SOC Manager:* Budget, strategi, pengelolaan SDM, dan koordinasi operasional.

## 3. Catatan Analisis & Kaitan ke Praktik SOC
- Di level persiapan analis L1, fokus utama ada pada ketelitian membaca alert/log, memahami alur eskalasi, dan tidak mencampuradukkan tugas triage awal dengan perubahan infrastruktur yang menjadi ranah Security Engineer.
- Untuk model Co-Managed, kejelasan batas tanggung jawab (apa yang ditangani MSSP vs tim internal) mencegah *missed alert* atau tumpang tindih tindakan.

## 4. Rekomendasi / Tindakan Lanjutan
- **Langkah Berikutnya:** Mengerjakan kuis/latihan lanjutan di LetsDefend dan melanjutkan ke *SOC Analyst and Their Responsibilities* serta *SIEM and Analyst Relationship*.
- **Pertanyaan / Catatan:** Perlu memperjelas batasan praktis antara *SOC Analyst L2* dan *Incident Responder* pada alur eskalasi insiden.
