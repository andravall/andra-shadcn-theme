# Andra Shadcn Theme

Tema gelap lintas editor untuk **Visual Studio Code** dan **Orca**. Paletnya memakai latar charcoal dengan aksen lime, olive, oranye, ungu, dan cyan agar kode tetap jelas dalam sesi panjang.

> Rekonstruksi tidak resmi dari referensi visual. Warna dan konfigurasi disusun ulang secara manual dan bukan konfigurasi asli kreator.

![Preview tema VS Code](assets/preview.png)

## Pilih paket

| Platform | Folder | Cocok untuk |
| --- | --- | --- |
| Visual Studio Code | root proyek | Editor, sidebar, tab, terminal, dan syntax highlighting |
| Orca | `orca/` | Antarmuka Orca dan palet ANSI terminal |

## Instalasi VS Code

Build membutuhkan Node.js 22 atau lebih baru.

```sh
npm ci
npm run package
```

Pasang file `.vsix` yang dihasilkan melalui **Extensions: Install from VSIX...**. Setelah itu buka **Preferences: Color Theme** dan pilih **Andra Shadcn Theme (Unofficial Reconstruction)**.

## Instalasi Orca

Orca 1.4.246 atau lebih baru diperlukan.

```sh
cd orca
orca plugin validate . --json
orca plugin install "$PWD" --json
```

Buka **Settings → Appearance**, pilih **Andra Shadcn Theme**, lalu pilih tema terminal dengan nama sama. Jika plugin dinonaktifkan, aktifkan melalui **Settings → Plugins**.

## Palet utama

| Area | Warna |
| --- | --- |
| Editor | `#1E1E23` |
| Sidebar | `#2B2C39` |
| Activity Bar, Title Bar, Status Bar | `#22232D` |
| Lime | `#D7EF34` |
| Oranye | `#F6A66D` |
| Ungu | `#BF94E7` |
| Cyan | `#68D1F1` |

## Lisensi

MIT. Tema ini tidak menyertakan font, ikon file, keybindings, atau perubahan `settings.json` pengguna.
