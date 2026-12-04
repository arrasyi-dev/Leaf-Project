# 🍃 Leaf Optimize

**Versi:** Stabil (`BAT-Only` + `Manifest Rollback`)  
**Platform:** Windows *(Disarankan uji coba di VM terlebih dahulu)*

---

## Ringkasan

**Leaf Optimize** adalah utilitas optimasi dan *debloat* Windows berbasis *batch* (`.bat`) murni tanpa file `.ps1` permanen. PowerShell hanya dipanggil *inline* untuk tugas yang tidak dapat dilakukan *batch* secara langsung: **AppX**, **Restore Point**, **rename nilai registry**, dan **enumerasi scheduled task**.

### Prinsip Utama
* **Non-destruktif:** Tidak menghapus file atau nilai *registry*; hanya melakukan *rename*, *disable*, atau tulis ulang.
* **Terdokumentasi:** Setiap perubahan dicatat di *manifest* dan di-*backup* agar dapat dipulihkan melalui **Rollback Center**.
* **Aman secara default:** Komponen vital Windows dan fitur keamanan sistem tidak disentuh.

---

## 1. Struktur Folder

```text
Leaf-Optimize-BAT\
├── LeafOptimize.bat          <- Jalankan file ini
├── lib\
│   └── common.bat           <- Pustaka fungsi bersama
├── modules\
│   ├── 01-preflight.bat
│   ├── 02-telemetry.bat
│   ├── 03-services.bat
│   ├── 04-appx.bat
│   ├── 05-gaming.bat
│   ├── 06-power.bat
│   ├── 07-autorun.bat
│   └── 99-rollback.bat
└── README.md
```

### Membuat Struktur Folder dari Nol
```cmd
mkdir Leaf-Optimize-BAT
cd Leaf-Project-BAT
mkdir lib
mkdir modules
```

---

## 2. Cara Pakai

