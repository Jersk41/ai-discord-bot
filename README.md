# ai-discord-bot

Bot Discord berbasis TypeScript (discord.js v14). Bot menjawab pertanyaan lewat model bahasa yang dilayani Hugging Face Inference API, membacakan teks di voice channel (TTS), dan menyaring kata kasar sebelum teks dibacakan. Persona bot ("Lia") dan sebagian teks balasan ditulis dalam bahasa Inggris atau Indonesia langsung di kode.

## Fitur

Perintah slash (didefinisikan di `src/commands/`):

| Perintah | Fungsi |
| --- | --- |
| `/chat message [model]` | Mengirim pertanyaan ke model chat Hugging Face. Pilihan model: `phi3` (`microsoft/Phi-3-mini-4k-instruct`, default) dan `seallm` (`SeaLLMs/SeaLLMs-v3-1.5B-Chat`). |
| `/join` | Bot masuk ke voice channel pengguna. |
| `/leave` | Bot keluar dari voice channel. |
| `/tts message [language]` | Mengubah teks menjadi suara dan memutarnya di voice channel. Bahasa: `id-ID` (default), `en-US`, `su-ID`, `jv-ID`. Pesan masuk antrean per server. |
| `/invite` | Menampilkan tautan undangan bot. |
| `/ping` | Balasan uji. Mengembalikan "Secret Pong" bila `ENV=dev`, selain itu "Pong!". |

Selain perintah slash:

- Pesan yang me-mention bot atau membalas pesan bot diteruskan ke model `phi3`. Teks pengguna lebih dulu diterjemahkan ke bahasa Inggris dengan model `Helsinki-NLP/opus-mt-mul-en`, lalu jawaban diminta dalam format JSON (`src/messageHandler.ts`).
- Filter kata (`src/utils/filter.ts`): sebelum TTS, teks dibersihkan (URL dan emoji dibuang, kata slang diganti padanannya) lalu dicek terhadap daftar kata kasar di `src/utils/wordlists.json`. Jika ada kata kasar, TTS ditolak.
- TTS memakai `google-tts-api`, yang mengambil audio dari endpoint Google Translate (bukan API resmi berbayar). File audio sementara ditulis ke `/tmp/dcbot/tts/` dan dihapus setelah diputar.

## Prasyarat

- Node.js (CI memakai versi 22) dan npm.
- Aplikasi bot Discord dengan token. Intent `Message Content` (privileged) harus diaktifkan di Developer Portal karena bot membaca isi pesan.
- Token akses Hugging Face untuk Inference API.

## Menjalankan

```sh
npm ci
cp .env.example .env   # lalu isi nilainya
npm run dev            # mode pengembangan (nodemon + ts-node)
```

Untuk menjalankan hasil build:

```sh
npm start              # menjalankan `npm run build`, lalu `node dist/src/index.js`
```

## Variabel lingkungan

Dibaca dari `.env` (via `dotenv`). Contoh ada di `.env.example`.

| Variabel | Wajib | Keterangan |
| --- | --- | --- |
| `DISCORD_TOKEN` | ya | Token bot untuk klien REST (pendaftaran perintah). Aplikasi berhenti saat start jika kosong. |
| `BOT_TOKEN` | ya | Token bot untuk `client.login`. Tidak divalidasi saat start; bila kosong, login gagal dan hanya dicatat di log. |
| `DISCORD_CLIENT_ID` | ya | Application/client ID. Dipakai untuk pendaftaran perintah dan tautan `/invite`. |
| `DISCORD_GUILD_ID` | ya | ID server untuk pendaftaran perintah pada mode `dev`. Aplikasi berhenti saat start jika kosong. |
| `HF_TOKEN` | disarankan | Token Hugging Face. Tidak divalidasi saat start. |
| `ENV` | tidak | `dev` (default) atau `prod`. Pada `prod`, log level `info` dan ditulis juga ke `logs/error.log` dan `logs/combined.log`, serta perintah didaftarkan global. |

Catatan: `DISCORD_TOKEN` dan `BOT_TOKEN` adalah dua nama untuk hal yang sama dan keduanya saat ini harus diisi dengan token yang sama (lihat `src/index.ts`).

## Mendaftarkan perintah

Ada dua jalur:

1. Otomatis saat bot start (`src/index.ts`): pada `ENV=dev` perintah didaftarkan ke server `DISCORD_GUILD_ID`; pada `ENV=prod` didaftarkan global.
2. Manual: `npm run deploy:command` (`src/register.ts`). Skrip ini selalu mendaftarkan perintah secara global dan butuh `DISCORD_TOKEN`, `DISCORD_CLIENT_ID`, dan `DISCORD_GUILD_ID`.

Perintah global bisa butuh waktu untuk muncul di Discord; perintah per server muncul lebih cepat.

## Tes dan lint

```sh
npm run lint
npm test
npm run build
```

- `tests/filter.test.ts`: tes unit filter kata dan penggantian slang; berjalan offline.
- `tests/tts.test.ts`: memanggil endpoint Google Translate sungguhan untuk membuat audio, sehingga butuh akses internet dan bisa gagal bila endpoint membatasi permintaan.

## Masalah yang diketahui

Ditemukan saat menulis dokumentasi ini; belum diperbaiki karena di luar lingkup perapian:

- `/chat` membaca `options.question`, padahal opsinya bernama `message` (`src/commands/chat.ts`), sehingga isi pertanyaan tidak terkirim ke model.
- `/join` memanggil `interaction.reply` setelah `deferReply` pada beberapa jalur galat (`src/commands/voice.ts`).
- `/join` dan `/leave` memakai satu variabel `connection` tingkat modul di `voice.ts`, sehingga tidak aman untuk banyak server sekaligus.
- `package.json` mengisi `main` dengan `index.js`, padahal hasil build ada di `dist/src/index.js`.

## Struktur

```
src/index.ts          titik masuk, klien Discord, pendaftaran perintah saat start
src/register.ts       skrip pendaftaran perintah manual
src/commands/         perintah slash
src/events/           penangan event (interactionCreate, messageCreate)
src/messageHandler.ts balasan untuk mention/reply
src/utils/            filter, logger, inferensi Hugging Face, terjemahan, helper voice
tests/                tes jest
```

## Lisensi

MIT. Lihat `LICENSE`.
