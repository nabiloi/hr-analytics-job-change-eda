# HR Analytics: Analisis Profil Kandidat Pindah Kerja (`aug_train.csv`)

Proyek *Data Cleaning* dan *Exploratory Data Analysis (EDA)* untuk mengidentifikasi karakteristik kandidat pelatihan *Data Science* yang paling berpotensi mencari pekerjaan baru (*job change*) setelah lulus pelatihan.

---

## 🎯 Latar Belakang & Tujuan Bisnis
Sebuah perusahaan penyelenggara pelatihan *Data Science* ingin menyaring peserta pelatihan yang benar-benar berniat pindah kerja agar tim rekrutmen (HR) dapat memfokuskan anggaran wawancara dan penawaran kerja secara tepat sasaran.

- **Tujuan Utama:** Membandingkan profil kandidat yang **berniat pindah kerja (`Pindah`)** vs kandidat yang **hanya ikut belajar tanpa niat *resign* (`Menetap`)** berdasarkan latar belakang pendidikan, rumpun ilmu, dan indeks perkembangan kota.
- **Alat & Pustaka:** Python, Pandas, NumPy, Matplotlib, Seaborn (dikerjakan di Google Colab).

---

## 🧹 Ringkasan *Data Cleaning*
Sebelum analisis dilakukan, dataset mentah (`aug_train.csv`) dibersihkan melalui beberapa tahapan:
1. **Konversi Tipe Data & Simbol Teks:** Mengubah nilai teks pada kolom numerik seperti `experience` (`>20` → `21`, `<1` → `0.5`) dan `last_new_job` (`never` → `0`, `>4` → `5`) menjadi tipe `float`.
2. **Penanganan *Missing Values*:** Mengisi nilai kosong pada kolom numerik (`experience`) menggunakan **median**, serta melabeli nilai kosong pada kolom kategorikal (`education_level`, `major_discipline`, `enrolled_university`, `company_size`, `company_type`) sebagai `'Unknown'` agar distribusi asli tetap terjaga.
3. **Penghapusan Kolom Tidak Relevan & Transformasi Label:** Menghapus kolom identitas unik (`enrollee_id`) dan memetakan nilai target (`1.0` → `Pindah`, `0.0` → `Menetap`) untuk kejelasan visualisasi.

---

## 📊 Temuan Utama & Uji Hipotesis

### 1. Gambaran Umum Proporsi Target (*Baseline*)
- Dari keseluruhan peserta pelatihan, **~75% memilih Menetap** di pekerjaan saat ini, sedangkan **~25% berniat Pindah** mencari pekerjaan baru.

### 2. Pengaruh Latar Belakang Pendidikan
- **Tingkat Pendidikan (`education_level`):** Kandidat lulusan **Sarjana / S1 (`27.98%`)** dan **Magister / S2 (`21.44%`)** memiliki persentase keinginan pindah jauh lebih tinggi dibandingkan lulusan **PhD (`14.01%`)** maupun **SD (`13.31%`)**.
- **Rumpun Ilmu (`major_discipline`):** Peserta dari rumpun **Bisnis (`26.30%`)** dan **STEM / MIPA (`26.16%`)**—serta peserta tanpa jurusan formal / **`No Major` (`24.66%`)**—cenderung lebih aktif mencari kerja baru dibandingkan rumpun **Seni (`20.95%`)** dan **Humaniora (`21.08%`)**.

### 3. Pengaruh Tingkat Perkembangan Kota (`city_development_index`)
- Melalui analisis kurva kumulatif (*ECDF*), kelompok kandidat yang **Menetap** terkonsentrasi tajam pada kota-kota maju (**indeks `0.85 – 0.95`**), sementara kelompok kandidat yang **Pindah** didominasi oleh peserta yang berasal dari kota berkembang (**indeks `< 0.85`**).

---

## 💡 Kesimpulan & Rekomendasi Rekrutmen (HR)

### Profil Kandidat Ideal (*Persona*)
1. **Prioritas Utama:** Lulusan **Sarjana (S1)** berlatar belakang **STEM atau Bisnis** yang tinggal di **kota berkembang (`indeks < 0.85`)**.
2. **Prioritas Alternatif:** Peserta **non-gelar (*No Major*)** dari **kota berkembang (`indeks < 0.85`)** yang menunjukkan performa teknis kuat selama pelatihan berlangsung.

### Rekomendasi Aksi
1. **Fokus Anggaran Rekrutmen:** Alokasikan kuota wawancara dan penawaran kerja utama pada segmen kandidat S1 STEM/Bisnis dari kota berkembang karena memiliki peluang konversi pindah kerja tertinggi.
2. **Efisiensi Jalur Pelatihan:** Peserta bergelar PhD atau kandidat yang sudah mapan di kota maju (`indeks > 0.85`) cukup diarahkan pada program pelatihan reguler tanpa alokasi biaya rekrutmen besar.
3. **Evaluasi Berbasis Kompetensi:** Sertakan penilaian proyek/tugas akhir pelatihan untuk menjaring talenta otodidak berpotensi dari kelompok non-gelar.

---

## 📂 Struktur Repositori
- `hr_job_change_eda.ipynb` — Notebook lengkap berisi proses *data cleaning*, kode visualisasi grafik, tabel proporsi, dan laporan analisis.
- `README.md` — Ringkasan eksekutif proyek untuk pembaca non-teknis dan tim HR.
