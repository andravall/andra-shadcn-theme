# Changelog

## 1.0.0

- Finalisasi identitas paket `andra-local.andra-shadcn-theme`, ikon AS Monogram, dokumentasi instalasi dan distribusi VSIX lokal.
- Mempertahankan seluruh warna UI, syntax, dan semantic dari kandidat 0.1.8. Smoke macOS pada Explorer, Activity Bar, tab, terminal, JavaScript/JSONC dan outline fokus keyboard lulus. Notebook sintetis dasar dan sepuluh bahasa telah diperiksa pada kandidat sebelumnya; seluruh state interaksi dan OS lain tidak diklaim teruji.

## 0.1.8 - kandidat verifikasi akhir

- Mencerahkan hanya komentar TextMate dan semantic token dari `#777B85` ke `#858995`. Kontras terhadap editor `#1E1E23` terhitung 4,75:1; warna lain tetap.

## 0.1.7 - kandidat finalisasi

- Menambahkan ikon AS Monogram Minimal PNG 256 × 256 dan mendaftarkannya di manifest; ikon terlihat di daftar dan halaman detail Extensions pada profil uji macOS.
- Menyusun ulang README dan menyimpan preview sintetis di source saja; README paket tidak memuat tautan gambar ke repository Private. Warna tema tetap identik dengan 0.1.6; 1.0.0 belum dirilis karena audit belum lengkap dan kontras komentar belum memenuhi acuan 4,5:1.

## 0.1.6 - kandidat

- Mengoreksi 0.1.5: referensi warna yang benar adalah `activityBar.background` `#22232D`, bukan sidebar. `titleBar.activeBackground`, `titleBar.inactiveBackground`, `statusBar.background`, dan `statusBar.noFolderBackground` kini `#22232D`.
- `modernUI.shellBackground` tidak diubah: bawaan VS Code 1.144 menurunkannya dari `titleBar.activeBackground`, sehingga mengikuti otomatis.
- `editorGroupHeader.tabsBackground` dan `commandCenter.background` tetap `#2B2C39` dari 0.1.5 dan tidak disentuh di versi ini.

## 0.1.5 - kandidat

- Menyamakan `titleBar.activeBackground`, `titleBar.inactiveBackground`, `statusBar.background`, `statusBar.noFolderBackground`, `editorGroupHeader.tabsBackground`, dan `commandCenter.background` dengan sidebar `#2B2C39`.
- Menambahkan `commandCenter.background`; warna lain, termasuk `statusBar.debuggingBackground`, tidak berubah.

## 0.1.4 - kandidat

- Mengganti lima background list hover, selection, dan focus dari hitam pekat menjadi charcoal solid; teks lime dan warna lain tidak berubah.

## 0.1.3 - 2026-10-29

- Mengubah background hover, selection aktif/nonaktif, dan fokus list/tree menjadi hitam solid; teks hover, selection, dan fokus menjadi lime.
- Warna `list.*` berlaku juga pada list/tree VS Code lain, bukan hanya Explorer dan Open Editors. Tombol, badge, Git decorations, dan sintaks tetap.

## 0.1.2 - 2026-10-29

- Menjaga ikon Activity Bar hijau zaitun ketika hover dalam UI modern.
- Mengubah hanya background breadcrumb menjadi hitam `#000000`.

## 0.1.1 - 2026-10-29

- Menyamakan ikon Activity Bar aktif, ikon nonaktif, dan border aktif ke `#7A844B`, termasuk ikon aktif pada UI modern VS Code, tanpa mengubah background, badge, atau sintaks.

## 0.1.0 - 2026-10-29

- Memindahkan rekonstruksi warna dari ZIP awal ke ekstensi tema mandiri.
- Mempertahankan 177 warna UI dan aturan TextMate serta semantic token rekonstruksi; menghapus cakupan TextMate yang menimpa token lebih spesifik.
- Menambahkan manifest, petunjuk instalasi dan distribusi VSIX lokal.
