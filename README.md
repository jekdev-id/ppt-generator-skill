# PPT Cepat (JSON → PPTX) — Agent Skill

> **English:** PowerPoint generator for AI agents: JSON outline to clean 16:9 PPTX (title, bullets, two columns, numbers, images, closing) + PDF preview. Instructions are in Bahasa Indonesia. Works with any AI agent that loads `SKILL.md` skill folders (Claude Code, OpenCode, and others). MIT licensed.

Skill untuk agen AI (format `SKILL.md`). Bagian dari koleksi skill **[JekDev](https://github.com/jekdev-id/JekDev)**.

## Gunanya

Skill agen AI: outline JSON jadi PPTX 16:9 rapi + PDF pratinjau, 4 tema warna.

## Fitur

- Tipe slide: poin, dua kolom, angka, gambar, penutup
- Speaker notes per slide
- 4 tema: navy, hijau, merah, abu
- Peringatan kalau lebih dari 6 poin per slide
- PDF pratinjau lewat LibreOffice

## Contoh pakai

Minta ke agen kamu, misalnya:

> Buatkan presentasi 8 slide dari materi ini dengan tema navy, lalu tunjukkan pratinjaunya.

Perintah yang dijalankan agen (dari dalam folder skill):

```sh
python scripts/buat_ppt.py outline.json hasil.pptx --tema navy
```

Detail lengkap ada di [`SKILL.md`](SKILL.md).

## Cara pasang

Nama folder sebaiknya sama dengan nama skill (`jasa_ppt_cepat`).

**Claude Code**

```sh
git clone https://github.com/jekdev-id/ppt-generator-skill.git ~/.claude/skills/jasa_ppt_cepat
```

Untuk satu proyek saja: clone ke `.claude/skills/jasa_ppt_cepat` di folder proyek.

**OpenCode / agen lain**

Clone atau salin folder ini ke folder skill yang dibaca agen kamu (mis. `~/.config/opencode/skills/jasa_ppt_cepat/`, atau folder skill di pengaturan agen), lalu mulai ulang agen.

## Dependensi

- python-pptx; LibreOffice (`soffice`) + Poppler (`pdftoppm`) untuk pratinjau

```sh
pip install python-pptx
```

## Struktur

```
jasa_ppt_cepat/
├── LICENSE
├── README.md
├── SKILL.md
├── scripts/buat_ppt.py
```

## Catatan

- Ini alat bantu: selalu periksa hasilnya sebelum dipakai atau dikirim.
- Tidak memakai layanan online/API berbayar.

## Lisensi

MIT — lihat [LICENSE](LICENSE). © 2026 JekDev.

Skill lain dari JekDev: https://github.com/jekdev-id/JekDev
