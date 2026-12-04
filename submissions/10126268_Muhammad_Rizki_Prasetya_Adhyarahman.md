# Submission n8n Study Jam - GDGoC Universitas Widyatama

## 👤 Informasi Peserta
- **Nama Lengkap**: Muhammad Rizki Prasetya Adhyarahman
- **NIM**: 10126268
- **Program Studi**: Teknik Informatika
- **Username GitHub**: [@mykito09](https://github.com/mykito09)
- **URL Repositori Tugas**: [https://github.com/mykito09/GDGoC-n8n-StudyJam](https://github.com/mykito09/GDGoC-n8n-StudyJam)

---

## 📊 Matriks Progres Tugas (P1 - P5)

| Pertemuan | Topik Tugas | Tautan File Workflow (.json) | Bukti Eksekusi (Screenshot) | Status |
| :---: | :--- | :---: | :---: | :---: |
| **P1** | Pengenalan n8n & Workflow Automation Dasar | [P1_MuhammadRizkiPrasetyaAdhyarahman.json](https://github.com/mykito09/GDGoC-n8n-StudyJam/blob/main/P1_MuhammadRizkiPrasetyaAdhyarahman.json) | [P1_MuhammadRizkiPrasetyaAdhyarahman.png](https://github.com/mykito09/GDGoC-n8n-StudyJam/blob/main/P1_MuhammadRizkiPrasetyaAdhyarahman.png) | Selesai |
| **P2** | Webhook Triggers & Data Transformation | [P2_MuhammadRizkiPrasetyaAdhyarahman.json](https://github.com/mykito09/GDGoC-n8n-StudyJam/blob/main/P2_MuhammadRizkiPrasetyaAdhyarahman.json) | [P2_MuhammadRizkiPrasetyaAdhyarahman_CanvasWorkflow.png](https://github.com/mykito09/GDGoC-n8n-StudyJam/blob/main/P2_MuhammadRizkiPrasetyaAdhyarahman_CanvasWorkflow.png) | Selesai |
| **P3** | Advanced API Integration & Error Handling | [P3_MuhammadRizkiPrasetyaAdhyarahman.json](https://github.com/mykito09/GDGoC-n8n-StudyJam/blob/main/P3_MuhammadRizkiPrasetyaAdhyarahman.json) | [P3_MuhammadRizkiPrasetyaAdhyarahman_Workflow.png](https://github.com/mykito09/GDGoC-n8n-StudyJam/blob/main/P3_MuhammadRizkiPrasetyaAdhyarahman_Workflow.png) | Selesai |
| **P4** | AI Agent & LLM Chain Automation di n8n | [P4_10126268_MuhammadRizkiPrasetyaAdhyarahman.json](https://github.com/mykito09/GDGoC-n8n-StudyJam/blob/main/P4_10126268_MuhammadRizkiPrasetyaAdhyarahman.json) | [P4_10126268_MuhammadRizkiPrasetyaAdhyarahman_Workflow.png](https://github.com/mykito09/GDGoC-n8n-StudyJam/blob/main/P4_10126268_MuhammadRizkiPrasetyaAdhyarahman_Workflow.png) | Selesai |
| **P5** | Capstone Final Project: Smart Autonomous AI | - | - | Selesai |

---

## 💡 Ringkasan & Solusi Otomasi (Workflow Highlights)

Tujuan Workflow: Mengotomatiskan balasan komentar publik dan layanan Customer Service (CS) via DM Slack untuk kedai kopi Kopi Ruang Temu, lengkap dengan klasifikasi sentimen, pemberian voucher, penghapusan spam, pencatatan tiket keluhan, pengecekan menu/pesanan/reservasi ke Google Sheets, serta penyaringan pesan bot agar tidak memicu loop.

Node Kunci yang Digunakan: Input User (Slack Trigger), If, Get Info User, Formater Input, Switch, AI Agent & AI Agent1 (Google Gemini + Memory + Google Sheets Tools + Structured Output Parser), Switch2, Kode Voucher, Klarifikasi Negatif, Append row in sheet, Delete Chat, Output Komentar, dan Output CS.

Logika Alur Kerja: Pesan masuk di Slack difilter lewat If, diambil profilnya (Get Info User & Formater Input), lalu dipisah oleh Switch ke jalur DM CS (AI Agent1 → Output CS) atau channel komentar (AI Agent → Switch2 untuk memproses balasan POSITIF + voucher TEMU-xxx, NETRAL, NEGATIF + tiket/DM/voucher MAAF-xxx, atau hapus SPAM via Delete Chat).

---

## 🌟 Refleksi & Kesan Belajar
Untuk Patch-4, masihmenemukan kesulitan mengenai n8n.
Karena terhalang oleh UTS.