1. Letakkan folder di *path* tanpa tanda kutip.
2. Klik dua kali **`LeafProject.bat`**.
3. Klik **Yes** pada dialog UAC untuk memberikan hak Administrator.
4. Jalankan modul sesuai urutan aman pada [Bagian 6](#6-urutan-pengujian-aman).

> **Aturan Penting:**
> * **Jangan me-rename folder** setelah *script* dijalankan.
> * **Jangan menjalankan file modul secara langsung**; selalu masuk melalui menu utama `LeafProject.bat`.

---

## 3. Lokasi Log, Backup, dan Manifest

Semua data sesi dan pemulihan disimpan di direktori `%ProgramData%\LeafProject\`:

| Lokasi Path | Keterangan |
| :--- | :--- |
| `logs\leaf_*.log` | Log aktivitas per sesi |
| `backup\reg\` | File *export registry* |
| `backup\service\` | File *backup* konfigurasi *service* |
| `backup\task\` | File XML *scheduled task* |
| `state\state.env` | Data rekomendasi dan GUID *power plan* |
| `state\registry-manifest.txt` | Daftar perubahan *registry* dan lokasi *backup*-nya |
| `state\services-manifest.txt` | Daftar perubahan *service* dan lokasi *backup*-nya |
| `state\autorun-disabled.txt` | Daftar item *autorun* yang dinonaktifkan |

> *Manifest berisi daftar seluruh perubahan beserta file backup-nya dan dibaca oleh **Rollback Center** saat proses pemulihan.*

---

## 4. Komponen yang Tidak Disentuh

* **Keamanan & Pembaruan:**
  * **Windows Defender:** `WinDefend`, `WdNisSvc`, `SecurityHealthService`, serta seluruh *task* di `\Microsoft\Windows\Windows Defender\`.
  * **Windows Update:** `wuauserv` tidak dimatikan (hanya `DoSvc` diubah ke *Manual* dan bersifat opsional).
  * **Core Isolation / Memory Integrity.**
  * **Mitigasi Spectre dan Meltdown.**
* **Service Inti:** `EventLog`, `RpcSs`, `DcomLaunch`, `Schedule`, `Themes`, `AudioSrv`, `WlanSvc`.
* **Scheduled Task Kritis:** `UpdateOrchestrator`, `Task Scheduler`, `Maintenance`, `Time Synchronization`, `Sysmain`.

---

## 5. Whitelist Autorun

Untuk menyesuaikan pengecualian *autorun*, buka `modules\07-autorun.bat` lalu edit *array* **`$wlRun`** dan **`$wlTask`**.

### Format Pola
```powershell
'NamaAplikasi*'   # Cocok untuk awalan nama
'*NamaAplikasi*'  # Cocok untuk kata di bagian mana pun
```

### Whitelist Bawaan
* **Run Value & Startup Folder:**  
  `Roblox`, `Spotify`, `Discord`, `Steam`, `Epic`, `GoogleUpdate`, `MicrosoftEdgeUpdate`, `Adobe`, `Office`, `Microsoft Office`
* **Scheduled Task:**  
  Seluruh item di atas, ditambah *task* Office & *maintenance* Microsoft (`Office Automatic Updates`, `ClickToRun`, `OfficeTelemetryAgent`, `OfficeBackgroundTaskHandler`, `ProgramDataUpdater`, `Compatibility Appraiser`, `Consolidator`, `Siuf`, `QueueReporting`, `DiskDiagnostic`)

> **Task Terlarang (Selalu Ditolak):** `Windows Defender`, `UpdateOrchestrator`, `Task Scheduler`, `Maintenance`, `Time Synchronization`, `Sysmain`.

---

## 6. Urutan Pengujian Aman

| Urutan | Modul | Akses Menu |
| :---: | :--- | :--- |
| **1** | Preflight Check | Menu `1` |
| **2** | Restore Point | Menu `2` |
| **3** | Telemetry | Menu `3` → Pilihan `1` |
| **4** | Services | Menu `3` → Pilihan `2` |
| **5** | Gaming | Menu `3` → Pilihan `3` |
| **6** | Power | Menu `3` → Pilihan `4` |
| **7** | Debloat AppX | Menu `4` |
| **8** | Autorun Manager | Menu `5` |
| **9** | Rollback Center *(Uji Pemulihan)* | Menu `6` |

### Aturan Pengujian
* Jalankan **satu modul per sesi**.
* **Restart VM** di antara setiap langkah pengujian.
* **AppX** dan **Autorun** diletakkan di urutan terakhir karena berdampak paling luas pada sistem.

---

## 7. Troubleshooting: CMD Menutup Sendiri

**Gejala:** Jendela CMD muncul sebentar lalu tertutup tanpa pesan *error*, dan tidak ada perubahan pada sistem.

### Penyebab Umum
1. **UAC belum disetujui** saat *script* meminta hak Administrator.
2. **Modul dipanggil tanpa `call`**, sehingga keluar dari modul langsung menghentikan seluruh sesi CMD.
3. Terdapat ***syntax error*** di awal *script*.
4. *Script* berakhir tanpa **`pause`**.

*(Versi ini telah menangani keempat penyebab di atas melalui layar penjelasan + elevasi Admin, pemanggilan `call`, `pause` di setiap jalur keluar, serta pesan error yang jelas jika `lib\common.bat` tidak ditemukan.)*

### Cara Melihat Pesan Error Asli
1. Tekan **`Win + R`**, ketik `cmd`, lalu tekan **Enter**.
2. Jalankan perintah berikut:
   ```cmd
   cd /d "C:\path\ke\Leaf-Project-BAT"
   LeafProject.bat
   ```
3. Simpan pesan *error* yang tampil jika membutuhkan bantuan lebih lanjut.

---

## 8. Batasan & Catatan Risiko

* **Pemulihan & Data:**
  * Paket **AppX** tidak dapat di-*rollback* oleh Leaf Project; silakan *install* ulang melalui Microsoft Store jika dibutuhkan kembali.
  * Nilai *registry* *autorun* aman karena menggunakan metode *rename*, bukan hapus lalu tulis ulang.
  * Pada *policy value* biasa, nilai yang memuat tanda kutip ganda (`"`) dapat berubah bentuk saat ditulis ulang.
* **Path & Karakter Nama:**
  * *Path* folder dengan tanda kutip tunggal (`'`) dapat menyebabkan tombol elevasi otomatis gagal; jalankan secara manual melalui **Klik Kanan → Run as administrator**.
  * Karakter khusus pada nama item *autorun* (seperti tanda seru `!`) dapat membuat tampilan daftar kurang rapi. Proses *rename* dan *restore* tetap berjalan normal, namun lewati item tersebut jika ragu.
* **Perilaku Windows:**
  * Pada edisi **Windows Home** dan **Pro**, level telemetri efektif minimal tetap bernilai `1`.
