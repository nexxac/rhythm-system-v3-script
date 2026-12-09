# Studio Rhythm AutoPlay v20d

> Script otomatisasi gameplay rhythm untuk Roblox, ditulis menggunakan **Luau** dan dijalankan melalui executor yang kompatibel.

Studio Rhythm AutoPlay membantu mendeteksi note pada lane permainan rhythm, memperkirakan waktu kedatangannya ke hit line, lalu mengirim input secara otomatis. Versi **v20d** berfokus pada kestabilan timing, penanganan note beruntun, sinkronisasi chord, long note, serta pencatatan diagnostik untuk evaluasi hasil permainan.

## Fitur Utama

- **Deteksi note otomatis** — memantau objek note, lane, arah gerak, dan perkiraan waktu mencapai hit line.
- **Beberapa profil permainan** — `Legit`, `Pro`, `Perfect`, `Random`, dan `Custom`.
- **Pilihan tingkat kesulitan** — `Auto`, `Baby`, `Easy`, `Medium`, `Natural`, dan `More` (mode `Auto` mencoba membaca tingkat kesulitan dari game).
- **Beragam metode input** — `key`, `click`, dan `touch`, bergantung pada dukungan executor dan game.
- **Kalibrasi latency otomatis** — membandingkan hasil judgement untuk menyesuaikan offset input secara bertahap.
- **Dukungan chord** — menyelaraskan input note yang harus ditekan bersamaan pada beberapa lane.
- **Dukungan long note** — mendeteksi ekor note dan mengatur waktu pelepasan input.
- **Penanganan note beruntun** — mengatur tap singkat agar note yang berdekatan tidak tertahan terlalu lama.
- **Toleransi frame macet** — mengenali jeda frame yang tidak normal dan menyesuaikan penanganan note setelah hitch.
- **Keyboard virtual** — keyboard melayang yang dapat digeser, diubah ukuran, dan diperlebar.
- **Statistik dan dump diagnostik** — mencatat data note, timing, judgement, chord, frame hitch, serta alasan note dilewati atau terlambat.

## Pembaruan v20d

Perubahan utama pada versi ini:

- Batas jarak note untuk tap singkat (`ShortTapSpacingMs`) dinaikkan menjadi **150 ms**. Note beruntun dalam rentang tersebut menggunakan tap satu frame.
- Data dump setiap note dilengkapi informasi durasi tombol ditahan (`h`), jeda sejak input sebelumnya dilepas pada lane yang sama (`g`), dan durasi frame saat input (`f`).
- Riwayat frame macet diperbesar agar analisis kejadian hitch lebih lengkap.
- Perbaikan ini didasarkan pada evaluasi dump permainan sebelumnya; hasil tetap dapat berbeda tergantung kondisi game, FPS, latency, dan executor.

## Persyaratan

- Roblox dan pengalaman/game rhythm yang memiliki struktur note/lane yang dapat dideteksi oleh script.
- Executor yang mendukung Luau serta API input dan GUI Roblox yang digunakan script.
- Izin dan kepatuhan terhadap aturan pengalaman Roblox tempat script dijalankan.

> Kompatibilitas tidak dijamin untuk semua game, executor, perangkat, atau pembaruan Roblox. Struktur GUI dan sistem input game dapat berubah sewaktu-waktu.

## Instalasi dan Penggunaan

1. Simpan file `StudioRhythm_AutoPlay_v20d.lua` ke perangkat.
2. Buka Roblox dan masuk ke pengalaman rhythm yang ingin digunakan.
3. Jalankan file melalui executor Luau yang kompatibel.
4. Periksa panel script dan pastikan pengaturan input serta profil sesuai kebutuhan.
5. Mulai permainan dan pantau statistik maupun hasil judgement.
6. Jika hasil belum stabil, gunakan data dump untuk mengevaluasi timing dan konfigurasi.

**Catatan:** Nama menu, cara menjalankan script, dan dukungan fitur dapat berbeda pada setiap executor. Jangan memasukkan kredensial akun Roblox ke executor atau script pihak ketiga.

## Konfigurasi

Pengaturan utama tersedia pada tabel `Config` di bagian awal script. Beberapa opsi penting:

