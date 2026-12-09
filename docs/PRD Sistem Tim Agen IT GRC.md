# PRD Sistem Tim Agen IT GRC

Dec 7, 2026 · @Subaru

Sistem ini memberi tim IT GRC delapan agen AI yang menyusun, memeriksa, dan memberi nomor dokumen GRC, dengan persetujuan manusia di empat titik kunci. Versi pertama berjalan di satu komputer kantor (4 core, 8–16 GB RAM) dan memakai API model AI eksternal. Rincian teknisnya ada di dokumen *Desain Sistem Tim Agen IT GRC (Versi Ringan)*.

## Masalah

Tim IT GRC menghabiskan banyak waktu untuk tiga pekerjaan berulang:

- **Membuat dokumen.** Kebijakan, standar, SOP, instruksi kerja, dan formulir disusun dari nol atau disalin dari dokumen lama. Strukturnya sering tidak seragam.
- **Mengecek dokumen.** Satu dokumen harus diperiksa terhadap framework dan regulasi, konsistensi dengan dokumen lain, kelayakan dijalankan, dan bahasa. Pemeriksaan ini manual dan bergantung pada siapa yang memeriksa.
- **Mengusulkan nomor dokumen.** Perlu mencari di folder apakah dokumen serupa sudah ada, menentukan posisi dalam hierarki, lalu memberi nomor tanpa bentrok.

## Tujuan dan ukuran keberhasilan

Tujuan versi pertama adalah memangkas waktu kerja tim GRC tanpa menurunkan mutu dokumen. Angka awal belum diukur, jadi diukur pada tahap persiapan. Target di bawah adalah usulan yang perlu disetujui.

| Ukuran | Angka awal | Target usulan |
| --- | --- | --- |
| Waktu dari permintaan sampai draf pertama siap ditinjau | Diukur saat persiapan | Turun minimal 50% |
| Waktu memeriksa satu dokumen yang sudah ada | Diukur saat persiapan | Turun minimal 50% |
| Nomor dokumen ganda atau bentrok | Diukur saat persiapan | Nol |
| Dokumen baru yang ternyata duplikat dari dokumen lama | Diukur saat persiapan | Nol yang lolos sampai terbit |
| Temuan peninjau yang dinilai benar oleh tim GRC | Belum ada | Minimal 80% pada set uji |
| Draf yang disetujui di G4 tanpa lebih dari 2 putaran revisi | Belum ada | Minimal 70% |

## Pengguna dan peran

| Peran | Siapa | Yang dilakukan di sistem |
| --- | --- | --- |
| Pemohon | Staf IT GRC, atau pemilik proses yang butuh dokumen | Membuat permintaan, memantau progres, memberi catatan revisi |
| Approver | Staf senior atau kepala IT GRC | Memberi keputusan Setujui, Revisi, atau Tolak di gerbang G1–G4 |
| Admin | Admin sistem di tim GRC atau TI | Mengelola pengguna, basis pengetahuan, aturan penomoran, konfigurasi agen, dan batas biaya API |

## Cakupan

**Dalam cakupan versi pertama:**

- Delapan agen: Kordinator, Arsiparis, Penyusun, Peninjau kepatuhan, Peninjau konsistensi, Peninjau implementasi, Penyunting bahasa, dan Perancang formulir.
- Empat jenis permintaan: dokumen baru, revisi dokumen, cek dokumen yang ada, dan usulan nomor saja.
- Empat gerbang persetujuan (G1–G4) dan alur revisi lewat Kordinator.
- Indeks folder dokumen (.docx dan .pdf), pencarian, cek duplikasi, dan register nomor.
- Web UI sebagai satu-satunya pemicu.
- Gerbang keluar ke API: filter klasifikasi, penyamaran, log, dan batas biaya.
- Ekspor draf dan formulir ke .docx.

**Di luar cakupan versi pertama:**

- Pemicu lewat email, chat, atau jadwal.
- Menulis langsung ke folder dokumen resmi. Dokumen final dipindahkan manual sesuai prosedur.
- Tanda tangan atau pengesahan elektronik.
- Integrasi dengan SharePoint atau sistem manajemen dokumen lain.
- Model AI lokal untuk penalaran. Bisa ditambahkan kelak bila ada mesin GPU.
- Aplikasi mobile.

