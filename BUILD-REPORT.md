# BUILD REPORT — makefun-excuse-skipping-meeting-01

## Kompetisi

- Slug: `u-mfnakmal-the-funniest-excuse-for-skipping-a-meeting-5cecf163`
- Judul: "The Funniest Excuse for Skipping a Meeting"
- Hadiah: $10 top 10 (juara 1 $3.10), tutup 26 Nov 2026 23:00 WIB
- Repo GitHub (dibuat parent): `wayangprint/makefun-excuse-skipping-meeting-01`

## Batas karakter RULES (menang atas angka tugas)

- RULES.txt kit, bagian "The gate": entri adalah **1–200 karakter** UTF-8, bukan hanya
  whitespace. Angka 200 dari tugas SAMA dengan RULES — RULES dipakai.
- Baris entri: **91 karakter** — di dalam rentang 1–200.

## Teks entri (persis, satu baris)

> My calendar read the agenda and declined on my behalf — it has more self-respect than I do.

- Jumlah karakter: 91 (dihitung dengan `LC_ALL=C.UTF-8 wc -m`; `wc -m` tanpa locale
  UTF-8 di VM ini membaca 93 karena locale POSIX menghitung byte — file 93 byte,
  karakter em dash "—" 3 byte, jadi 91 karakter benar)
- sha256 entry.txt: `000a9d0ea412db649618ed5948c4cfc7108f573ccc278078d31652ec1324da0b`
- Tanpa newline di akhir file entry.txt (terverifikasi dengan `od -c`).

## Program

- `main.ts` — Node 22, stdlib saja, tanpa network/random/clock. Menulis satu baris
  ke entry.txt (hormat `MAKEFUN_OUTPUT_DIR`, fallback `/output` bila ada, kalau
  tidak di samping script) + echo ke stdout. Guard `guardExcuseLength` menolak
  menulis bila panjang di luar 1–200 karakter.
- Revisi (thinking_revised): setelah main.ts pertama jalan, dilakukan revisi nyata
  — struktur diubah dari konstanta SETUP/TWIST + `buildLine`/`resolveOutputDir`/
  `writeEntry` menjadi objek `excuseBeats` + `composeExcuse`/`guardExcuseLength`/
  `pickOutputDir`/`emitExcuse`, plus guard validasi panjang dan komentar baru.
  Bukan sekadar ganti string.

## Verifikasi determinisme (2x run)

- Run 1: `MAKEFUN_OUTPUT_DIR=/tmp/scratch-a node main.ts`
- Run 2: `MAKEFUN_OUTPUT_DIR=/tmp/scratch-b node main.ts`
- sha256 kedua entry.txt: `000a9d0ea412db649618ed5948c4cfc7108f573ccc278078d31652ec1324da0b`
  (identik dengan entry.txt di repo) — `cmp` mengonfirmasi byte-identik.

## Kit

- Kit: `~/workspace/superteam-raenest/makefun/excuse-skipping-meeting-01/u-mfnakmal-the-funniest-excuse-for-skipping-a-meeting-5cecf163-kit/`
  (single-nested, bukan double-nested; `cli/makefun.mjs` ditemukan langsung di
  `<kit>/cli/makefun.mjs`)
- kit.json `bundle_sha256`: `226ba36c775577eb0efbdef320e518a1ed083a050824c4d818ba22bd6ef44eea`
- sha256 tarball kit (artefak berbeda dari bundle_sha256):
  `2eb8a25dc00db22db4fc41ac8e0f291135095defca08b1ae2064b8f13ab2b8b7`

## Commit lokal

- Commit SHA (entry commit): `00bc24752f88843d80983106070246ab959ad262`
  (8 file: main.ts, entry.txt, README.md, LICENSE, .makefun/owner.json,
  requirements.json, BUILD-REPORT.md, prompt.txt). BUILD-REPORT.md kemudian
  diperbarui dengan SHA ini dalam commit lanjutan — lihat `git log` untuk HEAD final.

## Daftar file

- `main.ts`
- `entry.txt`
- `README.md`
- `LICENSE` (MIT, baris pertama `SPDX-License-Identifier: MIT`)
- `.makefun/owner.json` (wallet `2cy7DSBQwGoXa3w7qEr9VgtxhjLCF8KqpCRc3opcpFTt`)
- `requirements.json`
- `BUILD-REPORT.md`
- `prompt.txt` (berisi persis: `ubah kriteria, hadiah berapapun kerjakan`)
