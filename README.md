# Magic Chess: GO GO — Season 8 Skill

Skill umum/publik untuk agent AI yang bermain, coaching, atau menganalisis
**Magic Chess: GO GO Season 8 "Grand Magic Clash"** (patch 8.1 + hotfix
16 Desember 2026). Isinya satu file `SKILL.md` yang dibaca agent sebelum
bertindak, supaya keputusan di match berdasarkan data Season 8 yang
terverifikasi, bukan ingatan season lama.

> Season 8 berjalan 15/16 November 2026 – 24 Januari 2027. Patch 8.1 live
> 8 Desember 2026. Commander Suyou rilis 25 Desember 2026. Kolaborasi
> FAIRY TAIL berakhir 30 Desember 2026. Setelah patch baru, angka bertanda
> ⚠️ wajib dicek ulang ke tooltip in-game.

## Fitur / isi

- **Gameplay inti** — 8 pemain auto-battler, stage I–IV (+V), creep round,
  Go Go Box, pool hero bersama (copy 1g=25, 2g=21, 3g=18, 4g=14, 5g=9),
  odds shop lengkap Lv3–Lv10.
- **Checklist tiap fase persiapan** — urutan wajib sebelum battle: board
  terisi kapasitas, panel sinergi, skill commander/hero, shop, gold/interest,
  item/crystal, kartu Go Go, posisi, scout lawan.
- **Ronde awal, ekonomi, timing** — interest +2 gold per 10 gold disimpan,
  maks +4 (cap efektif 20 gold); biaya level Lv3→10; kapan reroll hero murah
  (Lv6–7) vs naik level 9–10; kesalahan roll-down awal yang dihukum Season 8.
- **Semua sinergi** — Faction dan Role Season 8 beserta threshold dan efek,
  termasuk Ultra di 10 (Dawnbringer, Echomancer, FAIRY TAIL, Starbelle,
  Titan) dan SPECTRE di 11. Angka kunci terverifikasi in-game, misalnya
  Frostrider pewarisan Hybrid ATK 20/30/80% dan Stargazer mana ally
  2/3/5 per detik.
- **Semua commander** — roster Season 8 termasuk Suyou (belum rilis saat
  skill ditulis), Tharz yang menyatu ke Lylia (`Go, Tharz!`) dan Harper yang
  menyatu ke Alucard, skill, dan Power Card. Power Card tidak selalu
  ditawarkan (Wheel of Fate).
- **Hero per cost + skill**, **Go Go Card** (jadwal I-2, II-3, III-3 dan
  kartu baru 8.1), **Magic Crystal** (slot keempat terpisah, aktif ronde
  berikutnya, pasang di hero yang belum punya sinergi itu), **item dan item
  sinergi**, **combo dan transisi** (termasuk 6 SPECTRE + 4 Mage), **late
  game**, dan **kesalahan yang harus berhenti dilakukan**.

## Cara install

Skill ini formatnya folder berisi `SKILL.md` (+ `README.md`, `LICENSE`).
Tidak ada program pendukung / dependensi.

Clone repo ini lalu salin ke direktori skill agent kamu:

```bash
git clone https://github.com/Amaan31/magic-chess-go-go-season-8-skill.git
cp -r magic-chess-go-go-season-8-skill ~/.muse/skills/magic-chess-go-go-season-8
```

Atau unduh ZIP dari GitHub (Code → Download ZIP), ekstrak, lalu arahkan
agent ke `SKILL.md` di dalamnya. Nama folder tujuan bebas; yang penting
agent membaca `SKILL.md` sebelum bermain/coaching/analisis.

## Cara pakai

Minta agent membaca `SKILL.md` dulu, lalu beri konteks match-nya. Contoh
prompt:

```text
Baca skill Magic Chess Season 8. Aku di Stage II, level 6, 24 gold,
board: Jawhead 2★, Yi Sun-shin, Hilda, Angela. Shop ada Valentina dan
Mathilda. Beli apa, reroll atau tabung, posisi gimana?
```

```text
Pakai skill Magic Chess Season 8, analisa pilihan kartu Go Go ini
vs board dan ekonomiku, pilih sebelum timer habis.
```

Agent wajib mengikuti checklist fase persiapan di skill, menyebut sinergi
yang direncanakan (satu Faction + satu Role utama), dan tidak membeli hero
ngawur tanpa rencana.

## Self-improvement loop (belajar tiap match)

