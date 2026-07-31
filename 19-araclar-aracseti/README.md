# 🧰 Araçlar & Araç Seti

> Adli bilişimde kullanılan ücretsiz ve ticari araçların kapsamlı rehberi: kurulum, temel kullanım ve ne zaman hangi aracın tercih edileceği.

---

## 🗂️ Araç Kategorileri

```text
├── Adli Dağıtımlar (İşletim Sistemi)
├── Disk & İmaj Araçları
├── Bellek Analizi
├── Ağ Analizi
├── Windows Artefakt Araçları
├── Malware Analizi
├── Mobil Adli Bilişim
├── Parola Kırma
├── OSINT
└── SIEM & Log Yönetimi
```

---

## 💿 Adli Bilişim Dağıtımları

### SIFT Workstation (SANS)

```bash
# Ubuntu 20.04 LTS üzerine kurulum
sudo apt install -y wget
wget https://raw.githubusercontent.com/teamdfir/sift-saltstack/master/sift/install.sh
sudo bash install.sh

# Önemli araçlar:
# Autopsy, Volatility, log2timeline, Rekall
# The Sleuth Kit, dc3dd, ewftools
# RegRipper, exiftool, NetworkMiner

# Kullanıma hazır distro:
# https://www.sans.org/tools/sift-workstation/
```

### Kali Linux (Penetrasyon + Adli Bilişim)

```bash
# Adli bilişim meta paketi
sudo apt install kali-tools-forensics

# İçerdiği araçlar: Autopsy, Binwalk, Bulk Extractor,
# dc3dd, dcfldd, foremost, Guymager, Volatility3
# RegRipper, scalpel, exiftool, steghide, zsteg
```

### Tsurugi Linux (Adli Bilişim Odaklı)

```text
İtalyan DFIR topluluğunun geliştirdiği distro
https://tsurugi-linux.org/
1000+ önceden kurulu araç
Akış analizi, malware analizi, mobil adli bilişim
```

### REMnux (Malware Analizi)

```bash
# Docker ile
docker pull remnux/remnux-distro
docker run --rm -it remnux/remnux-distro bash

# VM olarak
# https://remnux.org/
# İçerir: Ghidra, FLOSS, CAPE, Cuckoo, Wireshark, Zeek
```

---

## 💾 Disk & İmaj Araçları

### FTK Imager (Ücretsiz, Windows)

```text
Kaynak: https://www.exterro.com/ftk-imager
Lisans: Ücretsiz

Özellikler:
  ✓ E01, AFF, DD, SMART imaj formatları
  ✓ RAM dump
  ✓ Dosya sistemi önizleme
  ✓ Yerleşik hash hesaplama
  ✓ Güvenli sil (wipe)

Kullanım:
  File → Create Disk Image → Physical Drive
  → Hedef format: E01
  → Otomatik MD5 + SHA1 hesaplar
```

### Autopsy (Ücretsiz, Cross-Platform)

```bash
# Linux kurulum
sudo apt install autopsy

# Veya indirme
# https://www.autopsy.com/download/

# Önemli modüller:
# ✓ Hash Lookup (NSRL veritabanı)
# ✓ Keyword Search
# ✓ Email Parser
# ✓ EXIF Parser
# ✓ Extension Mismatch Detector
# ✓ Recent Activity
# ✓ Android Analyzer
# ✓ Plaso (timeline)
```

### The Sleuth Kit (TSK) — Komut Satırı

```bash
sudo apt install sleuthkit

# Temel komutlar
mmls disk.img              # Bölüm tablosu
fsstat -o 2048 disk.img    # Dosya sistemi bilgisi
fls -r -o 2048 disk.img    # Dosya listesi (recursive)
istat -o 2048 disk.img 45  # İnode bilgisi
icat -o 2048 disk.img 45   # İnode içeriği

# Silinen dosyalar
ils -f ntfs disk.img       # İnode listesi (silinmişler dahil)
fls -r -d disk.img         # Sadece silinmiş dosyalar

# Zaman çizelgesi
fls -r -m / disk.img > body.txt
mactime -b body.txt -d 2024-01-01 > timeline.txt
```

---

## 🧠 Bellek Analizi

### Volatility 3 (Ücretsiz, Cross-Platform)

```bash
# Kurulum
git clone https://github.com/volatilityfoundation/volatility3
cd volatility3
pip3 install -r requirements.txt

# Temel kullanım
python3 vol.py -f ram.raw windows.pslist
python3 vol.py -f ram.raw windows.netscan
python3 vol.py -f ram.raw windows.malfind

# Semboller (Windows için)
python3 vol.py -f ram.raw -s symbols/ windows.info

# Linux analizi
python3 vol.py -f ram.lime linux.pslist
python3 vol.py -f ram.lime linux.bash
```

