# Analisis Sentimen Ulasan Aplikasi Android

Proyek ini melakukan pengumpulan (scraping) dan analisis sentimen terhadap ulasan aplikasi Android dari Google Play Store.

## Struktur Proyek

- `ScrapingCode.ipynb` - Notebook untuk mengambil ulasan dari Google Play Store menggunakan `google-play-scraper`, lalu menyimpan hasil ke `Scraping_Data.csv`.
- `SentimentCode.ipynb` - Notebook untuk memproses data ulasan, membersihkan teks, melakukan analisis sentimen berbasis kamus, dan membuat model pembelajaran mesin / deep learning.
- `Scraping_Data.csv` - Data ulasan hasil scraping yang digunakan untuk analisis.
- `Requirements.txt` - Daftar pustaka Python yang diperlukan.

## Fitur Utama

1. Scraping ulasan aplikasi Android (`google-play-scraper`)
2. Pembersihan teks Bahasa Indonesia
   - case folding
   - tokenisasi
   - stopword removal
   - stemming dengan `Sastrawi`
3. Analisis sentimen lexicon-based
   - memuat lexicon positif dan negatif dari sumber online
   - menghitung skor sentimen dan menentukan polaritas
4. Pelatihan model klasifikasi
   - Logistic Regression dengan TF-IDF
   - Model LSTM menggunakan TensorFlow/Keras

## Cara Pakai

1. Siapkan lingkungan Python.
2. Install dependensi:
   ```bash
   pip install -r Requirements.txt
   ```
3. Jalankan `ScrapingCode.ipynb` untuk mengumpulkan data ulasan dan menyimpan ke `Scraping_Data.csv`.
4. Jalankan `SentimentCode.ipynb` untuk membersihkan data, menganalisis sentimen, dan melatih model.

## Catatan

- `SentimentCode.ipynb` menggunakan kamus kata positif/negatif dari sumber eksternal GitHub.
- Deep learning model disimpan sebagai `sentiment_lstm_model.h5` bersama `tokenizer.pkl` dan `label_encoder.pkl`.
- Pastikan koneksi internet tersedia saat notebook membutuhkan unduhan data dan kamus lexicon.
