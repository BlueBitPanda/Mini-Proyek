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

## Source Code

```cpp
#include <Keypad.h>
#include <Adafruit_LiquidCrystal.h> 
#include <WString.h> 

const byte ROWS = 4;
const byte COLS = 4;

char keys[ROWS][COLS] = {
  {'1','2','3','A'},
  {'4','5','6','B'},
  {'7','8','9','C'},
  {'*','0','#','D'}
};

byte rowPins[ROWS] = {9, 8, 7, 6}; 
byte colPins[COLS] = {5, 4, 3, 2}; 

Keypad customKeypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);

Adafruit_LiquidCrystal lcd_1(0); 

long harga_input = 0; 
long harga_diskon = 0;
int persentase_diskon = 0;
bool input_selesai = false; 

String formatRibuan(long n) {
  if (n == 0) return "0";
  
  String str = "";
  int count = 0;
  
  while (n > 0) {
    int digit = n % 10; 
    str = String(digit) + str; 
    n /= 10; 
    count++;
    
    if (n > 0 && count % 3 == 0) {
      str = "." + str;
    }
  }
  
  return str;
}

void hitungDiskon(long harga);
void tampilkanHasil();

void setup() {
  Serial.begin(9600);
  Serial.println("Sistem Perhitungan Diskon Siap.");

  lcd_1.begin(16, 2); 
  lcd_1.setBacklight(1); 
  
  lcd_1.clear();
  lcd_1.print("Masukkan Harga:");
  lcd_1.setCursor(0, 1);
  lcd_1.print("Rp 0");
}

void loop() {
  char customKey = customKeypad.getKey();

  if (customKey) { 
    
    if (customKey >= '0' && customKey <= '9' && !input_selesai) {
      int digit = customKey - '0';
      
      if (harga_input < 1000000000) { 
        harga_input = harga_input * 10 + digit;
      }
      
      lcd_1.setCursor(0, 1);
      lcd_1.print("Rp ");
      lcd_1.print(formatRibuan(harga_input));
      lcd_1.print("       ");

    } else if (customKey == '#' && !input_selesai && harga_input > 0) {
      input_selesai = true;
      hitungDiskon(harga_input); 
      tampilkanHasil();        
      
    } else if (customKey == '*') {
      harga_input = 0;
      harga_diskon = 0;
      persentase_diskon = 0;
      input_selesai = false;

      lcd_1.clear();
      lcd_1.print("Masukkan Harga:");
      lcd_1.setCursor(0, 1);
      lcd_1.print("Rp 0");
      
      Serial.println("Input direset.");
    }
  }
}

void hitungDiskon(long harga) {
  persentase_diskon = 0;
  
  if (harga <= 100000) {
    persentase_diskon = 0;
  } 
  else if (harga > 100000 && harga <= 500000) { 
    persentase_diskon = 10; 
  } 
  else if (harga > 500000 && harga <= 1000000) {
    persentase_diskon = 20; 
  } 
  else if (harga > 1000000) {
    persentase_diskon = 30; 
  }

  long jumlah_diskon = (harga * persentase_diskon) / 100;
  harga_diskon = harga - jumlah_diskon;
}

void tampilkanHasil() {
  lcd_1.clear();
  
  lcd_1.setCursor(0, 0);
  lcd_1.print("Harga=Rp"); 
  lcd_1.print(formatRibuan(harga_input));

  lcd_1.setCursor(0, 1);
  lcd_1.print("Dis"); 
  lcd_1.print(persentase_diskon);
  lcd_1.print("%=Rp"); 
  
  lcd_1.print(formatRibuan(harga_diskon)); 
}
```
