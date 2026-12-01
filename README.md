# HMI Kinco GL070E untuk 2x Schneider ATV310 (Modbus RTU)

Monitoring **tegangan, frekuensi, arus, dan kW** dari dua VSD ATV310 (alamat Modbus **1** dan **2**)
di satu layar Kinco GL070E, lewat satu jalur RS485.

> Isi repo ini: peta register yang sudah dicek ke dokumen Schneider, wiring, setting drive,
> dan langkah konfigurasi DTools. File project DTools (`.dtp`) adalah format biner Kinco,
> jadi harus dibuat di DTools mengikuti langkah di bawah (±15 menit). Setelah jadi,
> simpan `.dtp`-nya ke folder `dtools/` di repo ini.

## 1. Setting komunikasi

| Parameter | Nilai |
|---|---|
| Protokol | Modbus RTU, HMI = master |
| Baud rate | 19200 |
| Format | 8 data bit, **Even** parity, 1 stop bit (8E1) |
| Slave | VSD-1 = 1, VSD-2 = 2 |
| Function code | 03 (Read Holding Registers), maks 63 word per request |

Default ATV310: `702` tbr = 19.2 kbps, `703` tFO = 8E1 (EAV94278 p.11).

### Setting di masing-masing ATV310 (menu 700-)

| Kode | Nama | VSD-1 | VSD-2 |
|---|---|---|---|
| 701 | Add (alamat Modbus) | **1** | **2** |
| 702 | tbr (baud) | 19.2 | 19.2 |
| 703 | tFO (format) | 8E1 | 8E1 |
| 704 | ttO (timeout) | 10 s (default) | 10 s |

Matikan-hidupkan drive setelah ubah 701-703 agar setting komunikasi aktif.
Karena HMI hanya *membaca*, kanal perintah (Cd1/Fr1) tidak perlu diubah ke Modbus. Perhatikan
reaksi comm-fault (611, menu 600-): kalau diset aktif dan Modbus jadi kanal kontrol, putus kabel HMI bisa trip drive.

## 2. Wiring RS485 (2 kabel, daisy-chain)

```
 GL070E COM0 (DB9 male)        ATV310 #1 (RJ45)          ATV310 #2 (RJ45)
 pin 6  Rx+(A)  ───────────────  pin 4  D1  ─────────────  pin 4  D1
 pin 1  Rx-(B)  ───────────────  pin 5  D0  ─────────────  pin 5  D0
 pin 5  GND     ───────────────  pin 8  0V  ─────────────  pin 8  0V
                                                    [120 Ω antara D0-D1 di ujung terakhir]
```

* Kabel twisted-pair + shield, shield di-ground satu sisi saja.
* **Polaritas**: Schneider menamai D1 = B = "+" dan D0 = A = "−", sedangkan Kinco menulis pin 6 = Rx+(A).
  Yang dipasangkan adalah **+ ke +**, bukan huruf A ke A. Kalau komunikasi tidak jalan, tukar pin 1 dan pin 6 dulu.
* Pinout Kinco pada dokumen yang ditemukan tidak konsisten (ada sheet yang menyebut pin 1 = A). Cek label/manual hardware GL070E Anda sebelum final.

## 3. Peta register (sudah dicek ke EAV94279 v1.4)

| Tampilan | Kode | Register (logic, 0-based) | Tipe | Skala raw | Desimal di HMI |
|---|---|---|---|---|---|
| Status word ETA | – | 3201 | WORD | – | 0 |
| **Frekuensi output** | 802 rFr | **3202** | INT16 signed | 0.1 Hz | 1 |
| Referensi frekuensi | FrH | 3203 | INT16 signed | 0.1 Hz | 1 |
| **Arus motor** | 803 LCr | **3204** | UINT16 | 0.1 A | 1 |
| **Tegangan jala-jala** | 807 ULn | **3207** | UINT16 | **1 V** | 0 |
| Termal drive | 809 tHd | 3209 | UINT16 | 1 % | 0 |
| **Daya output** | 810 OPr | **3211** | INT16 signed | 1 % dari nPr | 0 |
| Termal motor | 808 tHr | 9630 | UINT16 | 1 % | 0 |
| Kode fault | LFt | 7121 | WORD enum | – | 0 |
| Daya nominal motor | 302 nPr | 9613 | UINT16 | lihat catatan | – |

Detail lengkap: [`docs/register-map.csv`](docs/register-map.csv).

### Catatan penting soal "tegangan" dan "kW"

1. **Tegangan**: ATV310 **tidak punya** parameter tegangan output motor (UOP) di daftar Modbus-nya.
   Yang ada hanya **ULn (3207) = tegangan jala-jala dihitung dari DC bus**, resolusi 1 V.
   Itu tegangan supply, bukan tegangan ke motor. Beri label "V supply" di HMI supaya operator tidak salah baca.
2. **kW**: ATV310 **tidak punya** register kW. Yang ada **OPr (3211) dalam % daya nominal motor**
   (estimasi daya poros, bukan daya listrik input). Jadi:

   `kW = OPr(%) × Pn_motor(kW) / 100`

   Pn_motor = nilai nPr (302) yang diset di drive = rating nameplate motor.
   Register nPr (9613) bisa dibaca, tapi satuannya di EAV94279 ditulis "refer to programming manual",
   jadi saya **tidak** pakai nPr lewat Modbus. Pn dimasukkan sebagai konstanta/setting di HMI (lihat langkah 4.4).
   Akurasi: estimasi drive, cukup untuk monitoring, bukan untuk kWh billing.

