# 📦 Delil Toplama

> Adli bilişimin en kritik aşaması. Yanlış toplanan delil mahkemede kabul edilmez; orijinal veriye zarar vermek tüm soruşturmayı çökertir.

---

## ⚠️ Altın Kural

```text
OrijinalE DOKUNMA.
Analizi her zaman adli kopyası (imaj) üzerinde yap.
```

---

## 🔒 Write Blocker (Yazma Engelleyici)

Delilin okunurken değiştirilmesini önler.

```text
                   Sadece OKUMA
Delil Diski ──────────────────────── Analiz Bilgisayarı
           ──── WRITE BLOCKER ────
                   Yazma ENGELLİ

Donanımsal Write Blocker: Tableau, Wiebetech
Yazılımsal Write Blocker : Linux'ta "mount -o ro"
```

```bash
# Linux'ta salt okunur bağlama
sudo mount -o ro,noexec,noatime /dev/sdb1 /mnt/delil

# Mevcut bağlamayı salt okunura çevir
sudo blockdev --setro /dev/sdb
sudo blockdev --getro /dev/sdb   # 1 ise salt okunur
```

---

## 💽 Adli İmaj Alma

### dd (Disk Dump)

```bash
# Basit imaj alma
sudo dd if=/dev/sdb of=/media/imaj/delil.img bs=4M status=progress

# Hash ile birlikte
sudo dd if=/dev/sdb bs=4M status=progress | \
  tee delil.img | \
  md5sum > delil.img.md5

# Doğrulama
md5sum -c delil.img.md5
```

### dcfldd (Gelişmiş dd)

```bash
# Hash hesaplayarak imaj al
sudo dcfldd if=/dev/sdb of=/media/imaj/delil.img \
  hash=sha256 \
  hashlog=/media/imaj/delil.sha256 \
  hashwindow=1G \
  bs=4M \
  status=on

# Bölünmüş imaj al (her 4 GB'lık parça)
sudo dcfldd if=/dev/sdb of=/media/imaj/delil.img \
  split=4G splitformat=aa
```

### FTK Imager (Windows GUI)

```text
File → Create Disk Image
  Image Type: E01 (EnCase — sıkıştırma + metadata)
  Source: Physical Drive
  
  Destination:
    Image Destination Folder: D:\Imajlar\
    Image Filename: VAKA-2024-001
    Compression: 6
    Fragment Size: 4096 MB

  Evidence Item Information:
    Case Number: 2024-INC-042
    Evidence Number: EV-001
    Unique Description: Samsung 1TB SSD
    Examiner: Ahmet Yilmaz
    Notes: Şüphelinin bilgisayarından alındı
```

### Guymager (Linux GUI)

```bash
sudo apt install guymager
sudo guymager

# GUI üzerinden:
# Kaynak diski seç → Acquire Image
# Format: EWF (E01) veya dd (Linux dd)
# SHA256 hash'i otomatik hesaplar
```

---

## 📁 İmaj Formatları

| Format | Uzantı | Açıklama |
|--------|--------|----------|
| Raw | .img / .dd | Birebir bit kopyası, sıkıştırma yok |
| E01 (EnCase) | .e01 | Sıkıştırma + metadata + hash |
| AFF | .aff | Açık kaynak, gelişmiş metadata |
| AFF4 | .aff4 | Modern, hızlı, şifreli |
| VMDK | .vmdk | VMware sanal disk |

---

## #️⃣ Hash Hesaplama ve Doğrulama

```bash
# MD5 (hızlı, çakışma riski var — bütünlük için yeterli)
md5sum /dev/sdb
md5sum delil.img

# SHA256 (önerilen)
sha256sum /dev/sdb > kaynak.sha256
sha256sum delil.img > imaj.sha256
diff kaynak.sha256 imaj.sha256   # Eşleşmeli!

# SHA1
sha1sum delil.img

# Birden fazla hash aynı anda
openssl dgst -md5 -sha1 -sha256 delil.img
```

---

## 🧠 Canlı Sistem — Volatil Delil Toplama

