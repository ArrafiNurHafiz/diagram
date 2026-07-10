# Diagram Alur Sistem SIMBANK-S

## 1. Diagram Flowchart Sistem (Mermaid)

```mermaid
flowchart TD
    %% ── AKTOR ──
    SISWA([👤 Siswa])
    GURU([👨‍🏫 Guru])
    PLATFORM([💻 SIMBANK-S Platform])
    AI([🤖 AI Engine])

    %% ── FASE 1: PRA-KELAS (Flipped Classroom) ──
    subgraph Fase1 [Fase 1: Pra-Kelas ⏮️]
        A1[Login Siswa]
        A2[Akses Pusat Kompetensi]
        A3[Belajar Materi Akad]
        A4[Kerjakan Quiz Level]
    end

    %% ── FASE 2: SIMULASI ──
    subgraph Fase2 [Fase 2: Simulasi Di Kelas 🎮]
        B1[Pilih Skenario]
        B2[Mulai Chat Simulasi]
        B3[AI Nasabah Merespons]
        B4[Siswa: Sambut & Verifikasi]
        B5[AI Supervisor: Umpan Balik]
        B6[Siswa: Input Data & Pilih Akad]
        B7[Akhiri Simulasi]
        B8[Evaluasi Otomatis]
    end

    %% ── FASE 3: PASCA-KELAS ──
    subgraph Fase3 [Fase 3: Pasca-Kelas 🔄]
        C1[Lihat Riwayat & Skor]
        C2[Ulang Quiz Level]
        C3[Progress Radar Kompetensi]
        C4[Dapat Sertifikat]
    end

    %% ── ADMIN / GURU ──
    subgraph GuruPanel [Panel Guru 📊]
        D1[Monitoring Real-time]
        D2[Intervensi via Chat Admin]
        D3[Lihat Laporan Siswa]
        D4[Kelola Data & Setting]
    end

    %% ── SKEMA AI ──
    subgraph AIEngine [Mesin AI 🤖]
        E1[AI Nasabah\n6 Karakter]
        E2[AI Supervisor\nPemandu Proses]
        E3[AI Evaluator\n3 Dimensi Skor]
    end

    %% ── HUBUNGAN ──
    SISWA -->|Login| A1
    A1 --> A2 --> A3 --> A4
    A4 --> B1
    
    B1 -->|Pilih: UMKM/Haji/KPR/Fraud| B2
    B2 <-->|Chat Real-time| E1
    B3 --> B4
    B4 <--> E2
    E2 -->|Arahan| B5
    B5 --> B6
    B6 --> B7
    B7 --> B8
    B8 <-->|Skor| E3
    
    B8 --> C1
    C1 --> C2
    C2 --> C3
    C3 --> C4
    
    GURU -->|Login Admin| D1
    D1 -.->|BroadcastChannel| B2
    D1 -.->|BroadcastChannel| B7
    D2 -.->|Pesan Admin| B2
    D3 --> C1
    D4 -->|Kelola| A2

    %% ── STYLING ──
    classDef student fill:#e1f5fe,stroke:#0288d1,color:#01579b
    classDef teacher fill:#fff3e0,stroke:#f57c00,color:#e65100
    classDef platform fill:#e8f5e9,stroke:#388e3c,color:#1b5e20
    classDef ai fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
    classDef phase fill:#fafafa,stroke:#bdbdbd,color:#616161

    class SISWA student
    class GURU teacher
    class PLATFORM platform
    class AI,AIEngine ai
    class A1,A2,A3,A4,B1,B2,B3,B4,B5,B6,B7,B8,C1,C2,C3,C4 platform
    class D1,D2,D3,D4 teacher
    class E1,E2,E3 ai
    class Fase1,Fase2,Fase3 phase
    class GuruPanel phase
```

## 2. Diagram Hubungan Komponen Utama

```mermaid
graph LR
    %% ── 3 KOMPONEN UTAMA ──
    S[Siswa]
    P[SIMBANK-S<br/>Platform + AI]
    G[Guru]

    %% ── INTERAKSI SISWA ↔ PLATFORM ──
    S -->|"1. Login & Pilih Skenario"| P
    S -->|"2. Chat dengan AI Nasabah"| P
    S -->|"3. Verifikasi Data & Pilih Akad"| P
    P -->|"4. AI Supervisor: Arahan Real-time"| S
    P -->|"5. Skor & Umpan Balik"| S
    P -->|"6. Sertifikat & Badge"| S

    %% ── INTERAKSI GURU ↔ PLATFORM ──
    P -->|"Laporan & Statistik"| G
    G -->|"Monitoring Siswa"| P
    G -->|"Atur Konten & Setting"| P

    %% ── INTERAKSI GURU ↔ SISWA (via Platform) ──
    G -.->|"BroadcastChannel<br/>Intervensi Admin"| S

    %% ── STYLING ──
    classDef student fill:#e1f5fe,stroke:#0288d1
    classDef platform fill:#e8f5e9,stroke:#388e3c
    classDef teacher fill:#fff3e0,stroke:#f57c00

    class S student
    class P platform
    class G teacher
```

