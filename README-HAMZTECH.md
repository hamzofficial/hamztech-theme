# HamzTech Theme (fork/modifikasi)

Tema ini merupakan modifikasi dari `alfathzero/pterodactyl-theme` tag `v1.0.7`.

## Perubahan HamzTech
- Identitas repository installer diarahkan ke `USERNAME/hamztech-theme`.
- Aksen visual CSS diarahkan ke palet ungu.
- Aksen dekoratif cyan/pink pada background glass diganti dengan variasi ungu.
- Komponen dan fitur upstream dipertahankan sejauh tidak perlu diubah untuk branding/palet.

## Fitur upstream yang ikut dipertahankan
Tema ini membawa seluruh source dari arsip upstream yang diberikan, termasuk installer tema utama, Chat Room, musik, leaderboard, widgets, profile, admin patch, uninstallers, assets, templates, dan backend terkait.

## Instalasi
Setelah mengunggah isi repository ke GitHub `USERNAME/hamztech-theme`, jalankan:

```bash
curl -fsSL https://raw.githubusercontent.com/USERNAME/hamztech-theme/main/quick-install.sh | sudo bash -s -- --chat
```

Untuk menjalankan installer dengan konfirmasi otomatis, gunakan `--yes`:

```bash
curl -fsSL https://raw.githubusercontent.com/USERNAME/hamztech-theme/main/quick-install.sh | sudo bash -s -- --chat --yes
```

Sebelum dipakai, ganti `USERNAME` pada `quick-install.sh`, `quick-uninstall.sh`, dan README dengan username GitHub pemilik repository.

## Kredit dan lisensi
Source upstream disertakan dengan lisensi MIT. File `LICENSE` asli dipertahankan. Hak cipta dan pemberitahuan lisensi upstream wajib tetap disertakan pada distribusi turunan. Modifikasi HamzTech tidak menghapus atribusi pembuat asli.

## Catatan username
Nama akun seperti username di navbar/profil berasal dari akun pengguna Pterodactyl yang sedang login (data aplikasi), bukan string branding tema. Untuk menggantinya, ubah username akun melalui pengaturan/admin Pterodactyl; jangan mengganti string dinamis pada template.
