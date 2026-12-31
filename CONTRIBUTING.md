# Panduan kontribusi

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

Satu pull request cukup untuk satu perubahan. Saling menghargai waktu diskusi, ya.