## Alur pengguna utama

1. Pemohon membuka web UI, memilih jenis permintaan, lalu mengisi judul, uraian, lampiran, dan framework yang dituju.
2. Kordinator menyusun brief. Approver memeriksanya di **G1**.
3. Arsiparis mencari dokumen terkait dan duplikat, lalu mengusulkan nomor dan posisi. Approver memutuskan di **G2**, dan nomor dipesan.
4. Penyusun membuat kerangka dan draf. Approver memeriksa dan bisa mengedit draf di **G3**.
5. Tiga peninjau, Penyunting bahasa, dan Perancang formulir bekerja otomatis berurutan.
6. Approver memeriksa draf final, matriks kepatuhan, temuan mayor, dan formulir di **G4**. Bila disetujui, nomor terbit dan dokumen bisa diunduh.
7. Di gerbang mana pun, Approver bisa memilih Revisi dengan catatan (tahap itu diulang) atau Tolak (permintaan batal, nomor dilepas).

| Jenis permintaan | Tahap yang dijalankan | Gerbang | Hasil |
| --- | --- | --- | --- |
| Dokumen baru | 1–8 | G1–G4 | Draf, nomor, laporan temuan, formulir |
| Revisi dokumen | 1–8, hanya bagian terdampak yang diubah | G1–G4 | Versi revisi dengan nomor tetap |
| Cek dokumen yang ada | 1, 2, 4, 5, 6, 7 | G1, G4 | Laporan temuan dan usulan perbaikan |
| Usulan nomor saja | 1, 2 | G1, G2 | Nomor dipesan beserta posisinya |

## Kebutuhan fungsional

Prioritas **Wajib** harus ada di versi pertama. Prioritas **Sebaiknya** boleh menyusul bila waktu tidak cukup.

| ID | Kebutuhan | Prioritas | Kriteria penerimaan |
| --- | --- | --- | --- |
| F-01 | Pemohon bisa membuat permintaan dari web UI dengan jenis, judul, uraian, lampiran, dan framework acuan | Wajib | Permintaan tersimpan dan Kordinator mulai bekerja dalam 1 menit |
| F-02 | Kordinator menyusun brief dan menentukan tahap sesuai jenis permintaan | Wajib | Brief memuat jenis, judul, ruang lingkup, pemilik, acuan framework, dan daftar tahap |
| F-03 | Pipeline berhenti di setiap gerbang sampai ada keputusan | Wajib | Tidak ada tahap berikutnya yang berjalan sebelum keputusan tercatat |
| F-04 | Approver bisa memilih Setujui, Revisi dengan catatan, atau Tolak di setiap gerbang | Wajib | Ketiga keputusan tercatat beserta nama dan waktu |
| F-05 | Revisi di gerbang mengulang tahap itu dan sesudahnya, lalu menampilkan gerbang yang sama lagi | Wajib | Versi baru dibuat dan versi lama tetap bisa dilihat |
| F-06 | Indexer membaca folder dokumen .docx dan .pdf secara read-only dan berkala | Wajib | Dokumen baru atau berubah di folder masuk indeks paling lambat keesokan harinya |
| F-07 | Arsiparis menemukan kandidat duplikat dan dokumen terkait | Wajib | Pada set uji, duplikat yang sudah diketahui muncul di 5 kandidat teratas |
| F-08 | Sistem mengusulkan nomor dari aturan penomoran dan register | Wajib | Tidak pernah ada dua permintaan dengan nomor yang sama |
| F-09 | Register mencatat status nomor: dipesan, terbit, dilepas, dicabut | Wajib | Nomor dipesan di G2, terbit di G4, dilepas saat ditolak, dan nomor dicabut tidak dipakai ulang |
| F-10 | Penyusun membuat kerangka dan draf dari template resmi | Wajib | Draf memakai struktur template untuk jenis dokumen itu |
| F-11 | Approver bisa mengedit draf langsung di G3 | Wajib | Hasil edit menjadi versi baru dan dipakai tahap berikutnya |
| F-12 | Peninjau kepatuhan menghasilkan matriks klausul, bagian draf, dan status | Wajib | Setiap baris menyebut klausul sumber |
| F-13 | Peninjau konsistensi dan implementasi menghasilkan temuan beserta sumbernya | Wajib | Setiap temuan punya tingkat (minor atau mayor), sumber, dan lokasi di draf |
| F-14 | Temuan minor diperbaiki otomatis, temuan mayor diajukan ke Approver di G4 | Wajib | Semua perbaikan otomatis tercantum di daftar perubahan |
| F-15 | Penyunting bahasa merapikan ejaan dan kalimat tanpa mengubah makna | Wajib | Daftar perubahan bahasa tersedia untuk ditinjau |
| F-16 | Perancang formulir membuat formulir dengan nomor turunan dari dokumen induk | Sebaiknya | Formulir bisa diunduh sebagai .docx |
| F-17 | Draf dan formulir bisa diunduh sebagai .docx | Wajib | File terbuka normal di Microsoft Word |
| F-18 | Web UI menampilkan progres agen secara langsung | Wajib | Status tahap berubah tanpa memuat ulang halaman |
| F-19 | Web UI menampilkan perbandingan antara dua versi draf | Sebaiknya | Bagian yang ditambah, diubah, dan dihapus terlihat jelas |
| F-20 | Revisi dokumen final mempertahankan nomor dan menaikkan nomor revisi | Wajib | Nomor revisi bertambah satu dan riwayat versi tetap ada |
| F-21 | Admin bisa mengunggah regulasi, template, glosarium, dan pedoman bahasa | Wajib | Bahan yang diunggah dipakai agen pada permintaan berikutnya |
| F-22 | Admin bisa mengubah model, penyedia, dan prompt setiap agen tanpa mengubah kode | Sebaiknya | Perubahan berlaku pada permintaan berikutnya dan tercatat versinya |
| F-23 | Admin bisa mengatur format nomor dan hierarki dokumen | Wajib | Format baru dipakai untuk usulan nomor berikutnya |
| F-24 | Catatan revisi Approver dipakai sebagai pelajaran agen | Sebaiknya | Catatan revisi tersimpan dan ikut dibaca agen terkait |

