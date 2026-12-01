# Analisis APK `JStarsVictoryVsPlus-1.0-android-arm64.apk`

Port Android (arm64) *J-Stars Victory VS+* versi PS Vita (`PCSE00595`, US, update `1.02`).
Package: `com.datfooldive.jstars`. Halaman rilis: `PotatoRecomp/JSTARSVICTORYVSPLUS-PSVITA-ANDROID`
(repo itu hanya berisi README; kode app Android-nya tidak dipublikasikan).

## Kesimpulan singkat

Sama seperti port Wii sebelumnya, ini **static recompilation**, bukan emulator. Kode ARMv7 (Thumb-2,
VFP, NEON) game Vita diterjemahkan ke C di PC, lalu di-compile menjadi ARM64 native. Fondasinya
**Project Nativ** (`TheLostPantheon/nativ`, perintah `vitarecomp`). Buktinya, `assets/runtime/shaders.txt`
diawali `# ativ shader recipes 1` dan string `vitarecomp build <title> verify` ada di `libmain.so`.

## Isi APK (53 MB, 48 file)

| File | Ukuran | Fungsi |
|---|---|---|
| `lib/arm64-v8a/libmain.so` | 46 MB | 29.357 fungsi hasil terjemahan (`fn_81000000` dst.), runtime pengganti kernel/library Vita, renderer Vulkan + penerjemah shader GPU Vita (USSE → SPIR-V, kode turunan Vita3K) |
| `lib/arm64-v8a/libvitaimport.so` | 27 KB | Importer dump di HP: dekripsi dan gabungkan game dasar + update 1.02 (butuh `work.bin`) |
| `lib/arm64-v8a/libSDL3.so`, `libc++_shared.so` | | Jendela, input, audio |
| `libhook_impl.so`, `libmain_hook.so`, dll. | | libadrenotools (driver GPU custom, mis. Turnip) |
| `assets/runtime/game.img` | 5,9 MB | Image memori game (header `VRIM`, dimuat di `0x81000000`): kode ARM asli dan data game |
| `assets/runtime/libc.img`, `libfios2.img`, `libsceavplayer.img`, `libscemp4.img` | 1 MB total | Image modul sistem Sony (libc, FIOS I/O, pemutar video, MP4) |
| `assets/runtime/shaders.txt` | 55 KB | Daftar resep shader untuk prewarm agar tidak patah-patah |
| `assets/skins/buttons.png` | | Tombol sentuh |

Sebaran alamat fungsi: 26.119 di `0x81xxxxxx` (game), sisanya `0x88`–`0x8d` (modul Sony yang ikut
diterjemahkan).

Asset game (model, suara, video) **tidak** ada di APK. Pemain menyalin dump Vita ke `/sdcard/JStars/`
(`app/PCSE00595` + `patch/PCSE00595`), lalu app mendekripsi dan menyiapkannya (±2 GB).

## Catatan hukum penting

README rilisnya mengklaim "no game code", tetapi APK ini **membawa** `game.img` (kode dan data asli game)
dan image modul firmware Sony. Project Nativ sendiri sengaja tidak pernah membagikan bagian ini:
semuanya didekripsi dan di-recompile di komputer pemain dari salinannya sendiri. Jika Anda merilis
port, ikuti cara Nativ.

## Cara Project Nativ bekerja

```
firmware <PUP>     dekripsi file update firmware Sony (untuk modul libgxm, libc, dll.)
add <copy>         tambah game (PKG + lisensi) atau update
analyze <title>    cari semua fungsi game
recompile <title>  terjemahkan ARMv7 -> C
build <title>      compile menjadi program native
run <title>        main
```

Setiap game punya *pack* di `packs/<TitleID>/`:
- `pack.toml`: versi yang didukung (dicek dengan SHA-256 `eboot.bin.elf`), modul Sony yang dimuat,
  pengaturan;
- `hooks.c`: patch khusus game (widescreen, FPS, perbaikan bug);
- `shaders.txt`: resep shader.

Game resmi di Nativ: Killzone: Mercenary, Uncharted: Golden Abyss, Unit 13, Shovel Knight. Game lain
bisa dicoba sebagai "experimental": pack dibuat otomatis tanpa perbaikan khusus game.

## Contoh port Vita → Android yang kodenya terbuka

`ch1ppyone/jail-recomp` (Tokyo Ghoul: JAIL, `PCSG00615`) memakai Nativ dan punya folder `android/`
lengkap (Gradle app, `native/android_entry.c`, skrip build SDL3/FFmpeg untuk Android, installer PKG di
HP). Ini template terbaik untuk port Vita ke Android berikutnya.

## Langkah porting game Vita lain ke Android

1. Siapkan dari milik sendiri: dump game (PKG + lisensi/`work.bin`, atau folder hasil dump) dan file
   firmware `PSP2UPDAT.PUP`.
2. Jalankan pipeline Nativ di PC (macOS/Linux/Windows) sebagai game *experimental*:
   `firmware` → `add` → `analyze` → `recompile` → `build` → `run`.
3. Kalau sudah jalan di PC, buat pack sendiri: `pack.toml`, `hooks.c`, `shaders.txt`.
4. Bawa ke Android dengan meniru `jail-recomp/android`: NDK + SDL3 + Vulkan, kontrol sentuh, importer
   dump di HP, cache shader.

Perbandingan dengan Wii: CPU Vita (ARMv7) dan HP (ARM64) sama-sama ARM, Nativ sudah bisa mencoba game apa
pun secara otomatis, dan jalur ke Android sudah dibuktikan oleh JAIL dan J-Stars. Jadi port Vita
umumnya lebih mudah dimulai daripada Wii.
