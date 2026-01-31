# 🚀 Panduan Deploy SIPEDES Frontend ke Vercel

## Prasyarat

1. Akun Vercel (https://vercel.com) - Bisa daftar gratis dengan GitHub
2. Akun GitHub
3. Backend sudah di-deploy ke Railway (atau hosting lain)
4. URL Backend API sudah siap

---

## Tahap 1: Persiapan Repository GitHub

### 1.1 Buat Repository Baru di GitHub

1. Buka https://github.com/new
2. Isi nama repository, misal: `sipedes-frontend`
3. Pilih **Private** atau **Public**
4. Klik **Create repository**

### 1.2 Push Code ke GitHub

```bash
# Masuk ke folder project
cd desa-bob-main

# Inisialisasi git (jika belum)
git init

# Tambahkan semua file
git add .

# Commit
git commit -m "Initial commit - SIPEDES Frontend"

# Hubungkan ke repository GitHub
git remote add origin https://github.com/USERNAME/sipedes-frontend.git

# Push ke GitHub
git branch -M main
git push -u origin main
```

---

## Tahap 2: Setup Project di Vercel

### 2.1 Login ke Vercel

1. Buka https://vercel.com
2. Klik **Login** → pilih **Continue with GitHub**
3. Authorize Vercel untuk akses GitHub

### 2.2 Import Project

1. Di dashboard Vercel, klik **Add New...** → **Project**
2. Pilih **Import Git Repository**
3. Cari dan pilih repository `sipedes-frontend`
4. Klik **Import**

---

## Tahap 3: Konfigurasi Project

### 3.1 Framework Preset

Vercel akan otomatis mendeteksi **Vite**. Pastikan settingan berikut:

| Setting | Value |
|---------|-------|
| Framework Preset | Vite |
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Install Command | `npm install` |

### 3.2 Environment Variables

⚠️ **PENTING**: Tambahkan environment variable untuk menghubungkan ke backend!

1. Di halaman konfigurasi, buka bagian **Environment Variables**
2. Tambahkan variable berikut:

| Name | Value | Environment |
|------|-------|-------------|
| `VITE_API_URL` | `https://sipedes-backend-xxx.up.railway.app/api` | Production, Preview, Development |

> Ganti URL dengan URL backend Railway Anda yang sebenarnya!

### 3.3 Deploy

1. Klik **Deploy**
2. Tunggu proses build selesai (biasanya 1-2 menit)
3. Vercel akan menampilkan URL deployment

---

## Tahap 4: Dapatkan URL Frontend

Setelah deploy berhasil, Vercel akan memberikan URL seperti:
- `sipedes-frontend.vercel.app`
- `sipedes-frontend-username.vercel.app`

### Custom Domain (Opsional)

1. Di dashboard project Vercel
2. Pergi ke **Settings** → **Domains**
3. Tambahkan custom domain Anda
4. Ikuti instruksi untuk konfigurasi DNS

---

## Tahap 5: Update Backend CORS

⚠️ **PENTING**: Update environment variable di Railway backend!

1. Buka project backend di Railway
2. Pergi ke **Variables**
3. Update atau tambahkan:

| Variable | Value |
|----------|-------|
| `FRONTEND_URL` | `https://sipedes-frontend.vercel.app` |

4. Railway akan otomatis redeploy

---

## Tahap 6: Test Aplikasi

1. Buka URL frontend dari Vercel
2. Coba login dengan akun default:
   - **Admin**: `admin@desa.id` / `admin123`
   - **User**: `warga@desa.id` / `123456`
3. Test fitur-fitur utama:
   - Login/Register
   - Lihat layanan
   - Buat permohonan
   - Cek status

---

## 📋 Checklist Deployment

- [ ] Repository GitHub sudah dibuat dan code sudah di-push
- [ ] Project Vercel sudah dibuat dan terhubung ke GitHub
- [ ] Environment variable `VITE_API_URL` sudah diset dengan URL backend
- [ ] Deployment berhasil (build success)
- [ ] URL frontend sudah aktif
- [ ] Backend `FRONTEND_URL` sudah diupdate di Railway
- [ ] Login test berhasil
- [ ] Fitur-fitur berjalan normal

---

## 🔧 Troubleshooting

### Error: Build failed

**Kemungkinan penyebab:**
- TypeScript error
- Missing dependencies

**Solusi:**
```bash
# Test build di lokal dulu
npm run build
```

Jika ada error, fix dulu sebelum push ke GitHub.

### Error: API tidak terhubung / CORS error

**Kemungkinan penyebab:**
- `VITE_API_URL` belum diset atau salah
- Backend CORS belum diupdate

**Solusi:**
1. Cek Environment Variables di Vercel
2. Pastikan URL backend benar (termasuk `/api` di akhir)
3. Update `FRONTEND_URL` di Railway backend

### Error: 404 pada refresh halaman

**Solusi:**
File `vercel.json` sudah dikonfigurasi untuk handle SPA routing. Jika masih error, pastikan file tersebut ada di root project.

### Error: Blank page

**Kemungkinan penyebab:**
- Build error
- Console error di browser

**Solusi:**
1. Buka browser Developer Tools (F12)
2. Cek tab Console untuk error
3. Cek tab Network untuk failed requests

---

## 🔄 Update Deployment

Setiap kali push ke `main`, Vercel akan otomatis deploy ulang:

```bash
git add .
git commit -m "Update fitur X"
git push origin main
```

### Preview Deployments

Vercel juga membuat preview deployment untuk setiap Pull Request. Berguna untuk testing sebelum merge ke main.

---

## 💰 Biaya Vercel

- **Hobby (Free)**: 
  - Unlimited projects
  - 100GB bandwidth/bulan
  - Cukup untuk development dan small projects

- **Pro ($20/bulan)**:
  - More bandwidth
  - Team features
  - Analytics

---

## 📱 Performance Tips

### 1. Enable Caching
Vercel otomatis menghandle caching untuk static assets.

### 2. Image Optimization
Gunakan format WebP untuk gambar, atau gunakan Vercel Image Optimization.

### 3. Bundle Analysis
```bash
npm run build -- --report
```

---

## 🎉 Selesai!

Frontend SIPEDES sekarang sudah live di Vercel!

**Arsitektur Final:**
```
┌─────────────────┐         ┌─────────────────┐
│   Frontend      │         │    Backend      │
│   (Vercel)      │ ──API── │   (Railway)     │
│                 │         │                 │
│ React + Vite    │         │ Express + PG    │
└─────────────────┘         └─────────────────┘
        │                           │
        └───────────┬───────────────┘
                    │
              ┌─────────────┐
              │  PostgreSQL │
              │  (Railway)  │
              └─────────────┘
```

**URLs:**
- Frontend: `https://sipedes-frontend.vercel.app`
- Backend API: `https://sipedes-backend-xxx.up.railway.app/api`

---

## 📚 Resources

- Vercel Docs: https://vercel.com/docs
- Vite Deployment: https://vitejs.dev/guide/static-deploy.html
- Vercel + Vite Guide: https://vercel.com/guides/deploying-vite-with-vercel
