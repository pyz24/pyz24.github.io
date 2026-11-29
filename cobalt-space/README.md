---
title: cobalt
emoji: ⬇️
colorFrom: blue
colorTo: green
sdk: docker
app_port: 7860
pinned: false
---

# cobalt — instance sendiri di Hugging Face Spaces

**Status: paket siap, belum di-deploy.** Deployment menunggu akun Hugging Face.

## Kenapa paket ini dibuat

Sitekey Turnstile milik node publik imput.net (`0x4AAAAAAAhUvTuTxLs2HYH4`) terkunci domain: saat diuji langsung dari origin `https://pyz24.github.io` pada 29 November 2026, widget Turnstile selalu galat ("Tidak dapat terhubung ke situs web", dua kali, setelah muat ulang juga), sehingga tidak pernah ada token, tidak ada JWT dari `POST /session`, dan tidak ada unduhan yang bisa diuji. Sebagai kontrol, widget Turnstile dengan sitekey uji Cloudflare di halaman dan origin yang sama berhasil dan memberi token — jadi galatnya khusus untuk sitekey imput.net, bukan karena Turnstile diblokir di browser ini.

Karena itu, halaman di GitHub Pages tidak bisa memakai node `sunny.imput.net` / `blossom.imput.net`. Jalan keluarnya: jalankan instance cobalt sendiri di Hugging Face Spaces. Instance sendiri tidak memakai Turnstile imput.net, jadi halaman `pyz24.github.io` bisa memanggilnya langsung.

## Isi paket

- `Dockerfile` — `FROM ghcr.io/imputnet/cobalt:latest`, `ENV API_PORT=7860`, `EXPOSE 7860`.
- `README.md` ini — frontmatter Hugging Face (`sdk: docker`, `app_port: 7860`).

## Cara deploy (setelah akun Hugging Face ada)

1. Buat akun di [huggingface.co](https://huggingface.co) — kartu pendaftaran sudah ada di chat pengguna, selesaikan pendaftaran itu dulu.
2. Buat Space baru: **New Space**, beri nama misalnya `cobalt`, pilih SDK **Docker**.
3. Unggah isi folder `cobalt-space/` ini (`Dockerfile` + `README.md`) sebagai file Space, atau push lewat git ke repositori Space tersebut.
4. Tunggu build selesai. Space berjalan di port 7860.
5. Setelah Space hidup, buka URL Space dan cek `GET /` — harus menampilkan JSON `{"cobalt":{"version": ...}}`.
6. Atur variabel `API_URL` di **Space Settings → Variables** ke URL Space itu sendiri, misalnya `https://<nama-pengguna>-cobalt.hf.space/` — cobalt mewajibkan `API_URL` (lihat `docs/api-env-variables.md` di repositori cobalt). Restart Space bila perlu.
7. Uji end-to-end: `POST` ke Space dengan body `{"url":"https://www.youtube.com/watch?v=dQw4w9WgXcQ","videoQuality":"720","downloadMode":"auto"}` — harus mengembalikan status `tunnel` / `redirect` / `picker`, tanpa Turnstile dan tanpa JWT.
8. Setelah uji itu berhasil, baru buat halaman `cobalt/index.html` di repositori ini yang memanggil URL Space tersebut, lalu uji live di `https://pyz24.github.io/cobalt/` dengan video yang sama. Jangan commit halaman itu sebelum uji unduhan berhasil.

## Catatan keamanan

- Instance ini sengaja **tidak** mengaktifkan Turnstile maupun API key, supaya halaman GitHub Pages bisa memanggilnya langsung (`CORS_WILDCARD` default `1`). Artinya, siapa pun yang tahu URL Space bisa memakainya. Bila nanti ingin membatasi, aktifkan `API_AUTH_REQUIRED` + `API_KEY_URL`, atau Turnstile dengan sitekey/secret milik sendiri (ketiga variabel `TURNSTILE_SITEKEY`, `TURNSTILE_SECRET`, dan `JWT_SECRET` harus diisi bersamaan) — dan sesuaikan halaman depannya.
- Jangan menaruh secret apa pun di file ini.

## Referensi

- cobalt: <https://github.com/imputnet/cobalt>
- Dokumentasi API: <https://github.com/imputnet/cobalt/blob/main/docs/api.md>
- Variabel lingkungan: <https://github.com/imputnet/cobalt/blob/main/docs/api-env-variables.md>