| Opsi | Fungsi |
|---|---|
| `Enabled` | Mengaktifkan atau menonaktifkan AutoPlay. |
| `Profile` | Memilih profil timing: `Legit`, `Pro`, `Perfect`, `Random`, atau `Custom`. |
| `Difficulty` | Memilih tingkat kesulitan atau membaca otomatis melalui `Auto`. |
| `InputMode` | Memilih metode input: `key`, `click`, atau `touch`. |
| `LatencyMs` | Mengatur kompensasi latency; nilai positif berarti input dijadwalkan lebih awal. |
| `HitLineOffsetPx` | Menggeser acuan hit line dalam satuan pixel. |
| `HoldEnabled` | Mengaktifkan penanganan long note. |
| `Auto` | Mengaktifkan pembelajaran offset latency dan penyesuaian hold otomatis. |
| `KbVisible` | Mengatur visibilitas keyboard virtual. |
| `KbScale` | Mengatur ukuran keyboard virtual. |
| `KbWide` | Mengatur lebar tombol keyboard virtual. |
| `KbExtraKeys` | Menambahkan tombol ekstra `B`, `N`, dan `M` pada keyboard virtual. |
| `StartMinimized` | Menentukan apakah panel dimulai dalam keadaan diminimalkan. |

Ubah nilai konfigurasi sesuai kebutuhan sebelum menjalankan script. Hindari mengubah banyak parameter sekaligus agar dampak setiap perubahan lebih mudah dievaluasi.

## Keyboard Virtual

Keyboard virtual menampilkan tombol lane dan memberikan indikator visual ketika script mengirim input. Tata letak, ukuran, dan lebarnya dapat disesuaikan melalui panel. Posisi serta ukuran keyboard disimpan selama sesi script berjalan sesuai mekanisme yang tersedia di script.

Opsi `KbExtraKeys` dapat digunakan untuk menampilkan tombol tambahan `B`, `N`, dan `M`. Dukungan lane tambahan tetap bergantung pada mode permainan yang sedang digunakan.

## Statistik dan Diagnostik

Script menyediakan pencatatan untuk membantu mengevaluasi performa, termasuk:

- Data note per lane dan jenis note.
- Perkiraan waktu note dan selisih waktu input.
- Label judgement yang terdeteksi.
- Informasi chord yang tidak tersinkron.
- Catatan frame hitch dan penanganan note setelah hitch.
- Alasan note dilewati, terlambat, atau tidak terdeteksi.
- Arsip hasil per lagu dan dump diagnostik.

Dump dapat digunakan untuk membandingkan perilaku script antar lagu atau setelah perubahan konfigurasi. Label judgement yang ditampilkan game dapat memiliki keterbatasan pembacaan, sehingga data dump sebaiknya dipahami sebagai alat bantu analisis, bukan jaminan akurasi mutlak.

## Pemecahan Masalah

**AutoPlay tidak mendeteksi note**
- Pastikan script dijalankan saat berada di dalam pengalaman rhythm.
- Periksa apakah struktur GUI atau nama objek note pada game telah berubah.
- Pastikan executor mendukung API yang diperlukan.

**Input terlambat atau tidak konsisten**
- Periksa FPS, latency jaringan, dan beban perangkat.
- Evaluasi nilai `LatencyMs` dan data dump sebelum mengubah konfigurasi lain.
- Ingat bahwa frame hitch dapat memengaruhi waktu input.

**Chord tidak ditekan bersamaan**
- Periksa bagian diagnostik `chord terpisah`.
- Pastikan lane yang digunakan terdeteksi dengan benar.

**Long note salah dikenali**
- Periksa konfigurasi `TailNames`, `TailStrict`, dan `MinHoldMs`.
- Bandingkan data dump dengan tampilan note yang sebenarnya.

## Batasan

- Script bergantung pada struktur UI, objek note, dan perilaku input dari pengalaman Roblox yang digunakan.
- Perubahan game atau executor dapat menyebabkan sebagian fitur tidak berfungsi.
- Kalibrasi otomatis membutuhkan data judgement yang cukup dan tidak menjamin hasil sempurna.
- Performa dapat berubah sesuai FPS, latency, frame hitch, dan perangkat.
- Script ini tidak menjamin bebas dari error atau konsekuensi penggunaan executor pihak ketiga.

## Penafian

Proyek ini disediakan untuk tujuan pembelajaran, eksperimen, dan penggunaan yang bertanggung jawab. Script berjalan melalui executor pihak ketiga dan bukan fitur resmi Roblox. Pengguna bertanggung jawab memahami serta mematuhi **Terms of Use Roblox**, aturan pengalaman yang digunakan, dan ketentuan executor masing-masing.

Penggunaan script dapat berisiko terhadap keamanan akun atau melanggar aturan game tertentu. Gunakan dengan pertimbangan sendiri. Penulis tidak bertanggung jawab atas tindakan moderasi, kehilangan data, atau kerugian yang timbul dari penggunaan maupun modifikasi script.

---

**File:** `StudioRhythm_AutoPlay_v20d.lua`  
**Versi:** `v20d`  
**Bahasa:** Luau  
**Platform:** Roblox
