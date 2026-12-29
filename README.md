# Proyek Django Blog (Kelompok - LK 4.3)

Panduan singkat **Deployment ke PythonAnywhere (Modul 11)** untuk menjalankan proyek ini secara online.

## 1. Persiapan Lokal & Git
- Pastikan file `.gitignore` sudah mengabaikan folder virtual environment (`myenv/`), `db.sqlite3`, dan `__pycache__/`.
- Pastikan semua dependensi tercatat di `requirements.txt`.

## 2. Deployment di PythonAnywhere
1. Buat akun gratis (*Beginner*) di [PythonAnywhere](https://www.pythonanywhere.com/).
2. Buka menu **Account** -> **API Token** -> klik **Create a new API token**.
3. Kembali ke **Dashboard**, buka **$ Bash** pada bagian **Consoles**.
4. Jalankan perintah berikut:
   ```bash
   pip3.10 install --user pythonanywhere
 pa_autoconfigure_django.py --python=3.10 https://github.com/sasaa76/proyek-django43.git
git add README.md
git commit -m "docs: merapikan penutup blok kode di README.md"
git push origin feature/modul-11