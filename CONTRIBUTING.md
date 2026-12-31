# Panduan kontribusi

Bingung mulai dari mana? Cari issue berlabel [`good first issue`](https://github.com/search?q=org%3AOurCreativity+label%3A%22good+first+issue%22+is%3Aopen&type=issues), lalu tulis di komentarnya kalau kamu mau ambil.

Pertama kali kontribusi? Nggak apa-apa, ikuti urutan ini. Kalau repo yang kamu tuju punya `CONTRIBUTING.md` sendiri, pakai yang di sana.

1. Fork repo-nya, lalu clone hasil fork kamu.

   ```bash
   git clone https://github.com/USERNAME_KAMU/NAMA_REPO.git
   cd NAMA_REPO
   ```

2. Bikin branch baru.

   ```bash
   git checkout -b feat/nama-perubahan
   ```

3. Ubah kodenya, coba jalankan, lalu commit.

   ```bash
   git commit -m "feat: jelaskan perubahannya"
   ```

4. Push, lalu buka pull request di GitHub.

   ```bash
   git push origin feat/nama-perubahan
   ```

Di pull request, tulis apa yang berubah, alasannya, dan cara mencobanya.

## Awalan commit

| Awalan | Untuk |
|:--|:--|
| `feat` | Fitur baru |
| `fix` | Perbaikan bug |
| `docs` | Dokumentasi |
| `style` | Format kode |
| `refactor` | Merapikan kode tanpa mengubah hasilnya |
| `test` | Tes |
| `chore` | Perawatan lain |

Satu pull request cukup untuk satu perubahan.

## Setelah pull request dibuka

1. Maintainer repo itu otomatis diminta mereview.
2. Kalau ada yang perlu diubah, push lagi ke branch yang sama. Nggak perlu bikin pull request baru.
3. Setelah disetujui, semua commit digabung jadi satu waktu di-merge.

Pull request pertamamu yang di-merge bikin kamu bisa jadi [Kontributor](https://github.com/OurCreativity/.github/blob/main/PERAN.md).

Pakai bantuan AI? Boleh. Pastikan kamu sudah menjalankan kodenya dan bisa menjelaskan isinya waktu ditanya.

Dengan ikut di sini, kamu setuju dengan [kode etik](https://github.com/OurCreativity/.github/blob/main/CODE_OF_CONDUCT.md) kita.
