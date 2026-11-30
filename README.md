# Sisi — landing page

Landing page statis berbasis Astro. Build Astro menghasilkan file ke `dist/`;
Docker menyajikan file tersebut melalui Nginx.

## Jalankan lokal dengan Docker

Atur `PUBLIC_INTEREST_URL` di `.env` untuk mengaktifkan CTA formulir. Lalu jalankan:

```sh
docker compose up --build -d
```

Buka [http://localhost:8088](http://localhost:8088). Port default hanya
terikat ke loopback host (`127.0.0.1:8088`), sehingga tidak mengambil port
reverse proxy VPS.

Jika port 8088 sudah dipakai, atur port alternatif di `.env`, misalnya:

```dotenv
SISI_WEB_PORT=127.0.0.1:8089
```

Setelah `PUBLIC_INTEREST_URL` berubah, bangun ulang image dan container agar
nilai variabel tertanam dalam halaman statis:

```sh
docker compose up --build -d
```

Jika URL kosong, halaman menampilkan “Pendaftaran minat belum dibuka.” dan
tidak menampilkan tombol CTA.

### Reverse proxy saat deploy

- Jika reverse proxy berjalan di host VPS, arahkan upstream ke port loopback
  yang dipetakan, misalnya `127.0.0.1:8088`.
- Jika reverse proxy berjalan di Docker, hubungkan kedua service ke jaringan
  Docker yang sama dan gunakan `sisi-web:80` sebagai upstream. Sesuaikan
  jaringan pada konfigurasi deployment; Compose ini tidak menetapkan jaringan
  eksternal.

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
│   └── favicon.svg
├── src
│   ├── assets
│   │   └── astro.svg
│   ├── components
│   │   └── Welcome.astro
│   ├── layouts
│   │   └── Layout.astro
│   └── pages
│       └── index.astro
└── package.json
```

To learn more about the folder structure of an Astro project, refer to [our guide on project structure](https://docs.astro.build/en/basics/project-structure/).

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).