### AVML (Linux RAM Dump)

```bash
# Microsoft'un açık kaynak RAM dump aracı
wget https://github.com/microsoft/avml/releases/latest/download/avml
chmod +x avml
sudo ./avml /tmp/ram.lime
```

---

## 🌐 Ağ Analizi

### Wireshark / tshark

```bash
# Kurulum
sudo apt install wireshark tshark

# PCAP analizi
tshark -r trafik.pcap -Y "http" -T fields -e http.host -e http.request.uri

# İstatistik
tshark -r trafik.pcap -q -z io,stat,60
tshark -r trafik.pcap -q -z conv,tcp

# Dosya çıkarma
tshark -r trafik.pcap --export-objects http,/çıktı/
```

### Zeek (Bro)

```bash
sudo apt install zeek

# PCAP analizi
zeek -r trafik.pcap
ls *.log
# conn.log, dns.log, http.log, ssl.log, files.log, weird.log

# Önemli log alanları
head -5 conn.log
head -5 http.log

# Suricata
suricata -r trafik.pcap -l /çıktı/ -c /etc/suricata/suricata.yaml
cat /çıktı/fast.log
```

---

## 🪟 Windows Artefakt Araçları (Eric Zimmerman)

```bash
# İndir: https://ericzimmerman.github.io/#!index.md

# Araç listesi ve kullanımı:
# MFTECmd    → $MFT analizi
MFTECmd.exe -f $MFT --csv çıktı\

# PECmd      → Prefetch analizi
PECmd.exe -d C:\Windows\Prefetch\ --csv çıktı\

# LECmd      → LNK dosyası analizi
LECmd.exe -d "%APPDATA%\Microsoft\Windows\Recent\" --csv çıktı\

# JLECmd     → Jump List analizi
JLECmd.exe -d "%APPDATA%\Microsoft\Windows\Recent\AutomaticDestinations\" --csv çıktı\

# EvtxECmd   → Event Log analizi
EvtxECmd.exe -d C:\Windows\System32\winevt\Logs\ --csv çıktı\

# SrumECmd   → SRUM veritabanı
SrumECmd.exe -f C:\Windows\System32\sru\SRUDB.dat --csv çıktı\

# RBCmd      → Recycle Bin analizi
RBCmd.exe -d C:\$Recycle.Bin\ --csv çıktı\

# ShellBagsExplorer → Shellbag analizi (GUI)

# AmcacheParser → Amcache.hve analizi
AmcacheParser.exe -f Amcache.hve --csv çıktı\

# AppCompatCacheParser → Shimcache
AppCompatCacheParser.exe -f SYSTEM --csv çıktı\
```

### KAPE (Kroll Artifact Parser and Extractor)

```bash
# Hızlı triage — Tüm artefaktları topla ve ayrıştır
kape.exe --tsource C: \
         --tdest E:\Çıktı\Artefaktlar \
         --target !SANS_Triage \
         --module !EZParser \
         --msource E:\Çıktı\Artefaktlar \
         --mdest E:\Çıktı\Raporlar

# Uzak sistemden toplama (KAPE + Velociraptor)
```

### Sysinternals (Microsoft)

```bash
# Canlı sistem analizi için kritik araçlar
Autoruns.exe       # Otomatik başlatma noktaları
Process Explorer   # Gelişmiş görev yöneticisi
Process Monitor    # Gerçek zamanlı dosya/registry/ağ izleme
TCPView.exe        # Anlık ağ bağlantıları
Strings.exe        # Dosyadan string çıkarma
PsExec.exe         # Uzak komut çalıştırma
Handle.exe         # Açık dosya handle'ları
```

---

## 🦠 Malware Analizi Araçları

### FLOSS (FireEye FLARE)

```bash
pip install flare-floss

# Obfuscated string'leri çöz
floss malware.exe
floss malware.exe --only-decoded-strings

# JSON çıktı
floss --json malware.exe > strings.json
```

### Ghidra (NSA, Ücretsiz)

```bash
# Kurulum
wget https://github.com/NationalSecurityAgency/ghidra/releases/download/Ghidra_11.0_build/ghidra_11.0_PUBLIC_20231222.zip
unzip ghidra_*.zip
cd ghidra_*
./ghidraRun

# GUI: File → New Project → Import File → malware.exe
# Analysis → Auto Analyze → tümünü seç → Analyze
```

