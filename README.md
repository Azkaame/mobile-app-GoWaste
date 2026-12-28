# 🌱 GoWaste

> Aplikasi mobile pengelolaan sampah organik berbasis biokonversi **Maggot Black Soldier Fly (BSF)**.

![Expo](https://img.shields.io/badge/Expo-54-000020?logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-0.81-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Pytest](https://img.shields.io/badge/Tested_with-pytest-0A9EDC?logo=pytest&logoColor=white)

## 📱 Overview

GoWaste menghubungkan **masyarakat** yang ingin menyetorkan sampah organik dengan **pembudidaya maggot BSF** di Kota Malang. Masyarakat mengajukan setoran sampah beserta lokasi penjemputan, lalu pembudidaya menerima, menolak, atau menyelesaikan pengajuan tersebut. Aplikasi juga menyediakan artikel edukasi tentang sampah organik, bank sampah, dan maggot BSF.

Proyek ini dikembangkan sebagai proyek skripsi S1 Teknik Informatika, Universitas Negeri Malang.

## 📸 Application Preview

<img width="811" height="756" alt="GoWaste preview" src="https://github.com/user-attachments/assets/6d94c7d7-c3c9-410b-ade2-9c8bcb566a9f" />

## ✨ Features

**Masyarakat (penyetor sampah)**
- Registrasi & login dengan pilihan peran
- Dashboard statistik setoran (total, menunggu, selesai, kg tersetor)
- Pengajuan setoran: jenis sampah, berat, dan lokasi penjemputan
- Upload bukti transaksi
- Riwayat dan status transaksi
- Artikel edukasi

**Pembudidaya maggot BSF**
- Dashboard statistik pengajuan
- Daftar pengajuan masuk dari masyarakat
- Terima / tolak pengajuan dan tandai selesai
- Lihat lokasi penyetor

**Kategori sampah:** Sisa Makanan · Sayur & Buah · Organik Lainnya

## 🛠️ Tech Stack

| Layer | Teknologi |
|---|---|
| Mobile app | Expo (React Native), Expo Router, TypeScript, Axios |
| Backend API | FastAPI (Python), Motor (async MongoDB driver) |
| Database | MongoDB |
| Auth | Token bearer (email & password) |
| Testing | pytest, httpx |
| Desain UI | Figma |

## 🏗️ Project Structure

```text
mobile-app-GoWaste/
├── backend/
│   ├── server.py              # FastAPI app & seluruh endpoint /api
│   ├── requirements.txt
│   ├── tests/
│   │   └── test_concurrent_transactions.py
│   └── uploads/               # seed data artikel & user
├── frontend/
│   ├── app/                   # halaman (Expo Router)
│   │   ├── (auth)/            # login, register
│   │   ├── (tabs)/            # beranda, artikel, riwayat, profil
│   │   ├── article/[id].tsx
│   │   ├── transaction/       # buat & detail transaksi
│   │   └── pilih-lokasi.tsx
│   └── src/
│       ├── components/        # Button, Card, Input, StatusBadge, ...
│       ├── contexts/          # AuthContext
│       ├── services/api.ts    # klien Axios
│       └── types/
└── docs/
    └── PRD.md                 # dokumen kebutuhan produk
```

## 🔌 API Endpoints

Semua endpoint berada di bawah prefix `/api`.

| Method | Endpoint | Keterangan |
|---|---|---|
| POST | `/auth/register` | Registrasi user |
| POST | `/auth/login` | Login |
| POST | `/auth/logout` | Logout |
| GET / PUT | `/users/profile` | Lihat / ubah profil |
| PUT | `/users/location` | Simpan lokasi user |
| PUT | `/users/profile-image` | Ubah foto profil |
| GET | `/articles` | Daftar artikel |
| GET | `/articles/{id}` | Detail artikel |
| POST | `/transactions` | Buat pengajuan setoran |
| GET | `/transactions` | Riwayat transaksi user |
| GET | `/transactions/pending` | Pengajuan menunggu (pembudidaya) |
| GET | `/transactions/breeder` | Transaksi milik pembudidaya |
| GET | `/transactions/{id}` | Detail transaksi |
| PUT | `/transactions/{id}/status` | Terima / tolak / selesaikan |
| GET | `/stats/user` | Statistik dashboard |
| GET | `/health` | Health check |

## 🚀 Installation

### 1. Clone repository

```bash
git clone https://github.com/Azkaame/mobile-app-GoWaste.git
cd mobile-app-GoWaste
```

### 2. Backend

```bash
cd backend
pip install -r requirements.txt
```

Buat file `backend/.env`:

```env
MONGO_URL=your_mongodb_connection_string
DB_NAME=gowaste
# Opsional: mengaktifkan POST /api/seed/articles (kirim header X-Seed-Token)
# SEED_TOKEN=isi_token_acak
```

Jalankan server:

```bash
uvicorn server:app --reload --port 8001
```

### 3. Frontend

Buka terminal baru:

```bash
cd frontend
npm install
```

Buat file `frontend/.env`:

```env
EXPO_PUBLIC_BACKEND_URL=http://<IP-komputer-anda>:8001
```

Lalu jalankan:

```bash
npx expo start
```

## 🧪 Testing

Pengujian API ditulis dengan **pytest + httpx** dan berfokus pada penanganan transaksi bersamaan (*concurrent transactions*):

| Test | Skenario |
|---|---|
| `test_concurrent_transaction_acceptance` | Dua pembudidaya menerima pengajuan yang sama secara bersamaan: hanya satu yang boleh berhasil |
| `test_breeder_cannot_modify_others_transaction` | Pembudidaya lain tidak bisa menolak atau menyelesaikan transaksi yang sudah diterima pembudidaya lain |
| `test_owner_breeder_can_complete_transaction` | Pembudidaya yang menerima transaksi dapat menyelesaikannya |

Jalankan backend di port 8001, lalu:

```bash
cd backend
pytest tests/ -v
```

Demo pengujian:

https://github.com/user-attachments/assets/174c5c5c-4468-457b-bab6-07338d08a01e

## 👨‍💻 Author

**Mohamad Fawaid Aska**
S1 Teknik Informatika, Universitas Negeri Malang

[![GitHub](https://img.shields.io/badge/GitHub-Azkaame-181717?logo=github)](https://github.com/Azkaame)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mohamad_Fawaid_Aska-0A66C2?logo=linkedin)](https://www.linkedin.com/in/mohamad-fawaid-aska-46a504272/)
