# 🔍 Adli Bilişim — A'dan Z'ye Türkçe Rehber

<div align="center">

![Adli Bilişim](https://img.shields.io/badge/Adli%20Bilişim-A'dan%20Z'ye-blue?style=for-the-badge&logo=search)
![Türkçe](https://img.shields.io/badge/Dil-Türkçe-red?style=for-the-badge)
![Bölüm](https://img.shields.io/badge/Bölüm-20-green?style=for-the-badge)
![Lisans](https://img.shields.io/badge/Lisans-MIT-yellow?style=for-the-badge)

**Türkiye'nin en kapsamlı açık kaynaklı Adli Bilişim (Digital Forensics) eğitim deposu.**

[Başlangıç](#-nasıl-başlamalı) · [Bölümler](#-içerik-tablosu) · [Araçlar](#-araç-seti) · [Katkı](#-katkıda-bulun)

</div>

---

## 📌 Bu Depo Nedir?

**Adli Bilişim** (Digital Forensics / Cyber Forensics), dijital ortamlarda işlenen suçları veya siber olayları aydınlatmak amacıyla delil toplama, koruma, analiz ve raporlama süreçlerini kapsayan bilim dalıdır.

Bu depo; siber güvenlik uzmanları, adli bilişim analistleri, hukuk teknolojisi profesyonelleri ve bu alana yeni başlayanlar için **sıfırdan ileri seviyeye** tam Türkçe kaynak sunar.

```text
Delil Toplama → İmaj Alma → Analiz → Raporlama → Mahkeme
```

---

## 🎯 Kimler İçin?

```diff
+ Siber Güvenlik Uzmanları ve SOC Analistleri
+ Adli Bilişim Araştırmacıları (DFIR)
+ Bilgisayar Mühendisliği ve Hukuk Öğrencileri
+ Savcılık ve Emniyet Bilişim Suçları Birimleri
+ Olay Müdahale (Incident Response) Ekipleri
+ Penetrasyon Test Uzmanları
+ Siber Sigorta ve Risk Analistleri
+ CTF (Capture the Flag) Yarışmacıları
```

---

## 📚 İçerik Tablosu

| # | Bölüm | Açıklama |
|---|-------|----------|
| 01 | [Temel Kavramlar](./01-temel-kavramlar/README.md) | Adli bilişim nedir, tarihçe, temel prensipler |
| 02 | [Hukuki Çerçeve](./02-hukuki-cerceve/README.md) | TCK, KVKK, delil hukuku, zincir muhafaza |
| 03 | [Delil Toplama](./03-delil-toplama/README.md) | Adli imaj alma, write-blocker, hash doğrulama |
| 04 | [Disk Analizi](./04-disk-analizi/README.md) | MBR/GPT, partition, silinmiş dosya kurtarma |
| 05 | [Dosya Sistemi Analizi](./05-dosya-sistemi-analizi/README.md) | NTFS, FAT32, ext4, metadata, zaman damgaları |
| 06 | [Bellek Analizi](./06-bellek-analizi/README.md) | RAM dump, Volatility, process analizi |
| 07 | [Ağ Adli Bilişim](./07-ag-adli-bilisim/README.md) | PCAP analizi, Wireshark, trafik inceleme |
| 08 | [Windows Adli Bilişim](./08-windows-adli-bilisim/README.md) | Registry, Event Log, artefaktlar |
| 09 | [Linux Adli Bilişim](./09-linux-adli-bilisim/README.md) | Bash history, syslog, cron, inode analizi |
| 10 | [Mobil Adli Bilişim](./10-mobil-adli-bilisim/README.md) | Android/iOS imaj alma, uygulama verileri |
| 11 | [Bulut Adli Bilişim](./11-bulut-adli-bilisim/README.md) | AWS/Azure/GCP log analizi, SaaS delilleri |
| 12 | [Malware Analizi](./12-malware-analizi/README.md) | Statik/dinamik analiz, sandbox, tersine mühendislik |
| 13 | [Log Analizi](./13-log-analizi/README.md) | Windows/Linux logları, SIEM, korelasyon |
| 14 | [E-posta Adli Bilişim](./14-email-adli-bilisim/README.md) | Header analizi, phishing tespiti, SPF/DKIM |
| 15 | [Steganografi](./15-steganografi/README.md) | Gizli veri tespiti, araçlar, teknikler |
| 16 | [Şifreleme & Kriptanaliz](./16-sifreleme-kriptanaliz/README.md) | Şifreli deliller, parola kırma, BitLocker |
| 17 | [Olay Müdahale](./17-olay-mudahale/README.md) | IR süreçleri, PICERL, playbook'lar |
| 18 | [Raporlama](./18-raporlama/README.md) | Adli rapor yazımı, mahkeme ifadesi, standartlar |
| 19 | [Araçlar & Araç Seti](./19-araclar-aracseti/README.md) | Autopsy, FTK, Volatility, Wireshark ve daha fazlası |
| 20 | [Gerçek Vaka Senaryoları](./20-gercek-vaka-senaryolari/README.md) | Ransomware, veri sızıntısı, insider threat |

---

## 🗺️ Öğrenme Yol Haritası

```text
┌─────────────────────────────────────────────────────────────┐
│                    BAŞLANGIÇ SEVİYE                         │
│  01 Temel Kavramlar → 02 Hukuki Çerçeve → 03 Delil Toplama │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│                     ORTA SEVİYE                             │
│  04 Disk → 05 Dosya Sistemi → 06 Bellek → 07 Ağ            │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│                    PLATFORM BAZLI                           │
│  08 Windows → 09 Linux → 10 Mobil → 11 Bulut               │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│                    İLERİ SEVİYE                             │
│  12 Malware → 13 Log → 14 E-posta → 15 Stego → 16 Kripto   │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│                   PROFESYONEL SEVİYE                        │
│     17 Olay Müdahale → 18 Raporlama → 20 Vaka Senaryoları  │
└─────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Araç Seti

Her bölümde kullanılan başlıca araçlar:

```yaml
Disk & İmaj:
  - Autopsy          : Açık kaynak adli bilişim platformu
  - FTK Imager       : Adli imaj alma (ücretsiz)
  - dd / dcfldd      : Linux imaj alma
  - Guymager         : GUI tabanlı imaj aracı

Bellek Analizi:
  - Volatility 3     : RAM analizi framework
  - Rekall           : Bellek adli bilişim
  - WinPmem          : Windows RAM dump

Ağ Analizi:
  - Wireshark        : Paket analizi
  - NetworkMiner     : PCAP'tan dosya çıkarma
  - Zeek (Bro)       : Ağ izleme
  - Suricata         : IDS/IPS

Malware Analizi:
  - REMnux           : Malware analiz distro
  - CAPE Sandbox     : Dinamik analiz
  - Ghidra           : NSA tersine mühendislik
  - IDA Free         : Disassembler

Log & SIEM:
  - Elastic Stack    : SIEM platformu
  - Splunk Free      : Log analizi
  - Graylog          : Açık kaynak log

Mobil:
  - Cellebrite UFED  : Kurumsal mobil adli bilişim
  - Oxygen Forensics : Mobil veri çıkarma
  - ADB              : Android debug bridge

Şifreleme:
  - Hashcat          : GPU parola kırma
  - John the Ripper  : CPU parola kırma
  - Elcomsoft        : Ticari şifre çözme

Dağıtımlar:
  - SIFT Workstation : SANS adli bilişim distro
  - Kali Linux       : Penetrasyon + adli bilişim
  - Tsurugi Linux    : Adli bilişim odaklı
  - CAINE            : Computer Aided INvestigation
```

---

## 📜 Adli Bilişim Süreci

```text
1. 🔒 KORUMA   →  Delili değiştirme, write-blocker, zincir muhafaza
2. 📦 TOPLAMA  →  Adli imaj alma, hash değeri (MD5/SHA256)
3. 🔍 İNCELEME →  İmaj üzerinde analiz, orijinal dokunulmaz
4. 📊 ANALİZ   →  Artefakt analizi, zaman çizelgesi, korelasyon
5. 📝 RAPORLAMA→  Teknik + hukuki rapor, mahkeme belgesi
```

---

## 🏆 Sertifikasyon Yol Haritası

```text
Başlangıç:
  CompTIA Security+
  CompTIA CySA+

Orta:
  GCFE  (GIAC Certified Forensic Examiner)
  GCFA  (GIAC Certified Forensic Analyst)
  eCDFP (eLearnSecurity Digital Forensics Professional)

İleri:
  EnCE  (EnCase Certified Examiner)
  CFCE  (Certified Forensic Computer Examiner)
  CHFI  (EC-Council Computer Hacking Forensic Investigator)

Uzman:
  GNFA  (GIAC Network Forensic Analyst)
  GREM  (GIAC Reverse Engineering Malware)
  GCIH  (GIAC Certified Incident Handler)
```

---

## 🧪 Lab Ortamı Kurulumu

```bash
# SIFT Workstation (Ubuntu tabanlı)
# https://www.sans.org/tools/sift-workstation/
sudo apt install sift

# Volatility 3
git clone https://github.com/volatilityfoundation/volatility3
pip3 install -r requirements.txt

# Autopsy (Linux)
wget https://github.com/sleuthkit/autopsy/releases/...

# REMnux (Malware analiz için sanal makine)
# https://remnux.org/
```

---

## 📖 Her Bölümde Ne Var?

```diff
+ Kavram açıklaması ve teorik altyapı
+ ASCII diyagramlar ve akış şemaları
+ Gerçek araç komutları ve çıktı örnekleri
+ Adım adım analiz senaryoları
+ CTF çözüm teknikleri
+ Sınav ve mülakat soruları
+ İleri okuma kaynakları
```

---

## ⚖️ Etik Kullanım Bildirimi

> [!WARNING]
> Bu depodaki bilgiler **yalnızca eğitim, araştırma ve yasal adli bilişim çalışmaları** için hazırlanmıştır. Başkalarına ait sistemlere izinsiz erişim, delil karartma veya yasadışı amaçlarla kullanım **Türk Ceza Kanunu** başta olmak üzere ilgili mevzuat kapsamında **suç teşkil eder**. Tüm analizlerin yetkili ortamlarda yapılması zorunludur.

---

## 🤝 Katkıda Bulun

```bash
# Fork'la
git fork https://github.com/kullanici/adli-bilisim

# Klonla
git clone https://github.com/SENIN_KULLANICI_ADIN/adli-bilisim

# Yeni dal oluştur
git checkout -b yeni-bolum/bulut-adli-bilisim

# Değişikliklerini ekle
git add . && git commit -m "feat: bulut adli bilişim bölümü eklendi"

# Pull Request aç
git push origin yeni-bolum/bulut-adli-bilisim
```

---

## ⭐ Destek

Bu proje işinize yaradıysa:

```
⭐ Repoya yıldız bırakın   → Daha fazla kişiye ulaşalım
🍴 Fork'layın              → Kendi notlarınızı ekleyin
📢 Paylaşın               → Topluluğu büyütelim
🐛 Issue açın             → Hataları düzeltelim
```

---

<div align="center">

**Hazırlayan:** Türk Siber Güvenlik Topluluğu

*"Dijital izler silinmez, yalnızca bulunmayı bekler."*

![Stars](https://img.shields.io/github/stars/kullanici/adli-bilisim?style=social)
![Forks](https://img.shields.io/github/forks/kullanici/adli-bilisim?style=social)

</div>
