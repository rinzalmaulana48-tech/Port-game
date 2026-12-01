# Analisis APK `sb3utage-indo-1.0.5-android-arm64.apk`

Port Android (arm64) *Sengoku Basara 3 Utage* (Wii, NTSC-J, `S3HJ08`) oleh DeZer04.
Sumber kode publik (GPLv3): <https://github.com/DeZer04/sb3utage-indo>.

## Kesimpulan singkat

Ini **bukan emulator** (bukan Dolphin yang dibungkus). Ini **static recompilation**: kode mesin
PowerPC milik game (`main.dol`) diterjemahkan ke C++ di PC, lalu di-compile dengan Android NDK
menjadi kode ARM64 native. Grafis, audio, input, dan sistem operasi Wii diganti dengan *runtime*
buatan sendiri (HLE = high-level emulation per fungsi SDK, bukan emulasi hardware).

Asset game (model, tekstur, suara) **tidak** ada di APK. Pemain memilih ISO/RVZ miliknya sendiri,
lalu app membacanya langsung atau mengekstraknya (±4 GB).

## Isi APK (90 MB, 50 file)

| File | Ukuran | Fungsi |
|---|---|---|
| `lib/arm64-v8a/libmain.so` | 225 MB | Inti: 33.764 fungsi game hasil terjemahan (`func_8xxxxxxx`), runtime HLE Wii (OS, GX, AX, DVD/NAND, VI), renderer **aurora** (GX → Vulkan / WebGPU-Dawn / GLES), SDL3 |
| `lib/arm64-v8a/libbasara_disc.so` | 0,7 MB | Pembaca disc ISO/RVZ (nod + zstd), dipanggil dari Java `DiscImport` |
| `lib/arm64-v8a/libpng16.so` | | Decode PNG untuk texture mod |
| `classes.dex` | 0,5 MB | App Android: launcher, menu, touch controls, patch manager (`io.github.dezer04.sb3utage`) |
| `assets/runtime/gpu_hooks/*.so` | | **libadrenotools**: memuat driver GPU custom (Turnip) di Adreno |
| `assets/runtime/initial_pipeline_cache.db` | 11,8 MB | Daftar shader/pipeline yang sudah diketahui, agar shader di-build di latar belakang |
| `assets/runtime/dsp_coef.bin`, `wii_bootstrap/` | | Data bebas dari Dolphin (resampling audio DSP, NAND WiiConnect24 awal) |
| `assets/lang/id.txt` | | Teks UI Bahasa Indonesia |

Bagian `.text` libmain.so berukuran ±150 MB (`.text.unlikely` + `.text.split` + `.text`): hampir
semuanya kode game hasil terjemahan, dioptimasi PGO + ThinLTO.

## Silsilah proyek

```
WiiCompiled (patchzyy)                  – recompiler PowerPC→C++ + runtime, untuk Mario Kart Wii (PC)
 └─ NSMB-Wii-Multiplayer-Recompilation  – + app Android (WitherBlitz)
     └─ port Sengoku Basara 2 Heroes    – (xu@shiinobu)
         └─ SB3Utage                    – disesuaikan ke Utage (DeZer04)
```

Pelajaran penting: **setiap port baru diturunkan dari port sebelumnya**. Runtime Basara 2 dipindah
ke alamat Utage dengan skrip (`tools/u_remap.py`, `u_dataremap.py`), lalu diperbaiki manual
(`tools/u_manual.py`, ±4.300 baris). Bagian manual inilah pekerjaan terbesarnya.

## Pipeline build (dari README sumber)

1. Salin `main.dol` dari disc sendiri → `assets/utage/sys/main.dol` (dicek SHA-256).
2. `config/utage/recomp.yml`: game ID, `sda_base` (r13), `sda2_base` (r2), entry point, peta fungsi.
3. `config/utage/MAP.txt`: 33.082 alamat awal fungsi, ditemukan dengan `tools/w1.py --seed`
   (terjemahan rekursif dari target `bl` dan pointer data).
4. `tools/u_port.sh` → membangkitkan `runtime/src` (hook HLE pada alamat fungsi SDK game ini).
5. `tools/u-translate.ps1` → translator C# (.NET 8) menghasilkan C++ di `generated/`.
6. `tools/b-android.ps1` (NDK 28.2, CMake) → `libmain.so`; `gradle assembleRelease` → APK.

Toolchain utamanya Windows (PowerShell, llvm-mingw, .NET 8, Python 3).

## Langkah porting game Wii lain

1. **Pilih game yang cocok.** Paling mudah: satu `main.dol` tanpa banyak REL, memakai SDK Nintendo
   standar (GX/AX/OS), tanpa online. Lebih mudah lagi jika sudah ada simbol/peta fungsi dari
   komunitas decomp (lihat proyek di decomp.dev).
2. **Mulai dari salah satu port yang sudah ada**, bukan dari nol. Idealnya game dengan versi SDK
   (tahun rilis) yang mirip, karena fungsi SDK-nya hampir sama.
3. **Ekstrak `main.dol`** dari disc sendiri (Dolphin → Properties → Filesystem, atau `nodtool`).
4. **Isi `recomp.yml`**: game ID, entry point dari header DOL, dan `sda_base`/`sda2_base` dari
   pasangan `lis/ori` di `__init_registers` (lihat `projects/examples/generic-dol.yml` WiiCompiled).
5. **Buat MAP fungsi** dengan `w1.py --seed`, lalu jalankan translator. Instruksi yang belum
   didukung dicatat; perbaiki satu per satu.
6. **Temukan fungsi SDK di game baru** (OSInit, GXInit, DVDOpen, AXInit, VIWaitForRetrace, dll.)
   lewat pencocokan pola byte/signature dengan game sumber, lalu pindahkan hook HLE ke alamat baru
   (pola `u_remap.py`).
7. **Bangun di PC dulu** (Windows build) untuk debugging cepat. Dolphin dipakai sebagai referensi
   perilaku yang benar.
8. **Port ke Android**: app Gradle, touch controls, driver GPU, cache shader, profil performa.

Perkiraan kerja: game dengan engine yang sama dengan port yang sudah ada bisa jalan dalam hitungan
minggu; game dengan engine lain bisa berbulan-bulan (renderer, audio, dan bug khusus game).

## Catatan hukum

- Pakai hanya dump disc yang Anda miliki sendiri. Jangan sebarkan ISO, `main.dol`, atau asset game.
- WiiCompiled sengaja **tidak** membagikan biner hasil terjemahan (proses terjemahan jalan di PC
  pemain). APK SB3Utage justru membawa kode game hasil terjemahan di `libmain.so`; status hukumnya
  abu-abu. Jika Anda merilis port, pendekatan WiiCompiled lebih aman.
- Kode WiiCompiled dan turunannya berlisensi GPLv3: turunan yang Anda rilis wajib menyertakan
  kode sumbernya.