## 3. Diagram Alur Pembelajaran per Siklus (Kolb + SIMBANK-S)

```mermaid
flowchart LR
    subgraph CE[Concrete Experience 🎯]
        CE1[Simulasi Transaksi\nChat dengan AI Nasabah]
    end
    
    subgraph RO[Reflective Observation 🔍]
        RO1[AI Supervisor\nUmpan Balik Real-time]
        RO2[Review Keputusan & Skor]
    end
    
    subgraph AC[Abstract Conceptualization 📚]
        AC1[Quiz Level\nMateri Akad Syariah]
        AC2[Pembahasan Teori & Regulasi]
    end
    
    subgraph AE[Active Experimentation 🚀]
        AE1[Ulang Simulasi\nSkenario Berbeda]
        AE2[Tingkat Kesulitan Lebih Tinggi]
    end

    CE --> RO
    RO --> AC
    AC --> AE
    AE -.->|Siklus Berulang| CE

    classDef ce fill:#e3f2fd,stroke:#1565c0
    classDef ro fill:#fce4ec,stroke:#c62828
    classDef ac fill:#f3e5f5,stroke:#6a1b9a
    classDef ae fill:#e8f5e9,stroke:#2e7d32
    
    class CE,CE1 ce
    class RO,RO1,RO2 ro
    class AC,AC1,AC2 ac
    class AE,AE1,AE2 ae
```

---

## 4. Prompt untuk Pembuatan Diagram (jika ingin generate ulang)

Jika ingin membuat diagram menggunakan tools AI image generator (seperti Midjourney, DALL-E, atau lainnya), gunakan prompt berikut:

### Prompt Bahasa Inggris:

```
Create a system architecture diagram for SIMBANK-S, an AI-powered Islamic banking virtual laboratory. The diagram should show three main components connected by arrows:

1. STUDENT (user icon): Logs in → Chooses scenario (UMKM/Haji/KPR/Fraud) → Chats with AI customer → Verifies identity documents → Selects sharia contract → Gets evaluation score → Views progress dashboard.

2. SIMBANK-S PLATFORM (server icon): AI Customer Service personas (6 characters), AI Supervisor (real-time guidance), AI Evaluator (3 dimensions: Communication 30%, Sharia Compliance 40%, Accuracy 30%), Pusat Kompetensi (8 skills, 5 levels), Competency Radar, BroadcastChannel.

3. TEACHER (instructor icon): Real-time student monitoring via BroadcastChannel, Admin intervention messages, Student reports & statistics, Content management.

Use clean modern colors: blue for student, green for platform, orange for teacher. Show the learning flow: Pre-Class (Flipped Classroom) → In-Class (Simulation) → Post-Class (Reflection). Include the Kolb learning cycle (Concrete Experience → Reflective Observation → Abstract Conceptualization → Active Experimentation).

Style: Clean, professional, suitable for an academic proposal. Use flowchart/organizational diagram style with clear directional arrows.
```

### Prompt Bahasa Indonesia:

```
Buat diagram arsitektur sistem untuk SIMBANK-S, laboratorium virtual perbankan syariah berbasis AI. Diagram harus menunjukkan tiga komponen utama yang terhubung dengan panah:

1. SISWA (ikon pengguna): Login → Pilih skenario (UMKM/Haji/KPR/Fraud) → Chat dengan AI nasabah → Verifikasi dokumen identitas → Pilih akad syariah → Dapat skor evaluasi → Lihat dashboard progres.

2. PLATFORM SIMBANK-S (ikon server): AI Nasabah (6 karakter), AI Supervisor (panduan real-time), AI Evaluator (3 dimensi: Komunikasi 30%, Kepatuhan Syariah 40%, Ketelitian 30%), Pusat Kompetensi (8 skill, 5 level), Radar Kompetensi, BroadcastChannel.

3. GURU (ikon instruktur): Monitoring siswa real-time via BroadcastChannel, Pesan intervensi Admin, Laporan & statistik siswa, Manajemen konten.

Gunakan warna modern bersih: biru untuk siswa, hijau untuk platform, oranye untuk guru. Tunjukkan alur pembelajaran: Pra-Kelas (Flipped Classroom) → Di Kelas (Simulasi) → Pasca-Kelas (Refleksi). Sertakan siklus belajar Kolb (Pengalaman Konkret → Observasi Reflektif → Konseptualisasi Abstrak → Eksperimen Aktif).

Gaya: Bersih, profesional, cocok untuk proposal akademik. Gunakan gaya flowchart/diagram organisasi dengan panah arah yang jelas.
```

---

## Cara Menggunakan Diagram Mermaid

1. **GitHub/GitLab**: Paste kode Mermaid langsung di file `.md` — akan render otomatis
2. **VS Code**: Install ekstensi "Markdown Preview Mermaid Support"
3. **Online**: Buka https://mermaid.live/edit — paste kode di atas, export sebagai SVG/PNG
4. **Obsidian/Notion**: Support Mermaid native

File ini disimpan di `proposal/DIAGRAM_ALUR_SIMBANK_S.md`.
