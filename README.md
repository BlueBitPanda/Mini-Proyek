# Kasir Sederhana Arduino

Proyek ini adalah simulasi sistem kasir sederhana menggunakan Arduino, keypad 4x4, dan LCD Adafruit. Program dapat menerima input harga, menghitung diskon sesuai nilai harga, dan menampilkan hasilnya di LCD.

## Fitur

- Input harga menggunakan keypad
- Format tampilan harga (ribuan)
- Diskon otomatis berdasarkan nilai harga:
  - ≤ Rp100.000 : Diskon 0%
  - Rp100.001 – Rp500.000 : Diskon 10%
  - Rp500.001 – Rp1.000.000 : Diskon 20%
  - > Rp1.000.000 : Diskon 30%
- Reset input dengan tombol `*`
- Konfirmasi input & hitung diskon dengan tombol `#`
- Tampilan hasil diskon dan harga akhir di LCD

## Hardware

- Arduino Uno/Nano
- Keypad 4x4
- LCD Adafruit (I2C/SPI)

## Wiring

- Keypad: Pin 2-9 Arduino (lihat kode)
- LCD: Sesuai library Adafruit_LiquidCrystal

## Cara Pakai

1. Upload kode ke Arduino.
2. Hubungkan keypad dan LCD sesuai wiring.
3. Masukkan harga menggunakan keypad.
4. Tekan `#` untuk menghitung diskon.
5. Tekan `*` untuk reset input.

