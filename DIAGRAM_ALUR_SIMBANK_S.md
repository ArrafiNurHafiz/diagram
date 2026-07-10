# Diagram Alur Sistem SIMBANK-S (Versi Sederhana)

## Diagram 1: Alur Pembelajaran 3 Fase

```mermaid
flowchart LR
    PRA[📖 Fase Pra-Kelas\nBelajar Mandiri] --> KELAS[🎮 Fase Di Kelas\nSimulasi + AI] --> PASCA[📊 Fase Pasca-Kelas\nRefleksi & Sertifikat]
```

---

## Diagram 2: Alur Detail SIMBANK-S

```mermaid
flowchart TB
    SISWA((👤 Siswa))
    GURU((👨‍🏫 Guru))
    
    SISWA -->|Login| LOGIN
    LOGIN --> DASHBOARD
    
    subgraph PraKelas [Fase Pra-Kelas]
        KOMPETENSI[Pusat Kompetensi\nBelajar Akad & Quiz]
    end
    
    DASHBOARD --> KOMPETENSI
    DASHBOARD --> SIMULASI
    
    subgraph Kelas [Fase Di Kelas]
        CHAT[Chat dengan AI Nasabah\n6 Karakter]
        VERIFIKASI[Verifikasi Data & Pilih Akad]
        SUPERVISOR[AI Supervisor\nUmpan Balik Real-time]
        EVALUASI[Evaluasi 3 Dimensi\nKomunikasi | Kepatuhan | Ketelitian]
        
        CHAT --> VERIFIKASI
        VERIFIKASI <--> SUPERVISOR
        VERIFIKASI --> EVALUASI
    end
    
    SIMULASI --> CHAT
    
    subgraph PascaKelas [Fase Pasca-Kelas]
        RIWAYAT[Riwayat Skor & Rapor]
        SERTIFIKAT[Sertifikat & Badge]
        RADAR[Radar Kompetensi]
    end
    
    EVALUASI --> RIWAYAT
    RIWAYAT --> RADAR
    RADAR --> SERTIFIKAT
    
    SISWA -.-> KOMPETENSI
    SISWA -.-> RIWAYAT
    
    subgraph PanelGuru [Panel Guru]
        MONITOR[Monitoring Real-time\nvia BroadcastChannel]
        INTERVENSI[Intervensi Pesan Admin]
        LAPORAN[Lihat Laporan & Statistik]
    end
    
    GURU --> MONITOR
    GURU --> LAPORAN
    GURU --> INTERVENSI
    MONITOR -.-> KELAS
    INTERVENSI -.-> CHAT
    LAPORAN -.-> RIWAYAT
```

---

## Diagram 3: Tiga Komponen Utama (Paling Sederhana)

```mermaid
graph TD
    subgraph TigaKomponen [Hubungan Tiga Komponen Utama]
        A[👤 SISWA\n– Chat dengan AI\n– Verifikasi data\n– Pilih akad syariah\n– Dapat skor & sertifikat]
        B[💻 SIMBANK-S + AI\n– 6 karakter AI Nasabah\n– AI Supervisor\n– AI Evaluator\n– Pusat Kompetensi\n– Radar & Riwayat]
        C[👨‍🏫 GURU\n– Monitoring real-time\n– Intervensi Admin\n– Lihat laporan\n– Atur konten]
        
        A <-->|Interaksi langsung| B
        B <-->|Laporan & kontrol| C
        A -.->|via BroadcastChannel| C
    end
```

---

> **Cara export ke gambar:**
> 1. Buka https://mermaid.live
> 2. Paste kode diagram yang diinginkan
> 3. Klik "Download as SVG" atau "Download as PNG"
> 4. Masukkan ke dokumen Word