### Offset alamat 4x di Kinco (WAJIB dites)

Register Schneider di atas adalah alamat logic 0-based (yang dikirim di frame Modbus).
Driver Modbus RTU di banyak HMI memakai 4x 1-based (4x **3203** = register 3202).
Saya belum bisa memastikan perilaku driver Kinco dari dokumen yang tersedia **[Low confidence]**, jadi tes dulu:

1. Buat Number Display 4x **3202**, station 1, format HEX.
2. Drive diam (ready): kalau tampil sekitar `0x0233` / `0x0250` (pola status word ETA), berarti driver **1-based** → pakai kolom `kinco_4x_if_1based` di CSV (register + 1).
   Kalau tampil `0` dan saat motor jalan berubah sesuai Hz×10, driver **0-based** → pakai register apa adanya.

## 4. Langkah di Kinco DTools

### 4.1 Project & komunikasi
1. New Project → model **GL070E** (800×480).
2. Communication connection → **COM0**, set ke **RS485-2**, 19200, 8, Even, 1. Timeout ±500 ms, retry 2–3.
3. Tambah PLC/device: driver **Modbus RTU** (Modbus RTU master). Tambahkan dua device di COM0:
   * `VSD1` station no. **1**
   * `VSD2` station no. **2**

### 4.2 Layout layar (satu screen, dua kolom)

```
┌──────────────────────── MONITORING VSD ATV310 ────────────────────────┐
│          VSD-1 (Addr 1)            │           VSD-2 (Addr 2)         │
│  Frekuensi   [ 50.0 ] Hz           │  Frekuensi   [ 50.0 ] Hz         │
│  Arus        [ 12.3 ] A            │  Arus        [ 12.3 ] A          │
│  V supply    [  398 ] V            │  V supply    [  398 ] V          │
│  Daya        [  5.6 ] kW  ( 75 %)  │  Daya        [  5.6 ] kW (75 %)  │
│  Status  ● RUN / ● FAULT  [kode]   │  Status  ● RUN / ● FAULT [kode]  │
│  Comm    ● OK                      │  Comm    ● OK                    │
└───────────────────────────────────────────────────────────────────────┘
```

### 4.3 Number Display (ulangi untuk VSD2 dengan station 2)

| Objek | Device | Alamat 4x (0-based / 1-based) | Data type | Desimal |
|---|---|---|---|---|
| Frekuensi | VSD1 | 3202 / 3203 | 16-bit **signed** | 1 |
| Arus | VSD1 | 3204 / 3205 | 16-bit unsigned | 1 |
| V supply | VSD1 | 3207 / 3208 | 16-bit unsigned | 0 |
| Daya % | VSD1 | 3211 / 3212 | 16-bit signed | 0 |

"Desimal = 1" artinya HMI menaruh titik desimal di raw value (raw 500 tampil 50.0), tanpa perkalian lain.

### 4.4 Tampilan kW

Pilih salah satu:

* **A. Skala di Number Display** (paling sederhana): jika object Number Display di versi DTools Anda punya opsi
  scaling/proportion (gain), isi gain = `Pn_kW / 100` pada alamat OPr. Contoh motor 7.5 kW → gain 0.075, desimal 1.
* **B. Macro** (jika tidak ada scaling): jalankan macro periodik (mis. 500 ms) yang menghitung
  `LW_kW1 = OPr1 × Pn1_x10 / 100` (hasil dalam 0.1 kW), lalu tampilkan `LW_kW1` dengan desimal 1.
  `Pn1_x10` disimpan di LW retentif (mis. Pn 7.5 kW → 75) dan bisa di-input dari layar setting.
  Template ada di [`macro/kw_calc.txt`](macro/kw_calc.txt); sesuaikan sintaks dengan versi DTools.

### 4.5 Status & fault
* Bit Lamp RUN: ETA (3201) bit 2 = "Operation enabled" (ATV drivecom state). Bit Lamp FAULT: ETA bit 3.
* Kode fault: LFt 7121 (enum). Tampilkan angka, atau buat Text/Message Display dari tabel kode fault manual.
* Comm status: gunakan system bit/register status komunikasi Kinco per device (nama tergantung versi DTools).

## 5. Tips troubleshooting
* Semua angka 0 / "comm error": cek polaritas (tukar pin 1–6), alamat 701, format 8E1, terminator 120 Ω.
* Frekuensi tampil angka aneh (ratusan saat diam): offset 4x salah, lihat bagian offset.
* Kalau satu request gabungan 3201–3211 ditolak drive (register 3205/3208/3210 kosong), matikan opsi
  "merge/continuous read" di setting device, atau pecah objek supaya dibaca terpisah. **[Low confidence]** perilaku ini belum diverifikasi di ATV310.

## Sumber
* ATV310 Modbus addresses **EAV94279 v1.4** (tabel parameter, alamat dan satuan di atas).
* ATV310 Modbus Communication Manual **EAV94278** (setting 701–704, FC03 maks 63 word, ETA 3201).
* ATV310 User Manual **EAV94277** (menu MOn 801–811; OPr = rasio daya motor estimasi vs rating).
