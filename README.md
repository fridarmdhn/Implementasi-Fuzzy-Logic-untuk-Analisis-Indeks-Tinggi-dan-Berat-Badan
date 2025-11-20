🔬 Klasifikasi Status Kesehatan Menggunakan Logika Fuzzy

Proyek ini berisi implementasi Sistem Inferensi Fuzzy (FIS) menggunakan
library Python scikit-fuzzy. Sistem ini dirancang untuk memberikan
rekomendasi awal status kesehatan berdasarkan input sederhana: Tinggi
Badan dan Berat Badan.

💡 Konsep Utama (Fuzzy Logic)

Logika Fuzzy digunakan karena memungkinkan sistem untuk mengambil
keputusan meskipun data input berada di area abu-abu atau tidak jelas
(misalnya, seseorang yang agak tinggi dan cukup berat).

🛠️ Persiapan Awal (Setup)

Proyek ini bergantung pada library berikut:

  Library        Deskripsi
  -------------- ------------------------------------
  NumPy          Untuk operasi array numerik.
  Scikit-Fuzzy   Library utama untuk membangun FIS.

Instalasi Library

Jalankan perintah berikut:

    pip install -U scikit-fuzzy numpy

⚙️ Detail Sistem Inferensi

1. Variabel Input (Antecedent)

Menggunakan fungsi keanggotaan trapmf dan trimf.

  Variabel       Fuzzy Set                Rentang
  -------------- ------------------------ ---------------
  Tinggi Badan   pendek, normal, tinggi   0 cm – 200 cm
  Berat Badan    kurus, normal, gemuk     0 kg – 200 kg

2. Variabel Output (Consequent)

Memberikan rekomendasi tindakan/status awal.

  Variabel   Fuzzy Set                                      Rentang
  ---------- ---------------------------------------------- ---------
  Resqual    perlu vitamin, bisa divaksin, perlu olahraga   0 – 100

3. Aturan Fuzzy (9 Rules)

Contoh: - IF Tinggi NORMAL AND Berat NORMAL THEN Resqual BISA DIVAKSIN.

🚀 Cara Menjalankan Kode

-   Jalankan seluruh skrip Python Anda.
-   Sistem akan mencetak hasil defuzzifikasi (Design values).
-   Tiga grafik visualisasi fungsi keanggotaan akan ditampilkan.

Contoh Data Input

Contoh kombinasi input: - [110.00, 40.00] → Pendek & Kurus -
[160.00, 60.00] → Normal & Normal - [180.00, 90.00] → Tinggi & Gemuk
