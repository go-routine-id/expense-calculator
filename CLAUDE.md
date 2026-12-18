# Aturan ngoding project

## Jangan pakai kontrol bawaan browser

Semua elemen interaktif harus dibuat dan digayakan sendiri lewat CSS, mengikuti desain aplikasi
(variabel warna, radius, dan font di `:root`). Tampilan bawaan browser tidak boleh muncul.

| Jangan | Pakai |
|---|---|
| `<select>` / `<option>` | `cselect()` + event `cschange` |
| `<input type="checkbox">` / radio polos | Saklar `.tgl` (input disembunyikan, tampilannya dari CSS) |
| `alert()`, `confirm()`, `prompt()` | `askConfirm()` dan kotak `.io-status` |
| `<input type="date">`, `month`, `color`, `range`, `number` | Input teks + `cselect()`, atau komponen baru ber-CSS |
| Tombol atau input file tanpa gaya | `.btn`; input file disembunyikan dan dipicu dari `.btn` |
| Atribut `title` sebagai tooltip | Tooltip ber-CSS, seperti `.fc-tip` |

- Pakai ulang komponen yang sudah ada sebelum membuat yang baru.
- Komponen kustom wajib tetap bisa dipakai lewat keyboard dan pembaca layar (role/aria, fokus terlihat),
  serta benar di tema terang, gelap, dan layar HP.