Sistem kapatılmadan önce RAM ve ağ durumunu topla.

```bash
# === RAM DUMP ===
# Linux
sudo dd if=/proc/kcore of=/media/usb/ram.img
sudo avml /media/usb/ram.img          # AVML aracı (tercih)
sudo lime-linux /media/usb/ram.lime   # LiME kernel modülü

# Windows
# WinPmem
winpmem_mini_x64.exe /media/usb/ram.raw

# DumpIt
DumpIt.exe /O ram.raw /T raw

# === AĞ DURUMU ===
netstat -antp > /media/usb/netstat.txt
ss -antp >> /media/usb/netstat.txt
ip route show > /media/usb/routes.txt

# === ÇALIŞAN PROSESLER ===
ps auxf > /media/usb/prosesler.txt
ls -la /proc/*/exe 2>/dev/null > /media/usb/proc_exe.txt

# === AÇIK DOSYALAR ===
lsof > /media/usb/lsof.txt

# === KULLANICI SESSİONLARI ===
who > /media/usb/who.txt
w >> /media/usb/who.txt
last > /media/usb/last.txt

# === ARP TABLOSU ===
arp -n > /media/usb/arp.txt
ip neigh > /media/usb/neigh.txt

# Tüm çıktılara zaman damgası
date -u > /media/usb/timestamp.txt
```

---

## 📸 Bellek (RAM) Toplama Araçları

```text
Windows:
  WinPmem   : Açık kaynak, önerilir
  DumpIt    : Hızlı, tek exe
  FTK Imager: GUI, güvenilir
  Magnet RAM Capture: Ücretsiz

Linux:
  AVML      : Microsoft'un açık kaynak aracı
  LiME      : Kernel modülü, kesin dump
  /proc/kcore: Hızlı ama eksik olabilir

macOS:
  osxpmem   : Volatility ekibinden
```

---

## 🌐 Ağ Trafiği Yakalama

```bash
# tcpdump ile yakalama
sudo tcpdump -i eth0 -w /media/usb/trafik.pcap

# Belirli IP'den gelen trafiği yakala
sudo tcpdump -i eth0 host 192.168.1.100 -w /media/usb/supheli.pcap

# Belirli port
sudo tcpdump -i eth0 port 443 -w /media/usb/https.pcap

# Wireshark ile
tshark -i eth0 -w /media/usb/trafik.pcap
```

---

## ✅ Delil Toplama Kontrol Listesi

```diff
Sahaya Gitmeden Önce:
+ Yetki belgesi / mahkeme kararı hazır
+ Write blocker (donanımsal tercih edilir)
+ Yeterli kapasitede temiz depolama medyası
+ Adli iş istasyonu ve araçlar (güncel, test edilmiş)
+ Zincir muhafaza formları
+ Fotoğraf makinesi / imza kalemi
+ Antistatik poşetler ve ambalaj malzemesi

Sahnede:
+ Ortamı fotoğrafla (cihazın konumu, ekran, kablolar)
+ Sistem açıksa → volatil delilleri önce topla
+ Hash değerlerini topla ve kaydet
+ Her delile benzersiz numara ver
+ Zincir muhafaza formunu doldur
+ Cihazları mühürle

Laboratuvarda:
+ Write blocker üzerinden bağla
+ Kaynak hash'i al
+ İmaj al (E01 veya dd)
+ İmaj hash'ini al ve kaynak ile karşılaştır
+ Analizi imaj üzerinde yap
```

---

## 🎯 Özet

```diff
+ Orijinal delile asla dokunma — imaj üzerinde analiz yap
+ Write blocker hem donanımsal hem yazılımsal olabilir
+ dd, dcfldd, FTK Imager temel imaj alma araçları
+ SHA256 ile hash al ve kaynak-imaj eşleşmesini doğrula
+ Volatil deliller (RAM, ağ, prosesler) sistem kapatılmadan toplanmalı
+ Tüm adımlar zincir muhafaza formuna kayıt edilmeli
+ E01 formatı metadata ve sıkıştırma avantajıyla önerilir
```
