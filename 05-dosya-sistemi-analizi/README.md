# 📂 Dosya Sistemi Analizi

> NTFS, FAT32, ext4 dosya sistemlerinin adli bilişim perspektifinden incelenmesi; metadata, zaman damgaları ve artefakt analizi.

---

## 🏷️ Dosya Sistemi Türleri

| Dosya Sistemi | Platform | Maks. Dosya | Özellik |
|---------------|----------|-------------|---------|
| FAT32 | Windows/Çapraz | 4 GB | Basit, geniş uyumluluk |
| exFAT | Windows/Mac | 16 EB | Flash medya |
| NTFS | Windows | 16 EB | ACL, şifreleme, journal |
| ext4 | Linux | 16 TB | Journal, inodes |
| APFS | macOS | 8 EB | Şifreleme, snapshot |
| HFS+ | macOS (eski) | 8 EB | Eski Mac |

---

## 🪟 NTFS Analizi (Windows)

### NTFS Temel Yapısı

```text
NTFS Bölümü
├── VBR (Volume Boot Record)
├── MFT (Master File Table)   ← Tüm dosya kayıtları burada
│   ├── $MFT       (MFT kendisi)
│   ├── $MFTMirr   (MFT yedek)
│   ├── $LogFile   (Journal)
│   ├── $Volume    (Volume bilgisi)
│   ├── $AttrDef   (Attribute tanımları)
│   ├── $Bitmap    (Cluster kullanım haritası)
│   ├── $Boot      (Boot sektör)
│   ├── $BadClus   (Hatalı cluster)
│   ├── $Secure    (ACL)
│   ├── $UpCase    (Büyük harf tablosu)
│   ├── $Extend    (Genişletme)
│   └── Kullanıcı dosyaları...
└── Data Area
```

### MFT Kaydı Yapısı

```text
Her dosya için 1 KB MFT kaydı:

┌────────────────────────────────────────┐
│ Signature: "FILE" veya "BAAD"         │
│ $STANDARD_INFORMATION → Zaman damgaları│
│ $FILE_NAME            → Dosya adı     │
│ $DATA                 → Dosya içeriği │
│ $OBJECT_ID            → Benzersiz GUID│
└────────────────────────────────────────┘
```

### NTFS Zaman Damgaları (MACB)

```text
M → Modified   : İçerik son değiştirilme zamanı
A → Accessed   : Son erişim zamanı
C → Changed    : MFT kaydının değiştirilme zamanı ($MFT entry)
B → Birth      : Dosyanın oluşturulma zamanı

ÖNEMLI: Windows'ta her dosyada iki set zaman damgası var:
  $STANDARD_INFORMATION (SI) → Değiştirilebilir (timestomping!)
  $FILE_NAME (FN)            → Değiştirilmesi çok zor
```

### Timestomping Tespiti

```text
Saldırganlar SI zaman damgalarını değiştirip FN'i unutabilir.
SI < FN → Timestomping şüphesi!

Örnek:
  $SI oluşturma: 2020-01-01 (saldırgan değiştirdi)
  $FN oluşturma: 2024-06-15 (gerçek tarih)
  → Manipülasyon var
```

```bash
# MFT analizi — The Sleuth Kit
istat -f ntfs delil.img 45    # MFT kaydı 45

# Tüm dosya zaman damgaları
fls -r -m / delil.img > bodyfile.txt
mactime -b bodyfile.txt > timeline.txt

# MFTECmd ile (Windows — KAPE/EricZimmerman)
MFTECmd.exe -f 'C:\case\$MFT' --csv output\
```

---

## 🐧 ext4 Analizi (Linux)

### ext4 Yapısı

```text
ext4 Bölümü
├── Superblock           (Dosya sistemi metadata)
├── Block Group Descriptor Table
└── Block Groups
    ├── Data Block Bitmap
    ├── Inode Bitmap
    ├── Inode Table       ← Her dosya için inode kaydı
    └── Data Blocks
```

### Inode

```text
Her dosya için benzersiz numara.
Dosya adı YOKTUR → Dizin girişleriyle ilişkilendirilir.

Inode içeriği:
  - Dosya türü ve izinler
  - UID / GID
  - Boyut
  - Zaman damgaları (atime, mtime, ctime, crtime)
  - Data block işaretçileri
```

```bash
# Inode bilgisi
istat -f ext4 delil.img 12345

# Belirli bir dosyanın inode numarası
ils -f ext4 delil.img

# Silinmiş inode'ları listele
ils -f ext4 -e delil.img

# Dosya kurtarma (inode numarasıyla)
icat -f ext4 delil.img 12345 > kurtarilan_dosya
```

---

## ⏱️ Zaman Çizelgesi Oluşturma

```bash
# 1. Body file oluştur (TSK)
fls -r -m / -z UTC delil.img > body.txt

# 2. Mactime ile zaman çizelgesi
mactime -b body.txt -z UTC \
  -d 2024-01-01 -u 2024-06-30 > timeline.csv

# 3. Filtreleme
grep "\.exe" timeline.csv
grep "Deleted" timeline.csv

# Autopsy'de otomatik timeline
# Tools → Timeline Analysis → Create Timeline
```

---

## 🔍 Dosya İmzası (Magic Bytes) Analizi

```bash
# file komutu ile imza kontrolü
file sus_dosya.jpg

# xxd ile ilk byte'ları gör
xxd sus_dosya.jpg | head -5

# Yaygın dosya imzaları:
# JPEG: FF D8 FF E0
# PNG:  89 50 4E 47 0D 0A 1A 0A
# PDF:  25 50 44 46 (ASCII: %PDF)
# ZIP:  50 4B 03 04
# EXE:  4D 5A (ASCII: MZ)
# ELF:  7F 45 4C 46
```

### Uzantı Uyuşmazlığı (Extension Mismatch)

```text
Supheli.jpg → Aslında bir ZIP arşivi
Rapor.pdf   → Aslında bir EXE

Tespit:
  Dosya uzantısı ≠ Magic bytes → Gizlenmiş dosya!
```

```bash
# Autopsy otomatik tespit eder
# Manuel kontrol:
for f in /mnt/delil/*; do
  actual=$(file -b --mime-type "$f")
  ext="${f##*.}"
  echo "$f: ext=$ext actual=$actual"
done
```

---

## 🗂️ Önemli Windows Sistem Dosyaları

```text
C:\Windows\System32\config\
  SAM       → Kullanıcı hesap hash'leri
  SYSTEM    → Sistem yapılandırması, boot key
  SOFTWARE  → Yüklü yazılımlar
  SECURITY  → Güvenlik politikası

C:\Users\kullanici\
  NTUSER.DAT          → Kullanıcı registry
  AppData\Local\      → Uygulama verileri
  AppData\Roaming\    → Profil verileri

C:\Windows\Prefetch\
  *.pf → Çalıştırılan programların kaydı

C:\$Recycle.Bin\
  Silinen dosyalar (Geri Dönüşüm Kutusu)
```

---

## 🎯 Özet

```diff
+ NTFS MFT her dosya için metadata tutar
+ MACB → Modified, Accessed, Changed, Birth zaman damgaları
+ $SI ve $FN zaman karşılaştırması timestomping'i ortaya çıkarır
+ Silinmiş dosyalar MFT'de "unused" işaretlenir ama veri kalır
+ ext4'te inode dosya metadata'sını tutar
+ Magic bytes uzantıdan daha güvenilir dosya türü tespiti sağlar
+ Zaman çizelgesi analizi olayların sıralamasını ortaya koyar
```
