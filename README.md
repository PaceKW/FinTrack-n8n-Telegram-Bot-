# 📊 FinTrack – Smart Expense Tracker (Telegram Bot)

**FinTrack** adalah bot Telegram untuk pencatatan keuangan pribadi yang dibangun di atas platform **n8n**. Bot ini memanfaatkan kecerdasan buatan dari **Google Gemini** untuk memproses input, baik berupa foto struk belanja maupun teks manual.

Semua data pengeluaran secara otomatis diatur dan disimpan dalam **Google Sheets**, memungkinkan pengguna untuk membuat laporan keuangan secara instan hanya dengan perintah sederhana.

---

## 🚀 Fitur Utama

- 📷 **Scan Struk Otomatis**
  Cukup unggah foto struk, dan AI akan secara cerdas mengenali nama toko, daftar barang, total belanja, serta tanggal transaksi.

- ⌨️ **Input Manual yang Fleksibel**
  Catat pengeluaran dalam bahasa natural. Contoh:
  > `beli ayam 1kg Rp 35rb di Pasar Baru`
  
  AI akan secara otomatis mengurai dan mengubahnya menjadi data yang terstruktur.

- 📊 **Laporan Instan**
  Dapatkan ringkasan pengeluaran dengan perintah sederhana:
  - `/laporan hari ini`
  - `/laporan minggu ini`
  - `/laporan bulan ini`

- ✅ **Feedback Real-Time**
  Bot memberikan konfirmasi langsung jika data berhasil diproses atau memberikan panduan jika terjadi kegagalan pembacaan data.

---

## 🛠️ Teknologi yang Digunakan

- **Workflow Automation**: [n8n](https://n8n.io/)
- **User Interface**: [Telegram Bot API](https://core.telegram.org/bots/api)
- **AI Engine (OCR & NLP)**: [Google Gemini AI](https://ai.google.dev/)
- **Database**: [Google Sheets API](https://developers.google.com/sheets)

---

## ⚙️ Arsitektur Workflow

Workflow di n8n dirancang untuk menangani berbagai jenis input dari pengguna secara efisien.

1.  **Telegram Trigger**: Menerima semua pesan yang masuk (teks, foto, atau perintah).
2.  **Switch Node**: Mengarahkan data ke alur yang sesuai berdasarkan jenis input: `Scan Struk`, `Input Manual`, `Laporan`, atau `Bantuan`.
3.  **Alur Scan Struk**:
    - Mengunduh file gambar dari server Telegram.
    - Mengonversi gambar ke format Base64 dan mengirimkannya ke Gemini Vision API.
    - Mem-parsing hasil respons JSON dari AI.
    - Menyimpan data terstruktur ke Google Sheets.
    - Mengirim pesan konfirmasi kembali ke pengguna.
4.  **Alur Input Manual**:
    - Mengirim teks pengguna ke Gemini Agent untuk diurai.
    - Menyimpan hasil yang terstruktur ke Google Sheets.
    - Memberikan feedback keberhasilan kepada pengguna.
5.  **Alur Laporan**:
    - Mengambil data relevan dari Google Sheets sesuai periode yang diminta.
    - Menggunakan AI Agent untuk merangkum data menjadi laporan yang mudah dibaca.
    - Memformat dan mengirimkan laporan akhir kepada pengguna.

---

## 📸 Contoh Interaksi

**Saat Pengguna Mengunggah Struk**
> ✅ **Yeay! Foto struk berhasil dibaca**
> 🏪 **Toko**: Alfamart
> 📅 **Tanggal**: 2025-06-19
> 💰 **Total Belanja**: Rp 25.500

**Saat Pengguna Meminta Laporan**
> 📊 **Laporan Pengeluaran Minggu Ini**
> 🗓️ *Senin, 12 Agustus 2025 – Minggu, 18 Agustus 2025*
>
> 💰 **Total Pengeluaran**: Rp 345.000
> 🛒 **Jumlah Transaksi**: 8 kali
>
> 📋 **Detail Transaksi Terakhir**:
> 📅 Kamis, 15 Agustus 2025
> 📝 Alfamart
>  • Susu Ultra 1L
>  • Roti Tawar
> 💵 **Pengeluaran**: Rp 25.500

---

## 🧠 Keahlian yang Ditampilkan

- **Workflow Automation**: Implementasi logika kompleks di **n8n**, termasuk *branching*, *error handling*, dan orkestrasi API.
- **Integrasi AI**: *Prompt engineering* yang efektif untuk mengekstrak data terstruktur dari gambar (OCR) dan teks (NLP).
- **Integrasi Multi-API**: Koneksi dan pengelolaan alur data antara **Telegram Bot API**, **Google Sheets API**, dan **Gemini AI API**.
- **Pemrosesan Data**: Penerapan *Regex parsing*, format data keuangan, dan *logging* transaksi dengan *timestamp*.
- **Desain Berbasis Pengguna**: Perancangan alur percakapan (UX) yang ramah, intuitif, dan informatif.

---

## 📌 Status Proyek

- ✅ **Selesai**: Fungsionalitas inti telah diimplementasikan dan berjalan stabil.
- 🔄 **Pengembangan Selanjutnya**: Eksplorasi fitur tambahan seperti kategorisasi pengeluaran otomatis dan visualisasi data menggunakan grafik.

---

## 📜 Lisensi

Proyek ini dibuat untuk tujuan portofolio pribadi dan dapat digunakan secara bebas sebagai inspirasi atau referensi.
