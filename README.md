NAMA : MOHAMAD ALFATIR ANGE
NIM  :05301425082
MATKUL: SISTEM OPERASI

# 💻 Project 4 – System Health Check (CMD)

## 🎯 Tujuan
Melakukan pemeriksaan kesehatan sistem komputer menggunakan perintah-perintah CMD dan menyimpan laporan secara otomatis ke dalam folder khusus.

Project ini mencakup:
- Cek informasi sistem
- Cek kesehatan disk
- Cek proses yang sedang berjalan
- Menyimpan semuanya ke laporan teks

---

# 🟦 1. Membuat Folder Laporan
Script akan menyimpan hasil ke:

C:\SystemReport

Jika folder tidak ada, script akan membuatnya.

---

# 🟦 2. Membuat Script System Health Check

Buka *Notepad*, lalu masukkan script berikut:

```bat
@echo off

:: Membuat folder laporan jika belum ada
if not exist C:\SystemReport mkdir C:\SystemReport

echo ============================
echo   SYSTEM HEALTH CHECK START
echo ============================

echo.
echo --- Mengambil System Info ---
systeminfo > C:\SystemReport\systeminfo.txt

echo.
echo --- Mengecek Disk C ---
chkdsk C: > C:\SystemReport\diskcheck.txt

echo.
echo --- Mengambil Daftar Proses ---
tasklist > C:\SystemReport\tasklist.txt

echo.
echo ============================
echo    LAPORAN BERHASIL DIBUAT
echo     Lokasi: C:\SystemReport
echo ============================
pause

Simpan sebagai:

healthcheck.bat


---

🟦 3. Menjalankan Script

Di CMD jalankan:

C:\healthcheck.bat

Hasil laporan akan tersimpan dalam bentuk:

systeminfo.txt
diskcheck.txt
tasklist.txt


---

🟦 4. Penjelasan Perintah

Perintah	Fungsi

systeminfo	Menampilkan detail OS dan hardware
chkdsk C:	Mengecek kondisi disk C
tasklist	Menampilkan proses yang sedang berjalan
>	Merekam output ke file



---

🟩 5. (Opsional) Menjadwalkan Setiap 2 Hari Sekali

Melalui Task Scheduler:

1. Open Task Scheduler


2. Create Basic Task


3. Nama:

System Health Auto Check


4. Trigger:

Daily → Recur every: 2 days


5. Action:

Start a Program


6. Program:

C:\healthcheck.bat


7. Finish



Setiap 2 hari, script akan berjalan otomatis.


---

🟩 Kesimpulan Project 4

✔ Berhasil membuat script pemeriksaan kesehatan sistem
✔ Output tersimpan otomatis ke folder SystemReport
✔ Bisa dijalankan manual atau otomatis 2 hari sekali
✔ Menggunakan perintah CMD dasar untuk analisis sistem