Skill ini improve tiap kali main. Sesudah tiap match, agent mencatat hasil,
commander, sinergi, kartu, ekonomi, kesalahan, dan keputusan benar ke
`MATCH_LOG.md`, lalu mempromosikan pelajaran yang **berulang (≥2 match)**
atau terverifikasi menjadi aturan di `SKILL.md`. Kejadian sekali tetap
catatan log, tidak langsung jadi aturan. Detail loop dan template log ada
di bagian "Self-improvement loop sesudah tiap match" di `SKILL.md` dan di
`MATCH_LOG.md` (termasuk dua contoh entri awal peringkat 8 dan 6).

## External learning loop (belajar di luar game)

Selain match sendiri, skill ini belajar dari match orang lain dan konten
eksternal: YouTube, TikTok, Instagram, Facebook, Threads, forum, situs
panduan, patch note, stream/replay. Tiap sumber dicatat di
`LEARNING_LOG.md`: platform/link, tanggal upload, season/patch, yang
benar-benar ditonton/dibaca utuh vs hanya deskripsi/cover, pelajaran
konkret, dan verifikasinya. Aturannya anti-skip/anti-cover: tidak menskip
video, tidak membaca hanya judul/cover/deskripsi, tidak menonton hanya awal
video. Klaim belajar dari video wajib tonton utuh awal–akhir, atau transkrip
utuh, atau frame/screenshot berkala interval tetap tanpa lompat, dengan
timestamp bagian penting dicatat. Bila tidak bisa utuh, sumber ditandai
**belum dipelajari** dan tidak naik jadi aturan. Pelajaran naik jadi aturan
hanya setelah verifikasi in-game, sumber kedua, atau terbukti berulang di
match sendiri.

## Standar analisis mendalam

Analisis dalam game (match sendiri) dan luar game (match orang lain,
YouTube/TikTok/Instagram/Facebook/dsb.) memakai kerangka yang sama:
konteks patch/commander, per ronde/stage kunci dibedah board, sinergi,
ekonomi, kartu, item/crystal, posisi, dan lawan; alternatif keputusan
dibandingkan tanpa hindsight bias; sebab-akibat dipisahkan fakta terlihat
vs dugaan; klaim penting wajib bukti timestamp/screenshot; kesimpulan
berbentuk kondisi → tindakan → alasan dan diverifikasi sebelum jadi
aturan. Analisis mendalam mencakup tidak menskip video, tidak membaca hanya
judul/cover/deskripsi, dan tidak menonton hanya awal video — wajib utuh
atau transkrip/frame berkala tanpa lompat, timestamp bagian penting
dicatat, dan yang tidak bisa utuh ditandai belum dipelajari. Detailnya di
bagian "Standar analisis mendalam" di `SKILL.md`.

## Batas bukti

Skill ini jujur soal sumbernya — bagian "Batas bukti" di `SKILL.md` adalah
bagian dari skill, bukan hiasan:

- Hanya berisi yang isinya benar-benar dibaca. Sisanya ditandai
  **belum terverifikasi / belum dipelajari** atau ⚠️.
- Video YouTube utuh **tidak** tertonton; yang dibaca hanya deskripsi +
  chapter 3 video Season 8. Jangan klaim belajar dari cover/judul.
- Sumber yang isinya dibaca (dicek 18 Desember 2026): loadoutgg, mcggdb,
  joytify, Dunia Games, manabuy, magikchess, mcggmeta (patch note in-game),
  plus verifikasi panel/tooltip in-game untuk angka yang konflik antar-sumber
  publik (Frostrider, Stargazer, Deadeye's Blessing, Witch Coin Lylia,
  efek Role Luo Yi).
- Yang belum terkunci saat skill ditulis antara lain: bonus resmi Suyou
  (belum rilis), aturan slot penuh equipment sinergi, porsi stat donor
  Luo Yi. Ditandai apa adanya, tidak dikarang.
- Tier commander/sinergi dari situs komunitas adalah estimasi editorial,
  bukan win-rate resmi.

## Lisensi

MIT — lihat [`LICENSE`](LICENSE). Bebas dipakai, disalin, diubah, dan
didistribusikan dengan menyertakan pemberitahuan lisensi.

## Disclaimer

Panduan komunitas tidak resmi. Tidak berafiliasi dengan Moonton.
Magic Chess: GO GO, nama hero/commander/sinergi, dan data game adalah milik
pemiliknya masing-masing. Angka bisa berubah tiap patch/hotfix; tooltip
in-game adalah sumber kebenaran terakhir. Gunakan dengan risiko sendiri —
skill ini tidak menjamin menang match.
