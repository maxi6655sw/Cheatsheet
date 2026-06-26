# Cheatsheet
file cheatsheet

**Langkah-langkah push ke github jika sudah Connect githubnya**
1. git status
2. git add .
3. git status
4. git commit -m "update projek"
5. git push origin main
Note: pastikan .env tidak masuk. selalu cek di git status

**Langkah-langkah push ke github jika belum konek**
1. buat repositori terlebih dahulu (jika sudah pastikan agar 'add readme', 'gitignore', 'licencse' tidak ada dilokal, kalau ada nanti bentrok
2. salin url repo (cth: https://github.com/username/nama-repo.git)
3. git remote -v (untuk mengecek konek gak kereponya)
4. git remote add origin https://github.com/username/nama-repo.git
5. cek lagi pakai git remote -v
6. git push -u origin main 
