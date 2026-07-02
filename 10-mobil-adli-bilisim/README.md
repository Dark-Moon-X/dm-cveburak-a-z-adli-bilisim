# 📱 Mobil Adli Bilişim

> Android ve iOS cihazlardan adli imaj alma, uygulama verisi çıkarma ve analiz yöntemleri.

---

## 📱 Mobil Adli Bilişim Zorlukları

```text
Zorluklar:
  - Ekran kilidi / şifreleme
  - Bulut yedekleme (iCloud, Google Drive)
  - Uygulama güçlü şifreleme
  - Fiziksel hasar
  - SIM kart değişikliği
  - Factory reset (ancak flash chip analizi mümkün)
  - Farklı üretici / Android sürümü
```

---

## 🔓 Veri Edinme Yöntemleri

```text
Yöntem          Erişim Düzeyi    Gereksinim
──────────────────────────────────────────────
Manuel          Düşük            Ekran kilidi yok
Mantıksal       Orta             USB debug açık
Tam Dosya       Yüksek           Root/Jailbreak
Fiziksel (JTAG) Tam              Teknik donanım
Chip-off        Tam              Lehim ve ekipman
```

---

## 🤖 Android Adli Bilişim

### ADB (Android Debug Bridge)

```bash
# Cihazı tanı
adb devices

# Cihaz bilgisi
adb shell getprop ro.product.model
adb shell getprop ro.build.version.release
adb shell getprop ro.serialno

# Dosya listesi
adb shell ls /sdcard/

# Dosya çekme
adb pull /sdcard/DCIM/ ./kurtarilan/

# Uygulama listesi
adb shell pm list packages

# Uygulama veri dizini (root gerekebilir)
adb shell ls /data/data/com.whatsapp/

# Tam yedekleme (şifrelenmiş)
adb backup -all -apk -shared -nosystem -f backup.ab
```

### Android Artefaktları

```text
Önemli Konumlar:
  /data/data/com.android.providers.contacts/databases/contacts2.db
    → Kişiler

  /data/data/com.android.providers.telephony/databases/mmssms.db
    → SMS/MMS mesajlar

  /data/data/com.whatsapp/databases/msgstore.db
    → WhatsApp mesajlar (şifreli — key dosyası gerekir)

  /data/data/com.android.chrome/app_chrome/Default/History
    → Chrome geçmişi

  /sdcard/Android/media/com.whatsapp/
    → WhatsApp medya dosyaları

  /data/data/*/databases/*.db
    → Uygulama SQLite veritabanları
```

```bash
# SQLite analizi
sqlite3 contacts2.db
sqlite3> .tables
sqlite3> SELECT display_name, data1 FROM raw_contacts JOIN data ON raw_contacts._id=data.raw_contact_id WHERE mimetype_id=5;
```

---

## 🍎 iOS Adli Bilişim

### iTunes Yedekleri

```text
Konum:
  Windows: C:\Users\Kullanici\AppData\Roaming\Apple Computer\MobileSync\Backup\
  macOS:   ~/Library/Application Support/MobileSync/Backup/

İçerik:
  Şifreli veya şifresiz yedek
  Tüm uygulama verileri
  SMS, iMessage, kişiler, takvim
  Fotoğraflar (bazı sürümlerde)
```

```bash
# iPhone Backup Analyzer
ipa2 -i /backup/ -o /output/

# iLEAPP (iOS Log Evidence Artifact Parser)
python3 iLEAPP.py -i /backup/ -o /output/ -t backup
```

### iOS Önemli Artefaktlar

```text
sms.db         → SMS ve iMessage
AddressBook.sqlitedb → Kişiler
call_history.db → Arama geçmişi
Safari/History.db → Tarayıcı geçmişi
Photos.sqlite  → Fotoğraf metadata
com.apple.locationd/ → Konum geçmişi
```

---

## 🔧 Ticari Araçlar

```text
Cellebrite UFED:
  → En kapsamlı mobil adli bilişim platformu
  → 22.000+ cihaz desteği
  → Şifreli cihaz bypass (bazı modeller)

Oxygen Forensic Detective:
  → Bulut yedek analizi
  → Drone analizi
  → Şifrelenmiş uygulamalar

MSAB XRY:
  → Fiziksel ve mantıksal edinme
  → Çok dilli destek
```

---

## 🆓 Açık Kaynak Araçlar

```bash
# ALEAPP — Android Log Evidence Artifact Parser
python3 aleapp.py -i /android_data/ -o /output/ -t fs

# iLEAPP — iOS
python3 iLEAPP.py -i /ios_backup/ -o /output/ -t backup

# Autopsy — Mobil modülü ile
# Cellebrite Physical Analyzer

# mvt-android (Pegasus tespiti)
pip install mvt
mvt-android check-backup /backup/ --output /output/
```

---

## 🎯 Özet

```diff
+ Fiziksel yöntem en fazla veri sağlar ama teknik ekipman gerektirir
+ ADB mantıksal edinme için temel Android aracıdır
+ WhatsApp mesajları şifreli → key dosyası + msgstore.db gerekir
+ iOS yedeklemeleri şifreli olabilir, parola bulunmalıdır
+ ALEAPP ve iLEAPP ücretsiz ve kapsamlı analiz sağlar
+ Konum verisi (iOS/Android) seyahat rotasını ortaya koyar
+ Silinen SMS/mesajlar SQLite WAL (Write-Ahead Log) dosyasında kalabilir
```
