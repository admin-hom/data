# 🌸 House of Motret — Setup Guide

## Struktur File
```
├── index.html     → Gallery klien (GitHub Pages)
├── admin.html     → Dashboard admin (GitHub Pages)
├── api.gs         → Google Apps Script (Drive API)
└── README.md
```

---

## 1. Firebase Setup

1. Buka [console.firebase.google.com](https://console.firebase.google.com)
2. Buat project baru
3. Aktifkan **Authentication** → Sign-in method → **Email/Password** → Enable
4. Aktifkan **Firestore Database** → Create database → Start in test mode
5. Copy **Firebase Config** dari Project Settings

### Firestore Rules (paste di Firestore > Rules):
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /clients/{doc} {
      allow read, write: if request.auth != null;
      allow read, update: if true; // untuk klien (tanpa login)
    }
    match /inviteCodes/{doc} {
      allow read, write: if request.auth != null;
      allow read: if true; // untuk validasi saat register
    }
  }
}
```

---

## 2. Google Apps Script Setup

1. Buka [script.google.com](https://script.google.com) → New Project
2. Paste isi `api.gs` ke editor
3. Klik **Deploy** → **New Deployment**
   - Type: **Web App**
   - Execute as: **Me**
   - Who has access: **Anyone**
4. Copy **Web App URL** yang didapat

---

## 3. Konfigurasi File HTML

### Di `admin.html` — cari dan ganti:
```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  // ... isi dengan config Firebase kamu
};

const GALLERY_BASE_URL = "https://USERNAME.github.io/REPO/";
const ADMIN_WA = "628xxxxxxxxxx";
```

### Di `index.html` — cari dan ganti:
```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  // ... isi dengan config Firebase kamu (sama dengan admin.html)
};

const GAS_URL = "https://script.google.com/macros/s/YOUR_SCRIPT_ID/exec";
const ADMIN_WA = "628xxxxxxxxxx";
```

---

## 4. Deploy ke GitHub Pages

1. Buat repo baru di GitHub (contoh: `house-of-motret`)
2. Upload semua file HTML
3. Settings → Pages → Source: **main branch** → Save
4. URL akan jadi: `https://USERNAME.github.io/house-of-motret/`

---

## 5. Buat Kode Undangan Pertama (Manual)

Sebelum ada admin pertama, buat kode undangan manual di Firestore:

1. Buka Firestore Console
2. Collection: `inviteCodes`
3. Add document:
   ```
   code: "MOTRET2024"   (atau kode apapun)
   createdAt: (timestamp sekarang)
   ```
4. Pakai kode ini untuk register admin pertama di `admin.html`

---

## 6. Flow Penggunaan

### Admin:
1. Buka `admin.html` → Register dengan kode undangan
2. Login → Dashboard
3. Generate Link → isi nama klien + link Drive + batas foto
4. Kirim link via WhatsApp ke klien

### Klien:
1. Buka link yang dikirim (format: `index.html?id=...&max=...&name=...`)
2. Pilih foto sesuai batas
3. Review → Kirim Pilihan
4. Otomatis notif WA ke admin

### Admin (rekap):
1. Dashboard → lihat status semua klien
2. Data Klien → copy list file terpilih, atau hapus data

---

## Catatan
- Folder Google Drive harus **dibagikan ke publik** (Anyone with link can view)
- Firebase config aman di-expose di frontend (bukan secret key)
- Kode undangan sekali pakai (otomatis terhapus setelah digunakan)
