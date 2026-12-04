# SIGAP — Sistem Informasi Pengaduan Gangguan Lalu Lintas

**Video Demo Aplikasi:** [Tonton Demo SIGAP di YouTube](https://www.youtube.com/watch?v=YOUR_VIDEO_ID) *(sesuaikan dengan tautan YouTube Anda)*

**SIGAP** adalah platform pelaporan dan penanganan gangguan lalu lintas untuk wilayah Kabupaten Lamongan. Aplikasi ini menghubungkan masyarakat (*Citizen*) dengan petugas verifikasi (*Verifier*), petugas lapangan (*Officer*), dan administrator (*Admin*) dalam satu alur kerja yang terstruktur, transparan, serta didukung analisis AI multimodal.

---

## Tech Stack

### Backend
- **Framework:** FastAPI (REST API `/api/v1/`)
- **Database:** MySQL
- **ORM & Migration:** SQLAlchemy 2.0 & Alembic
- **Validasi:** Pydantic v2
- **Autentikasi & Keamanan:** JWT (`python-jose`) + `bcrypt` (RBAC: `CITIZEN`, `VERIFIER`, `OFFICER`, `ADMIN`)
- **Integrasi AI:** Google Gemini API (`google-genai`) untuk analisis laporan dan foto bukti
- **Testing:** `pytest`

### Frontend
- **Framework:** React 19 + Vite
- **Styling:** Tailwind CSS v4 (`@tailwindcss/vite`)
- **Routing:** React Router v7
- **HTTP Client:** Axios
- **Peta Interaktif:** Leaflet + React-Leaflet
- **Ikon:** `lucide-react`

---

## Cara Penggunaan Aplikasi SIGAP

### 1. Menjalankan Backend
1. Masuk ke direktori `backend`, lalu buat dan aktifkan *virtual environment*:
   ```bash
   cd backend
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # Linux/macOS:
   source .venv/bin/activate
   ```
2. Pasang seluruh dependensi:
   ```bash
   pip install -r requirements.txt
   ```
3. Salin `.env.example` menjadi `.env`, kemudian sesuaikan konfigurasi database MySQL dan *API key*:
   ```bash
   cp .env.example .env
   ```
4. Jalankan migrasi database dan *seed* data awal:
   ```bash
   alembic upgrade head
   python scripts/seed_categories.py
   python scripts/seed_staff_accounts.py
   ```
   > **Catatan:** `seed_staff_accounts.py` hanya ditujukan untuk kebutuhan pengujian lokal atau *staging* (membuat akun bawaan `verifier1@sigap.test`, `officer1@sigap.test`, `officer2@sigap.test`, dan `admin1@sigap.test`). Jangan jalankan skrip ini pada lingkungan produksi.
5. Jalankan server backend:
   ```bash
   uvicorn app.main:app --reload
   ```
   Server backend akan berjalan di `http://localhost:8000` dengan dokumentasi API di `http://localhost:8000/docs`.

### 2. Menjalankan Frontend
1. Buka terminal baru, masuk ke direktori `frontend`, lalu pasang dependensi:
   ```bash
   cd frontend
   npm install
   ```
2. Pastikan berkas `.env` di dalam folder `frontend/` mengarah ke alamat API backend:
   ```env
   VITE_API_BASE_URL=http://localhost:8000/api/v1
   ```
3. Jalankan server *development*:
   ```bash
   npm run dev
   ```
   Aplikasi dapat diakses melalui peramban di `http://localhost:5173`.

### 3. Alur Penggunaan Berdasarkan Peran
- **Citizen (Masyarakat):**
  1. Daftarkan akun melalui halaman **Register**, lalu masuk melalui halaman **Login**.
  2. Buat laporan gangguan lalu lintas dengan memilih kategori, mengisi rincian laporan, menentukan titik lokasi pada peta, dan mengunggah foto bukti (maksimal 5 foto).
  3. Pantau perkembangan penanganan laporan melalui halaman **Laporan Saya**.
- **Verifier (Petugas Verifikasi):**
  1. Tinjau laporan berstatus `PENDING_VERIFICATION` beserta hasil analisis AI, lalu tentukan statusnya (`VERIFIED`, `REJECTED`, atau `DUPLICATE`).
  2. Tugaskan laporan yang telah terverifikasi kepada petugas lapangan (*Officer*) dan pantau ringkasan serta tren laporan melalui *dashboard*.
- **Officer (Petugas Lapangan):**
  1. Terima penugasan laporan (`ASSIGNED`), mulai penanganan (`IN_PROGRESS`), dan catat laporan tindakan secara berkala.
  2. Perbarui status laporan menjadi selesai (`RESOLVED`) atau belum terselesaikan (`UNRESOLVED`) sesuai kondisi di lapangan.
- **Admin:**
  - Memiliki akses penuh untuk mengelola alur laporan, menutup laporan (`CLOSED`), serta memantau keseluruhan *dashboard*.