## Kebutuhan data dan gerbang keluar

| ID | Kebutuhan | Prioritas | Kriteria penerimaan |
| --- | --- | --- | --- |
| D-01 | Hanya brief, draf, dan kutipan relevan yang dikirim ke API. Arsip tidak pernah dikirim utuh | Wajib | Log menunjukkan isi yang dikirim per panggilan |
| D-02 | Kutipan dari dokumen berlabel Rahasia atau tanpa label tidak dikirim | Wajib | Pipeline berhenti dan meminta keputusan bila kutipan itu diperlukan |
| D-03 | Nama orang, alamat IP, nama host, dan nomor akun disamarkan sebelum dikirim | Sebaiknya | Pada set uji, tidak ada data tersebut di log isi yang dikirim |
| D-04 | Setiap pengiriman dicatat: agen, permintaan, dokumen sumber, model, token, biaya, waktu | Wajib | Admin bisa melihat dan mengekspor log |
| D-05 | Ada batas biaya harian dan per permintaan | Wajib | Pipeline berhenti dan memberi tahu Admin bila batas tercapai |
| D-06 | Bila API gagal, tahap ditunda dan dicoba ulang, tanpa beralih diam-diam ke model lain | Wajib | Status tahap menunjukkan "menunggu API" |

## Kebutuhan non-fungsional

| ID | Kebutuhan | Kriteria |
| --- | --- | --- |
| N-01 | Berjalan di satu komputer 4 core, 8–16 GB RAM, SSD 256 GB | Pemakaian RAM aplikasi di bawah 2,5 GB saat pipeline berjalan |
| N-02 | Tidak butuh GPU | Semua komponen lokal berjalan di CPU |
| N-03 | Hanya bisa diakses dari jaringan internal | Akses dari luar jaringan ditolak |
| N-04 | Akses keluar hanya ke domain penyedia API yang disetujui | Firewall menolak tujuan lain |
| N-05 | Login memakai LDAP atau Active Directory, atau akun lokal bila tidak tersedia | Setiap aksi tercatat atas nama pengguna |
| N-06 | Audit log hanya bisa ditambah | Tidak ada fungsi ubah atau hapus untuk audit log |
| N-07 | Pipeline yang menunggu persetujuan tetap aman saat komputer dinyalakan ulang | Permintaan lanjut dari gerbang yang sama setelah restart |
| N-08 | Data dicadangkan setiap hari | Pemulihan dari cadangan berhasil diuji sekali sebelum rilis |
| N-09 | Semua antarmuka dan keluaran agen dalam bahasa Indonesia | Diuji pada set dokumen contoh |
| N-10 | Isi dokumen diperlakukan sebagai data, bukan perintah bagi agen | Agen tidak punya alat untuk mengubah arsip atau mengirim data ke tujuan lain |

