# 🏧 ATM System

> PIN doğrulama, kart bloke ve işlem geçmişi olan tam ATM simülasyonu.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Level](https://img.shields.io/badge/Level-Intermediate-yellow?style=for-the-badge)
![Pattern](https://img.shields.io/badge/Enum-HashMap-blue?style=for-the-badge)

---

## 📌 Özellikler
- Kart takma / PIN doğrulama
- 3 hatalı girişte kart bloke
- Para yatırma / çekme / transfer
- Günlük limit kontrolü
- Mini ekstre yazdırma
- İşlem geçmişini dosyaya kaydetme

## 🧠 Öğrenilen Kavramlar
- `Enum` ile işlem tipi yönetimi
- `HashMap` ile hesap yönetimi
- Exception Handling — özel hata mesajları
- File I/O — `BufferedWriter` ile log
- `LocalDateTime` ile zaman damgası

## 🚀 Nasıl Çalıştırılır?
```bash
javac ATMSystem.java
java ATMSystem
```

## 📸 Örnek Çıktı
```
✅ Kart takıldı. Hoş geldiniz, Bengü Gedik!
❌ Hatalı PIN! 2 hakkınız kaldı.
✅ 1000.00 TL yatırıldı. Güncel bakiye: 6000.00 TL
✅ Bengü Gedik → Ahmet Yılmaz transferi tamamlandı.
❌ 3 hatalı giriş! Kartınız bloke edildi.
```

---
👩‍💻 **Bengü Gedik** | [GitHub](https://github.com/bengu-dev) | [LinkedIn](https://www.linkedin.com/in/bengü-gedik-82a8b8272/)
