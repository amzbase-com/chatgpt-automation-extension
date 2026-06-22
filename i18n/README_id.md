[![Tambahkan ke Chrome — Gratis](https://img.shields.io/badge/⬇_Tambahkan_ke_Chrome-Gratis-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/amzbase-com/chatgpt-automation-extension?hl=id)

# 🚀 ChatGPT Automation — Prompt Massal & Pembuatan Gambar Borongan untuk chatgpt.com

> **Bahasa:** [English](../README.md) · [简体中文](README_zh.md) · [Español](README_es.md) · [हिन्दी](README_hi.md) · [Português (Brasil)](README_pt-BR.md) · [العربية](README_ar.md) · [Русский](README_ru.md) · [日本語](README_ja.md) · [Deutsch](README_de.md) · [Français](README_fr.md) · [한국어](README_ko.md) · [Italiano](README_it.md) · **Bahasa Indonesia** · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [Polski](README_pl.md) · [Nederlands](README_nl.md) · [ไทย](README_th.md) · [繁體中文](README_zh-TW.md) · [Українська](README_uk.md) · [Filipino](README_fil.md) · [Bahasa Melayu](README_ms.md) · [Română](README_ro.md) · [Svenska](README_sv.md) · [Čeština](README_cs.md) · [Ελληνικά](README_el.md) · [Magyar](README_hu.md) · [Dansk](README_da.md) · [Suomi](README_fi.md) · [Slovenčina](README_sk.md) · [Norsk Bokmål](README_nb.md) · [Hrvatski](README_hr.md) · [Català](README_ca.md) · [Kiswahili](README_sw.md) · [Azərbaycan](README_az.md) · [Afrikaans](README_af.md) · [Lietuvių](README_lt.md) · [Latviešu](README_lv.md) · [Eesti](README_et.md) · [isiZulu](README_zu.md) · [Galego](README_gl.md) · [Euskara](README_eu.md) · [Íslenska](README_is.md) · [Gaeilge](README_ga.md) · [Cymraeg](README_cy.md)

**ChatGPT Automation** adalah ekstensi Chrome yang menyulap [chatgpt.com](https://chatgpt.com) menjadi mesin batch bebas-repot. Alih-alih menempelkan prompt satu per satu, Anda mengantrekan puluhan — bahkan ratusan — prompt, lalu biarkan ekstensi yang mengirimkannya, menunggu batas laju (rate limit) usai, menangkap setiap respons, dan mengunduh hasilnya secara otomatis. Ekstensi ini dibuat untuk penulis, marketer, prompt engineer, dan kreator yang menjalankan ChatGPT dalam skala besar dan sudah lelah menunggui tab.

👉 **Pelajari lebih lanjut dan tonton demo di [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)**

-----

## ✨ Apa yang Dilakukan ChatGPT Automation

* **🚀 Pemrosesan prompt massal berskala besar** — Muat antrean prompt lalu tinggalkan. Ekstensi menangani pengiriman, pembuatan, dan pengumpulan untuk setiap prompt dalam daftar.
* **💬 Pembuatan teks borongan** — Jalankan banyak prompt teks ChatGPT secara beruntun dengan jeda yang dapat diatur di antara masing-masing.
* **🧩 Ingredients-to-Text (Bahan-ke-Teks)** — Lampirkan gambar referensi atau file komponen ke *setiap* prompt agar setiap hasil berbagi konteks yang sama.
* **🖼️ Text-to-Image massal (Teks-ke-Gambar)** — Ubah daftar deskripsi menjadi satu folder penuh gambar dalam sekali jalan.
* **🔄 Transformasi Image-to-Image (Gambar-ke-Gambar)** — Berikan gambar sumber beserta prompt teks untuk menyunting, mengubah gaya, atau memperbesar resolusinya secara borongan.
* **⚙️ Panel kontrol lengkap:**
    * **Prompt paralel** — Proses beberapa prompt secara bersamaan untuk memangkas total waktu jalan.
    * **Jeda acak yang cerdas** — Renggangkan permintaan agar tetap di bawah batas laju dan terlihat alami.
    * **Unduh otomatis** — Simpan setiap hasil yang selesai ke disk tanpa perlu mengeklik.
    * **Penamaan ulang file otomatis** — Jaga hasil tetap rapi dengan nama file otomatis yang dapat diprediksi.
    * **Simpan ke folder** — Arahkan unduhan tiap proyek ke subfolder bernama tersendiri.
* **🎭 Lampirkan gambar karakter otomatis** — Cocokkan file gambar dengan nama karakter yang ada di prompt Anda dan lampirkan secara otomatis.
* **📊 Dasbor antrean langsung** — Pantau progres, prompt aktif, dan status dari side panel secara real-time.
* **🔧 Pemulihan kesalahan sekali klik** — Reset pembuatan yang macet atau gagal tanpa memulai ulang seluruh batch.
* **💳 Pelacakan penggunaan & paket** — Masuk untuk melihat paket dan penggunaan prompt harian Anda secara sekilas.
* **🌐 Tujuh bahasa antarmuka** — English, 中文, 한국어, 日本語, Deutsch, Français, dan Русский.

-----

## 📥 Pemasangan

### Dari Chrome Web Store (disarankan)
1. Buka [halaman ChatGPT Automation](https://github.com/amzbase-com/chatgpt-automation-extension?hl=id) di Chrome Web Store.
2. Klik **Add to Chrome**, lalu konfirmasi.
3. Sematkan ekstensi ke toolbar Anda agar selalu siap dalam satu klik.

Berfungsi di semua peramban berbasis Chromium — Chrome, Edge, Brave, Arc, dan Opera.

-----

## 📖 Mulai Cepat

1. **Buka ChatGPT.** Kunjungi [chatgpt.com](https://chatgpt.com) dan pastikan Anda sudah masuk. Ekstensi hanya aktif di halaman ChatGPT.
2. **Buka side panel.** Klik ikon ChatGPT Automation di toolbar Anda.
3. **Atur opsi batch Anda** di tab **Kontrol**:
   * **Prompt Paralel** — berapa banyak yang berjalan sekaligus.
   * **Jeda Prompt** — berapa lama menunggu di antara pengiriman.
   * **Simpan ke Folder** — subfolder untuk unduhan proyek ini.
   * **Ubah Nama File Otomatis** — aktifkan/nonaktifkan penamaan ulang otomatis.
4. **Pilih mode** — Pemrosesan Teks, Bahan-ke-Teks, Teks-ke-Gambar, atau Gambar-ke-Gambar.
5. **Tempelkan prompt Anda lalu tekan Jalankan.** Antrean akan mengambil alih dari sini.

-----

### 1. Mode Pemrosesan Teks

Buat sekumpulan respons tertulis — email, ringkasan, deskripsi, naskah.

1. Pilih **Pemrosesan Teks**.
2. Ketik prompt ke dalam kotak, pisahkan masing-masing dengan **baris kosong**.
3. Atau klik **unggah file .txt** untuk mengimpor daftar prompt dari sebuah file teks.
4. Tekan **Jalankan**.

**Contoh:**
```
Susun email tindak lanjut yang ramah untuk seorang calon pelanggan yang menghilang setelah demo.

Ubah catatan rilis ini menjadi changelog 3 kalimat untuk pengguna non-teknis.

Tulis 5 judul iklan yang menggigit untuk sebuah ekstensi Chrome produktivitas.
```

---

### 2. Mode Bahan-ke-Teks

Proses kumpulan gambar atau file yang sama bersama setiap prompt — sempurna untuk mendeskripsikan produk, menganalisis tangkapan layar, atau membuat keterangan untuk satu seri.

1. Pilih **Bahan-ke-Teks**.
2. Unggah gambar atau file komponen yang ingin disertakan.
3. Masukkan prompt Anda (baris kosong di antara masing-masing). Setiap prompt dijalankan *dengan* input yang diunggah.
4. Opsional, aktifkan **Tambah gambar karakter otomatis** untuk melampirkan file yang namanya cocok dengan karakter di prompt Anda.
5. Di **Pengaturan**, atur **Maks. Gambar Input per Prompt** (1–3).
6. Tekan **Jalankan**.

---

### 3. Mode Teks-ke-Gambar

Buat banyak gambar dari banyak deskripsi dalam satu batch.

1. Pilih **Teks-ke-Gambar**.
2. Tulis satu deskripsi gambar per blok, dipisahkan dengan baris kosong.
3. Pilih **Model Gambar** Anda di Pengaturan.
4. Tekan **Jalankan**.

**Contoh:**
```
Foto produk minimalis sebuah cangkir kopi keramik di atas meja marmer, cahaya pagi yang lembut.

Ilustrasi isometrik sebuah ruang kerja rumah yang nyaman dengan tanaman dan nuansa kayu hangat.

Ikon aplikasi flat-design yang berani: sebuah roket di dalam persegi bersudut membulat, latar gradien.
```

---

### 4. Mode Gambar-ke-Gambar

Ubah sekumpulan gambar sumber dengan prompt pemandu — ganti gaya, tingkatkan kualitas, atau remix secara borongan.

1. Pilih **Gambar-ke-Gambar**.
2. Unggah gambar sumber.
3. Masukkan prompt Anda (baris kosong di antara masing-masing).
4. Opsional, aktifkan **Tambah gambar karakter otomatis** untuk pencocokan berdasarkan nama file.
5. Di **Pengaturan**, atur **Maks. Gambar Input per Prompt** (1–10).
6. Tekan **Jalankan**.

---

## ⚙️ Rujukan Pengaturan

Buka tab **Pengaturan** untuk menyetel cara kerja ChatGPT Automation.

| Pengaturan | Yang dikendalikan |
| :--- | :--- |
| **Mode Default** | Mode mana yang terbuka saat Anda meluncurkan panel. |
| **Output per Prompt (Teks)** | Jumlah respons teks yang dibuat per prompt (1–4). |
| **Output per Prompt (Gambar)** | Jumlah gambar per prompt (1–50). |
| **Prompt Paralel** | Berapa banyak prompt yang berjalan bersamaan (1–6). |
| **Jeda Acak** | Waktu tunggu acak sebelum memulai prompt berikutnya. |
| **Model Teks** | Model teks mana yang digunakan ChatGPT. |
| **Model Gambar** | Model mana yang menangani pembuatan teks-ke-gambar. |
| **Mode Prompt Default** | New Chat atau Concat (gabungkan dengan prompt berikutnya). Prompt terakhir selalu memakai New Chat. |
| **Mode Gambar Default** | New Image atau Last Image (lanjutkan dari output sebelumnya). |
| **Maks. Gambar Input (Bahan)** | Gambar yang dilampirkan per prompt dalam mode Bahan (1–3). |
| **Maks. Gambar Input (Gambar-ke-Gambar)** | Gambar sumber per prompt dalam mode Gambar-ke-Gambar (1–10). |
| **Maks. Percobaan Ulang saat Gagal** | Jumlah percobaan ulang ketika pembuatan gagal (1–20). |
| **Unduh Otomatis (Teks)** | Apakah teks yang selesai disimpan secara otomatis. |
| **Kualitas Unduh Otomatis (Gambar)** | Nonaktif, atau simpan dengan kualitas 1K. |
| **Bahasa** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 💡 Tips untuk Batch yang Lebih Baik

1. **Mulai dengan hati-hati.** Awali dengan 1 prompt paralel dan jeda yang longgar, lalu tingkatkan setelah Anda tahu seberapa besar yang ditoleransi akun Anda.
2. **Kalahkan batas laju dengan jeda.** Sering kena batas? Naikkan **Jeda Acak** sebelum menurunkan paralelisme.
3. **Spesifik dalam prompt.** Instruksi yang rinci menghasilkan batch yang lebih baik dan konsisten — prompt yang kabur menyia-nyiakan proses.
4. **Satu baris kosong = satu prompt.** Selalu pisahkan prompt dengan baris kosong yang jelas agar antrean menguraikannya dengan benar.
5. **Atur per proyek.** Gunakan **Simpan ke Folder** agar setiap batch mendarat di direktori berlabel tersendiri.
6. **Beri nama gambar sesuai karakter.** File seperti `hero.png` atau `villain.jpg` akan otomatis terlampir saat **Tambah gambar karakter otomatis** aktif.
7. **Rangkai dengan Concat.** Gunakan mode *Concat* untuk merajut prompt menjadi satu percakapan yang saling membangun.
8. **Rangkai gambar dengan Last Image.** Dalam Gambar-ke-Gambar, *Last Image* memasukkan setiap output ke prompt berikutnya.
9. **Pulih dengan cepat.** Jika proses mandek, tekan **Perbaiki Kesalahan** alih-alih memulai ulang seluruh antrean.

---

## 🔧 Pemecahan Masalah

| Masalah | Solusi |
| :--- | :--- |
| **Ekstensi tidak mau aktif** | Pastikan Anda berada di [chatgpt.com](https://chatgpt.com) dan muat ulang halaman (Ctrl/Cmd+R). |
| **Pembuatan terus gagal** | ChatGPT mungkin sedang kelebihan beban. Ekstensi mencoba ulang otomatis sesuai pengaturan **Maks. Percobaan Ulang** Anda; gunakan **Perbaiki Kesalahan** untuk memulihkan secara manual. |
| **Unduhan tidak tersimpan** | **Nonaktifkan** "Tanyakan tempat menyimpan setiap file sebelum mengunduh" di pengaturan Chrome. |
| **Diminta untuk masuk** | Masuk ke akun ChatGPT Anda di peramban yang sama. |
| **Kesalahan koneksi** | Muat ulang tab ChatGPT. Jika masih berlanjut, nonaktifkan lalu aktifkan kembali ekstensi. |

---

## ❓ Pertanyaan yang Sering Diajukan

**Apakah ChatGPT Automation gratis?**
Ya — pasang dari Chrome Web Store tanpa biaya. Lihat detail terbaru di [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

**Apakah saya butuh kunci API OpenAI?**
Tidak. ChatGPT Automation bekerja langsung di atas sesi chatgpt.com normal Anda — tanpa kunci API, tanpa tagihan tambahan.

**Apakah batch akan membuat akun saya ditandai?**
Ekstensi menggunakan sesi login Anda sendiri dan menambahkan jeda acak yang menyerupai manusia. Tetaplah dalam batas yang wajar, beri jeda yang longgar, dan hindari paralelisme yang ekstrem agar penggunaan tetap terlihat alami.

**Berapa banyak prompt yang bisa saya antrekan sekaligus?**
Tidak ada batas keras di ekstensi — Anda bisa memuat ratusan. Kecepatan bergantung pada batas laju paket Anda dan jeda yang Anda atur.

**Bisakah membuat gambar secara borongan?**
Ya. Gunakan **Teks-ke-Gambar** untuk membuat banyak gambar dari deskripsi secara batch, atau **Gambar-ke-Gambar** untuk mentransformasi gambar yang sudah ada dalam skala besar.

**Apakah berfungsi di Edge, Brave, atau Arc?**
Ya — semua peramban berbasis Chromium yang mendukung ekstensi Chrome Web Store.

**Ke mana prompt dan gambar saya disimpan?**
Semuanya tetap lokal. Lihat **Privasi & Data** di bawah.

---

## 🔒 Privasi & Data

* **Berjalan secara lokal.** Semua logika otomatisasi dieksekusi di peramban Anda — prompt Anda tidak pernah melewati server kami.
* **Tanpa pengumpulan konten.** Kami tidak menyimpan atau mengirimkan prompt, gambar, atau riwayat chat Anda.
* **Pengaturan hanya lokal.** Preferensi tersimpan di penyimpanan lokal peramban Anda dan disinkronkan di seluruh tab Anda.

Detail privasi lengkap dipublikasikan di [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

---

## 📞 Dukungan & Tautan

* **Situs web:** [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)
* **Dapatkan ekstensi:** [Chrome Web Store](https://github.com/amzbase-com/chatgpt-automation-extension?hl=id)
* **Laporan bug:** Gunakan tautan "Report a bug" di dalam ekstensi.

---

## 📦 Versi

Rilis saat ini: **0.1.0**

---

## 📜 Lisensi

Hak Cipta © 2026 ChatGPT Automation. Semua hak dilindungi. Perangkat lunak ini bersifat proprietary; penyalinan atau pendistribusian ulang tanpa izin dilarang.

---

**Dibuat untuk orang-orang yang menjalankan ChatGPT dalam skala besar. Mulai berotomatisasi di [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).**