## Asumsi dan ketergantungan

- Tim legal dan kepatuhan menyetujui pengiriman data ke penyedia API. **Tanpa persetujuan ini, versi pertama tidak bisa dijalankan.**
- Kontrak penyedia API menjamin data tidak dipakai untuk pelatihan.
- Tersedia satu komputer 4 core dengan RAM 8–16 GB dan koneksi internet.
- Tim GRC menyediakan 20–30 dokumen contoh, template resmi, format nomor, daftar regulasi, dan label klasifikasi.
- Folder dokumen bisa diakses dari komputer tersebut.

## Risiko

| Risiko | Dampak | Pengendalian |
| --- | --- | --- |
| Tim legal tidak menyetujui penggunaan API | Proyek tertahan | Libatkan legal sejak tahap persiapan. Alternatifnya, beli mesin GPU dan pakai model lokal |
| Data rahasia terkirim ke API | Pelanggaran kerahasiaan atau UU PDP | Filter klasifikasi, penyamaran, log pengiriman |
| Temuan kepatuhan keliru | Dokumen tidak patuh lolos terbit | Sumber wajib di setiap temuan, persetujuan manusia di G4, set uji kualitas |
| Biaya API melebihi anggaran | Anggaran terlampaui | Batas biaya harian dan per permintaan |
| Nama file di folder tidak seragam | Usulan nomor dan cek duplikasi tidak akurat | Bangun register induk dan verifikasi manual di awal |
| RAM 8 GB terlalu sempit | Komputer lambat | Indexer dijadwalkan di luar jam kerja, atau RAM ditambah ke 16 GB |

## Rencana rilis

| Rilis | Isi | Yang sudah bisa dipakai |
| --- | --- | --- |
| R0 Persiapan | Persetujuan legal, pengumpulan dokumen contoh, pengukuran angka awal, uji model API | Belum ada |
| R1 Arsip dan nomor | Indexer, pencarian, cek duplikasi, register nomor, login, web UI dasar | Usulan nomor saja |
| R2 Penyusunan | Gerbang keluar, Kordinator, Penyusun, G1–G3 | Draf dokumen baru |
| R3 Peninjauan | Tiga peninjau, Penyunting bahasa, G4 | Dokumen baru lengkap dan cek dokumen yang ada |
| R4 Pelengkap | Perancang formulir, revisi dokumen final, perbandingan versi | Semua jenis permintaan |
| R5 Penguatan | Set uji kualitas, penyetelan prompt, cadangan, pelatihan pengguna | Siap dipakai tim penuh |

Setiap rilis ditutup dengan uji penerimaan oleh tim GRC memakai kriteria di tabel kebutuhan.

## Pertanyaan terbuka

- [ ] Apakah tim legal mengizinkan penggunaan API, dan penyedia mana?
- [ ] Berapa dokumen yang dibuat dan diperiksa per bulan, dan berapa lama satu dokumen dikerjakan sekarang?
- [ ] Format nomor dokumen yang berlaku (2–3 contoh nyata) dan aturan nomor revisi
- [ ] Jenis dan hierarki dokumen yang dipakai
- [ ] Framework dan regulasi yang wajib diuji
- [ ] Label klasifikasi dokumen dan aturan mana yang boleh dikirim
- [ ] Anggaran bulanan biaya API
- [ ] Siapa Approver di tiap gerbang: pemohon, atasan, atau tim GRC
- [ ] Apakah "Peninjau kepatuhan / implementasi" berarti menilai kelayakan dokumen untuk dijalankan
- [ ] Apakah target ukuran keberhasilan di atas disetujui
