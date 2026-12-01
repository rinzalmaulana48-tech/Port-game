# Port-game

Repo ini memuat [Craft Anything](https://github.com/storytold/craft-anything) sebagai git submodule
di folder `craft-anything/` (versi 0.7.0).

## Apa itu Craft Anything?

Craft Anything adalah mesin open-source (100% Rust) untuk **mempelajari cara kerja sebuah website,
aplikasi, atau game, lalu menyuruh AI membuat versi Anda sendiri**. Alurnya empat langkah:

1. **Study** – memeriksa target (halaman di berbagai lebar layar, kode, file, cara berjalan).
2. **Build** – coding agent (utamanya Claude Code) membuat proyek baru dengan bahasa/engine yang
   Anda minta (mis. Rust, Godot, Unity, Unreal).
3. **Check** – hasil dibandingkan dengan aslinya dan dicatat bagian yang belum cocok.
4. **Ready** – hasil bisa dibuka/dimainkan, atau diminta revisi.

Mode kerja:

- **Clean room** (default): hanya memakai yang terlihat (screenshot, teks, layout, warna); kode asli
  tidak dibaca.
- **Deep**: semua alat dipakai (decompiler, disassembler, Ghidra bila terpasang) untuk pemakaian
  pribadi.

Isi utama: aplikasi desktop (egui), CLI `craft-anything-cli`, dan server MCP dengan ±320 alat
reverse-engineering (program native, .NET, Java, Android, website, firmware, file game, dll).

Status: **early alpha**. Gunakan hanya pada software yang Anda miliki atau boleh diperiksa.

## Cara pakai

```sh
# clone repo ini beserta submodule
git clone --recurse-submodules <url-repo-ini>
# atau jika sudah ter-clone:
git submodule update --init

cd craft-anything
cargo run --release -p craft-anything          # aplikasi desktop (butuh Rust 1.97+)
cargo install --path apps/craft-anything-cli   # CLI
craft-anything-cli doctor                      # cek instalasi & coding agent
craft-anything-cli rebuild - "A snake game in Rust" --rounds 1
```

Di Debian/Ubuntu, aplikasi desktop juga butuh:

```sh
sudo apt-get install build-essential libxkbcommon-dev libxkbcommon-x11-0 libwayland-dev \
  libx11-dev libxrandr-dev libxi-dev libgl1-mesa-dev libgtk-3-dev
```

Update ke versi upstream terbaru:

```sh
git submodule update --remote craft-anything
```
