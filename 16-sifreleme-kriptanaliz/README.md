# 🔐 Şifreleme & Kriptanaliz

> Şifrelenmiş delillerin tanımlanması, parola kırma yöntemleri, BitLocker/VeraCrypt analizi ve şifreli artefaktlarla çalışma.

---

## 📖 Adli Bilişimde Şifreleme Sorunu

```text
Saldırgan şifreleme kullandığında:
  ✗ Disk şifreli  → dd ile imaj alınır ama okunmaz
  ✗ Dosyalar şifreli → İçerik görünmez
  ✗ Ağ trafiği şifreli → PCAP'ta anlamsız veri
  ✗ Uygulama veritabanı şifreli → WhatsApp, Signal

Çözüm Yolları:
  → Parolayı bul (brute-force, dictionary, memory dump)
  → Anahtarı bul (RAM'de, hiberfil.sys'de, pagefile'da)
  → Zafiyeti sömür (zayıf uygulama, eski algoritma)
  → Şifrelenmemiş yedek/artefakt bul
```

---

## 💾 Tam Disk Şifreleme (FDE)

### BitLocker (Windows)

```text
BitLocker Koruma Modları:
  TPM Only          : Otomatik açılır, TPM çipi gerekli
  TPM + PIN         : Şifreli, PIN bilinmeli
  TPM + USB Key     : USB anahtar gerekli
  Parola            : Parola bilinmeli
  Recovery Key      : 48 haneli kurtarma anahtarı

Adli Bilişimde Yaklaşım:
  1. Recovery Key Microsoft hesabına / AD'e kayıtlı olabilir
  2. FVEK (Full Volume Encryption Key) RAM'de veya hibernation'da
  3. TPM Only → Sistem kapanmadan imaj al (sistem açıkken)
```

```bash
# BitLocker bilgisi (Windows)
manage-bde -status C:

# Recovery Key ile aç
manage-bde -unlock E: -RecoveryPassword 123456-789012-345678-901234-567890-123456-789012-345678

# Linux'ta BitLocker imajı aç (dislocker)
sudo dislocker -V /dev/sdb1 -p RECOVERY_KEY -- /mnt/bitlocker
sudo mount -o ro /mnt/bitlocker/dislocker-file /mnt/decrypted
```

### BitLocker Anahtarını RAM'den Çıkarma

```bash
# Bellek dumpından BitLocker FVEK çıkar
python3 vol.py -f ram.raw windows.bitlocker

# Volatility eski sürüm
python2 vol.py -f ram.raw --profile=Win10x64 bitlocker
```

### VeraCrypt / TrueCrypt

```bash
# VeraCrypt container bilgisi
veracrypt --text --info /dev/sdb

# Parola ile aç
veracrypt --text --mount /dev/sdb /mnt/vc --password="parola123"

# Anahtar dosyası ile
veracrypt --text --mount /dev/sdb /mnt/vc --keyfiles=/path/to/keyfile

# RAM'den VeraCrypt anahtarı
# Volatility: yadetector plugin
python2 vol.py -f ram.raw --profile=Win10x64 yadetector
```

---

## 🔑 Parola Kırma

### Hashcat (GPU Hızlandırmalı)

```bash
# Hash türleri
# -m 0    → MD5
# -m 100  → SHA1
# -m 1400 → SHA256
# -m 1800 → sha512crypt ($6$)
# -m 3200 → bcrypt
# -m 1000 → NTLM (Windows)
# -m 13100 → Kerberos TGS-REP (AS-REP Roasting)
# -m 13600 → WinZip
# -m 22600 → VeraCrypt
# -m 22100 → BitLocker

# Dictionary saldırısı
hashcat -m 1000 -a 0 ntlm_hashes.txt /usr/share/wordlists/rockyou.txt

# Brute-force (8 karakter, harf+rakam)
hashcat -m 1000 -a 3 ntlm_hashes.txt ?a?a?a?a?a?a?a?a

# Kural tabanlı (en etkili)
hashcat -m 1000 -a 0 ntlm_hashes.txt rockyou.txt -r rules/best64.rule

# Kombinasyon (iki wordlist birleştir)
hashcat -m 1000 -a 1 ntlm_hashes.txt wordlist1.txt wordlist2.txt

# Mask saldırısı (Tr1234 formatı)
hashcat -m 1000 -a 3 ntlm_hashes.txt ?u?l?l?d?d?d?d

# Hash türünü otomatik tanımlama
hashcat hash.txt --identify
```

### John the Ripper (CPU)

```bash
# Otomatik format tespiti
john hash.txt

# Format belirt
john --format=NT hash.txt
john --format=bcrypt hash.txt

# Wordlist kullan
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt

# Kural uygula
john --wordlist=rockyou.txt --rules=best64 hash.txt

# Devam ettir (kaldığı yerden)
john --restore

# Kırılan parolaları göster
john --show hash.txt
```

