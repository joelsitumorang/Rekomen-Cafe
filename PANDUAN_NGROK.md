# Panduan Mengakses Website Online dengan Ngrok

Dokumen ini menjelaskan langkah-langkah untuk mengaktifkan **ngrok** agar website Rekomendasi Kafe yang berjalan di komputer lokal (localhost) dapat diakses secara online oleh orang lain melalui internet.

---

## 1. Persiapan Awal
* **Next.js Port**: Secara default, website berjalan pada port `3000` (`http://localhost:3000`).
* **Authtoken**: Akun ngrok pada komputer ini sudah terkonfigurasi dengan Authtoken aktif.

---

## 2. Cara Menjalankan Website Secara Online (Langkah demi Langkah)

Untuk membuat website dapat diakses secara online, Anda perlu menjalankan **dua terminal (command prompt/powershell)** secara bersamaan:

### Langkah 1: Jalankan Website di Terminal 1
Buka terminal baru di direktori project ini, lalu jalankan development server Next.js:
```bash
npm run dev
```
*Pastikan website sudah dapat diakses di browser lokal Anda melalui [http://localhost:3000](http://localhost:3000).*

### Langkah 2: Jalankan Ngrok Tunnel di Terminal 2
Buka terminal kedua di direktori project ini, lalu jalankan script tunnel ngrok yang sudah dikonfigurasikan:
```bash
npm run tunnel
```
*Ngrok akan membuka koneksi publik ke port `3000` Anda.*

---

## 3. Mendapatkan URL Publik
Setelah menjalankan perintah `npm run tunnel` pada Langkah 2, layar terminal Anda akan menampilkan status ngrok seperti berikut:

```text
Session Status                online
Account                       [Nama Akun Anda]
Version                       3.39.8
Forwarding                    https://xxxx-xxx-xxx.ngrok-free.app -> http://localhost:3000
```

* Cari bagian **`Forwarding`**.
* Salin URL yang berawalan `https://...ngrok-free.app` (contoh: `https://a1b2-34-56-78.ngrok-free.app`).
* Bagikan URL tersebut ke orang lain agar mereka dapat mengakses website Anda dari mana saja (HP, laptop lain, dll.) secara online.

---

## 4. Cara Mengganti/Memasukkan Authtoken Baru (Opsional)
Jika di kemudian hari token ngrok Anda kedaluwarsa atau Anda ingin menggunakan akun ngrok Anda sendiri, ikuti langkah berikut:

1. Daftar/Masuk ke dashboard ngrok di [https://dashboard.ngrok.com](https://dashboard.ngrok.com).
2. Dapatkan token Anda dari menu **Your Authtoken**.
3. Jalankan perintah berikut di terminal Anda:
   ```bash
   ngrok config add-authtoken <TOKEN_BARU_ANDA>
   ```
4. Setelah itu, jalankan kembali `npm run tunnel`.

---

> [!NOTE]  
> * **Keamanan**: Siapa saja yang memiliki link `https://xxxx.ngrok-free.app` tersebut dapat mengakses website Anda selama terminal Next.js dan ngrok Anda tetap terbuka/dijalankan.
> * **Batasan Akun Gratis**: Jika menggunakan akun gratis, URL ngrok akan berubah setiap kali Anda mematikan (`Ctrl + C`) dan menjalankan ulang perintah `npm run tunnel`. Jika ingin URL yang permanen, Anda bisa menyewa static domain gratis dari dashboard ngrok dan menjalankannya dengan perintah `ngrok http --url=domain-anda.ngrok-free.app 3000`.
