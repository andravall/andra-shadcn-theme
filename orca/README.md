# Andra Shadcn Theme untuk Orca

Tema gelap untuk Orca 1.4.246 ke atas, diadaptasi dari Andra Shadcn Theme untuk VS Code. Plugin berisi palet antarmuka, aturan syntax highlighting TextMate, dan palet ANSI terminal. Pemetaan antarmuka mengikuti token warna Orca. Aturan semantic highlighting khusus VS Code tidak ikut dibawa.

## Pasang dan aktifkan

1. Dari folder ini, jalankan perintah berikut di terminal.

   ```sh
   orca plugin install "$PWD" --json
   ```

2. Di Orca, buka **Settings → Appearance** dan pilih **Andra Shadcn Theme**. Pilih nama yang sama di pemilih tema terminal untuk memakai palet ANSI-nya.

Jika Orca melaporkan `plugin_system_disabled`, aktifkan plugin di **Settings → Plugins**, lalu ulangi instalasi.

## Validasi

```sh
orca plugin validate . --json
```