### Windows Hash Çıkarma

```bash
# secretsdump (Impacket)
python3 impacket/secretsdump.py -sam SAM -security SECURITY -system SYSTEM LOCAL

# reg save ile registry dosyalarını al (live sistem)
reg save HKLM\SAM sam.hive
reg save HKLM\SYSTEM system.hive
reg save HKLM\SECURITY security.hive

# Mimikatz ile
mimikatz# lsadump::sam
mimikatz# sekurlsa::logonpasswords
```

### Linux Hash Çıkarma

```bash
# /etc/shadow dosyasından
cat /etc/shadow
# root:$6$rounds=5000$salt$hash:...

# unshadow ile birleştir
unshadow /etc/passwd /etc/shadow > combined.txt
john combined.txt

# Hashcat ile
hashcat -m 1800 shadow_hash.txt rockyou.txt
```

---

## 🗜️ Şifreli Arşiv / Dosya Kırma

```bash
# ZIP parola kırma
zip2john supheli.zip > zip_hash.txt
john zip_hash.txt

hashcat -m 13600 zip_hash.txt rockyou.txt

# 7-Zip
7z2john supheli.7z > sevenz_hash.txt
john sevenz_hash.txt

# RAR
rar2john supheli.rar > rar_hash.txt
john rar_hash.txt
hashcat -m 13000 rar_hash.txt rockyou.txt

# PDF parola
pdf2john supheli.pdf > pdf_hash.txt
john pdf_hash.txt
hashcat -m 10500 pdf_hash.txt rockyou.txt

# Office belgeler
office2john supheli.docx > office_hash.txt
john office_hash.txt
hashcat -m 9600 office_hash.txt rockyou.txt  # DOCX 2013+
```

---

## 🔑 Şifreleme Analizi

### Zayıf Uygulama Şifreleme

```bash
# XOR şifre kırma (basit)
python3 << 'EOF'
data = open('sifreli.bin', 'rb').read()
# Tek bayt XOR dene
for key in range(256):
    decoded = bytes([b ^ key for b in data])
    if b'MZ' in decoded or b'%PDF' in decoded or b'PK' in decoded:
        print(f"Anahtar: {key} (0x{key:02X})")
        open(f'decoded_{key}.bin', 'wb').write(decoded)
EOF

# Base64 + XOR kombinasyonu
import base64
data = base64.b64decode("SGVsbG8gV29ybGQ=")
```

### TLS Traffic Analizi

```bash
# SSLKEYLOGFILE ile TLS şifresini çöz (Firefox/Chrome)
export SSLKEYLOGFILE=/tmp/ssl_keys.log
firefox &

# Wireshark'ta:
# Edit → Preferences → Protocols → TLS → (Pre)-Master-Secret log filename
# ssl_keys.log dosyasını göster → Trafik çözülür

# tshark ile
tshark -r trafik.pcap -o "tls.keylog_file:ssl_keys.log" \
  -Y "http" -T fields -e http.host -e http.request.uri
```

---

## 🔎 Hiberfil.sys ve Pagefile.sys

```text
hiberfil.sys : Uyku modunda RAM içeriği → Bellek artefaktları!
pagefile.sys : Taşan RAM → Şifrelenmemiş veri parçaları

Her iki dosya da RAM'de olan her şeyi içerebilir:
  VeraCrypt / BitLocker anahtarları
  Parolalar (cleartext)
  Şifreli mesaj içerikleri (çözülmüş hali)
```

```bash
# Volatility ile hiberfil.sys analizi
python3 vol.py -f hiberfil.sys windows.info
python3 vol.py -f hiberfil.sys windows.pslist

# Strings çıkarma
strings -e l hiberfil.sys | grep -iE "password|passwd|secret|key"
strings pagefile.sys | grep -iE "password|passwd"

# Bulk Extractor ile
bulk_extractor -o output/ hiberfil.sys
cat output/passwords.txt
```

---

## 🎯 Özet

```diff
+ BitLocker Recovery Key → AD veya Microsoft hesabında aranır
+ BitLocker/VeraCrypt anahtarları RAM ve hiberfil.sys'de bulunabilir
+ NTLM hash → hashcat -m 1000 ile kırılır
+ Dictionary + kural saldırısı brute-force'tan çok daha etkili
+ zip2john / rar2john / office2john ilgili hash formatını çıkarır
+ SSLKEYLOGFILE TLS trafiğini çözmeyi sağlar
+ hiberfil.sys ve pagefile.sys şifresiz bellek artefaktı içerebilir
+ Zayıf XOR şifreler tek bayt deneme ile kırılabilir
```
