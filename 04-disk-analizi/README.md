# 💾 Disk Analizi

> Sabit disk ve SSD'lerin fiziksel yapısından bölüm tablolarına, silinmiş dosya kurtarmaya kadar disk seviyesi adli analiz.

---

## 🏗️ Disk Yapısı

```text
Fiziksel Disk
├── MBR (Master Boot Record) — LBA 0, 512 byte
│   ├── Bootstrap Code (446 byte)
│   ├── Partition Table (64 byte — 4 × 16 byte)
│   └── Boot Signature (0x55AA — 2 byte)
│
├── Partition 1
│   ├── VBR (Volume Boot Record)
│   └── Dosya Sistemi (NTFS / FAT32 / ext4)
│
├── Partition 2
│   └── ...
│
└── Unallocated Space (Ayrılmamış Alan)
    → Silinmiş veriler burada kalabilir!
```

---

## 📐 MBR vs GPT

| Özellik | MBR | GPT |
|---------|-----|-----|
| Maks. Disk | 2 TB | 9.4 ZB |
| Maks. Bölüm | 4 (birincil) | 128 |
| Yedekleme | Yok | Disk sonunda yedek var |
| BIOS/UEFI | BIOS | UEFI (BIOS da destekler) |
| İmza | 0x55AA | EFI PART |

---

## 🔧 Temel Analiz Araçları

### fdisk / gdisk

```bash
# Bölüm tablosunu listele
sudo fdisk -l /dev/sdb
sudo gdisk -l /dev/sdb       # GPT diskler için

# İmaj dosyasını analiz et
sudo fdisk -l delil.img

# Offset hesabı (partition başlangıcı)
# Start Sector × 512 = Byte Offset
# Örnek: Partition 1 başlangıç = sector 2048
# Offset = 2048 × 512 = 1,048,576 byte
```

### mmls (The Sleuth Kit)

```bash
# Bölüm tablosu listesi
mmls delil.img
mmls -t gpt delil.img

# Çıktı örneği:
# Slot  Start        End          Length       Description
# 000:  -------      0000000000   0000000001   Safety Table
# 001:  000:000      0000000000   0000000001   GPT Header
# 002:  Meta         0000000001   0000000001   Partition Table
# 003:  000          0000002048   0000204800   Basic data partition
```

### Autopsy (GUI)

```text
New Case → Case Name: VAKA-2024-001
Add Data Source → Disk Image or VM File → delil.img

İngest Modules:
  ✓ Recent Activity
  ✓ Hash Lookup
  ✓ File Type Identification
  ✓ Keyword Search
  ✓ Email Parser
  ✓ EXIF Parser (resimler için)
  ✓ Extension Mismatch Detector
```

---

## 🗑️ Silinmiş Dosya Kurtarma

### Silme Nasıl Çalışır?

```text
Dosya Silindiğinde:
  Windows: MFT kaydı "kullanılmaz" olarak işaretlenir.
           Veri HÂLİ HAZIRDA DISKTE DURUR.

  Linux: İnode "serbest" olarak işaretlenir.
         Veri blokları HÂLİ HAZIRDA DISKTE DURUR.

Veri Ne Zaman Kaybolur?
  → Üzerine yeni veri yazıldığında (overwrite)
  → SSD'de TRIM çalıştığında
```

### Photorec ile Kurtarma

```bash
# Tüm diski tara
photorec /dev/sdb

# İmaj üzerinde
photorec delil.img

# Belirli dosya türlerini kurtarma
photorec /d /kurtarilan /cmd delil.img \
  search,jpg,pdf,doc,xls
```

### Scalpel ile Kurtarma (İmzaya Dayalı)

```bash
# Yapılandırma dosyasını düzenle
nano /etc/scalpel/scalpel.conf
# jpg satırını aktif et:
# jpg    y   200000000   \xff\xd8\xff\xe0\x00\x10   \xff\xd9

# Çalıştır
scalpel -o /kurtarilan/ delil.img
```

### Foremost

```bash
# Tüm bilinen dosya türleri
foremost -t all -i delil.img -o /kurtarilan/

# Sadece PDF ve JPEG
foremost -t pdf,jpg -i delil.img -o /kurtarilan/
```

---

## 🕳️ Slack Space (Artık Alan)

```text
Cluster boyutu: 4096 byte
Dosya boyutu:   1000 byte

Kullanılan cluster: 1 adet (4096 byte)
Dosya slack:        4096 - 1000 = 3096 byte

Bu alanda GİZLENEBİLEN VERİ bulunabilir!

File Slack    : Dosya sonu ile cluster sonu arası
Volume Slack  : Son cluster sonu ile bölüm sonu arası
Partition Slack: Bölüm sonu ile disk sonu arası
```

---

## 🔍 Disk İmajını Bağlama ve İnceleme

```bash
# Ham imajı loop device olarak bağla
sudo losetup -f delil.img
sudo losetup -a   # Hangi /dev/loop? örn: /dev/loop0

# Bölüm tablosunu bul
sudo partprobe /dev/loop0
lsblk /dev/loop0

# Bölümü bağla (offset ile)
sudo mount -o ro,offset=1048576 /dev/loop0 /mnt/delil

# E01 formatı için (ewf-tools)
ewfmount delil.E01 /mnt/ewf/
sudo mount -o ro /mnt/ewf/ewf1 /mnt/delil
```

---

## 📊 Disk Analizi Kontrol Listesi

```diff
+ Hash değeri alındı ve doğrulandı mı?
+ MBR/GPT yapısı incelendi mi?
+ Tüm bölümler (aktif ve silinmiş) tespit edildi mi?
+ Ayrılmamış alan tarandı mı?
+ Slack space analizi yapıldı mı?
+ Silinmiş dosyalar kurtarılmaya çalışıldı mı?
+ Dosya imzaları (magic bytes) eşleşmiyor mu? (Gizlenmiş dosyalar)
+ Şifreli container var mı? (VeraCrypt, BitLocker)
```

---

## 🎯 Özet

```diff
+ Disk: MBR/GPT → Partition → Dosya Sistemi
+ Silinen dosyalar üzerine yazılana kadar diskte kalır
+ Photorec / Scalpel / Foremost ile dosya kurtarma
+ Slack space gizli veri barındırabilir
+ Offset hesabı: Başlangıç Sektörü × 512
+ Analiz her zaman imaj üzerinde, salt okunur modda
```
