# 🚗 Infinity Garage – Sonsuzluk Garajı (Final Proje)

Bu proje, hareket algılandığında otomatik yanan LED’li, 18650 pille çalışan ve şeffaf + ayna pleksi ile oluşturulmuş **sonsuz garaj efekti** sunar.

Tamamen donanımsal, taşınabilir ve Type-C ile şarj edilebilir.

---

# 🛒 Kullanılan Malzemeler

### Güç Sistemi
- 18650 Li-ion Pil (3.7V)
- TP4056 Type-C Li-ion Şarj Modülü (korumalı önerilir)
- 18650 Pil Yuvası
- XL6009 Boost Converter (3.7V → 12V)

### Kontrol & Aydınlatma
- HC-SR501 PIR Sensörü
- BC337-40 NPN Transistör
- 1kΩ Direnç
- 12V LED Modülü

### Mekanik Parçalar
- **garage_final.stl** (Tek dosya – dilimleyici içinde otomatik bölünebilir)

### Pleksi Parçaları
- Şeffaf pleksi → 147 mm × 55 mm
- Ayna pleksi → 145 mm × 52 mm

---

# 🔌 Elektronik Bağlantı Mantığı

Sistem iki ana bölümden oluşur:

---

## 1) Güç Hattı
18650 → TP4056 → XL6009 → 12V çıkış

**TP4056 Bağlantısı**
```
BAT+  → 18650 +
BAT–  → 18650 –

OUT+ → Boost IN+
OUT– → Boost IN–
```

**XL6009 Boost Converter**
- IN+ / IN– → TP4056 çıkışı  
- Trim pot ile çıkış **12V** ayarlanır  
- OUT+ / OUT– → LED + PIR beslemesi  

---

## 2) PIR + BC337 + LED Hattı

BC337 bacak dizilimi:  
**C (sol) – B (orta) – E (sağ)**

**Bağlantılar**
```
+12V → LED +

LED – → Transistör Collector (C)

Transistör Emitter (E) → GND

PIR OUT → 1kΩ → Transistör Base (B)

PIR VCC → +12V
PIR GND → GND
```

---

# ⚙️ PIR Sensör Ayarları
- Jumper: **L modunda**
- TIME: Orta konum
- SENS: Orta – biraz sağ

---

# 🔳 Pleksi Ölçüleri

| Tür | Ölçü |
|-----|------|
| Şeffaf Pleksi (ön) | **147 × 55 mm** |
| Ayna Pleksi (arka) | **145 × 52 mm** |

---

# 🧩 STL Dosyası

Projenin tamamı tek parça STL dosyasındadır:

```
garage_final.stl
```

Dilimleyici (Creality/Bambu Handy/Cura/Prusa/Simplify3D) içinde otomatik olarak bölünebilir tasarlanmıştır. Parçalara böl dedikten sonra 3 parçaya bölünecektir.



---

# 📄 Lisans
MIT License