### YARA

```bash
sudo apt install yara

# Kural tara
yara kural.yar malware.exe

# Klasör tara
yara -r kurallar/ /şüpheli/klasör/

# YARA-Python
pip install yara-python
python3 -c "import yara; rules = yara.compile('kural.yar'); matches = rules.match('malware.exe'); print(matches)"
```

---

## 📱 Mobil Araçlar

```bash
# ALEAPP (Android)
git clone https://github.com/abrignoni/ALEAPP
pip3 install -r requirements.txt
python3 aleapp.py -i /android_verisi/ -o /çıktı/ -t fs

# iLEAPP (iOS)
git clone https://github.com/abrignoni/iLEAPP
python3 iLEAPP.py -i /ios_backup/ -o /çıktı/ -t backup

# ADB
adb devices
adb pull /sdcard/ ./android_verisi/
adb backup -all -f backup.ab
```

---

## 🔑 Parola Kırma

```bash
# Hashcat
hashcat -m 1000 ntlm.txt rockyou.txt        # NTLM
hashcat -m 3200 bcrypt.txt rockyou.txt      # bcrypt
hashcat -m 22100 bitlocker.txt rockyou.txt  # BitLocker

# John the Ripper
john --wordlist=rockyou.txt hash.txt
john --format=NT --wordlist=rockyou.txt hash.txt
john --show hash.txt

# Format dönüştürücüler
zip2john dosya.zip > hash.txt
pdf2john dosya.pdf > hash.txt
office2john dosya.docx > hash.txt
```

---

## 🔎 OSINT Araçları

```bash
# theHarvester — Email, subdomain, IP toplama
theHarvester -d sirket.com -b google,bing,shodan

# Maltego (GUI) — İlişki haritası

# Shodan — Internet cihaz arama
shodan search "org:Hedef Şirket"

- **Dark-Moon** - GPL-3.0 lisanslı, otonom yapay zeka destekli sızma testi platformu; keşif ve exploit doğrulama çıktılarıyla olay müdahale ekiplerinin sömürülebilirliği teyit etmesine yardımcı olur. Kendi sunucunuzda çalışır. https://github.com/ASCIT31/Dark-Moon
# OSINT Framework
# https://osintframework.com/

# SpiderFoot
pip install spiderfoot
spiderfoot -s hedef.com -m all -o çıktı.html
```

---

## 📊 SIEM & Log Yönetimi

```bash
# Elastic Stack (ELK)
# Elasticsearch + Logstash + Kibana

# Winlogbeat ile Windows log gönderimi
winlogbeat.exe -e -c winlogbeat.yml

# Filebeat ile Linux log gönderimi
filebeat -e -c filebeat.yml

# Splunk Free (500 MB/gün)
# https://www.splunk.com/en_us/download.html

# Graylog (açık kaynak)
# Docker ile hızlı kurulum
docker run --name graylog -p 9000:9000 graylog/graylog:5.0
```

---

## 📋 Araç Seçim Rehberi

| Görev | Ücretsiz | Ticari |
|-------|----------|--------|
| Disk İmaj | FTK Imager, dd | EnCase, FTK |
| Disk Analizi | Autopsy, TSK | EnCase, X-Ways |
| Bellek | Volatility 3, AVML | Magnet AXIOM |
| Windows Artefakt | EZ Tools, KAPE | Magnet AXIOM |
| Ağ | Wireshark, Zeek | NetworkMiner Pro |
| Mobil | ALEAPP, iLEAPP, ADB | Cellebrite UFED |
| Malware | Ghidra, FLOSS, CAPE | IDA Pro, BinNavi |
| Log/SIEM | ELK, Graylog | Splunk Enterprise |
| Parola | Hashcat, John | Passware, Elcomsoft |

---

## 🎯 Özet

```diff
+ SIFT Workstation ve Tsurugi Linux hazır adli bilişim dağıtımlarıdır
+ Volatility 3 bellek analizi için temel araçtır
+ Eric Zimmerman araçları Windows artefaktları için vazgeçilmezdir
+ KAPE hızlı triage için tüm artefaktları toplar ve ayrıştırır
+ Autopsy grafik arayüzlü kapsamlı disk analizi platformudur
+ Ghidra ve FLOSS malware tersine mühendislik için ücretsiz ve güçlüdür
+ Zeek otomatik bağlantı logları üretir (conn.log, http.log, dns.log)
+ Tüm araçlar önceden test edilmeli ve güncel tutulmalıdır
```
