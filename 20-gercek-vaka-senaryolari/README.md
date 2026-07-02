# 🎯 Gerçek Vaka Senaryoları

> Tüm adli bilişim konularının bir araya geldiği gerçekçi vaka çalışmaları: ransomware, insider threat, veri sızıntısı, CEO fraud ve APT soruşturması.

---

## 📁 Senaryo 1: Ransomware Saldırısı

### Olay Özeti

```text
Tarih: Pazartesi sabahı 08:00
Bildirim: Çalışanlar dosyalarını açamadıklarını bildiriyor
           Masaüstünde "READ_ME_DECRYPT.txt" dosyası var
Etki: 3 sunucu, 47 iş istasyonu, NAS cihazı etkilendi
```

### Soruşturma Adımları

```bash
# 1. Sistemleri ağdan izole et
# 2. Ransom notunu oku → Ransomware türünü tespit et

cat READ_ME_DECRYPT.txt
# --- KIMDI? ---
# ID Ransomware'e yükle → "LockBit 3.0"
# No More Ransom: https://www.nomoreransom.org → Decryptor yok

# 3. Patient Zero'yu bul — Kim ilk çalıştırdı?
# Windows Event Log 4688 analizi
Get-WinEvent -LogName Security | Where-Object {
    $_.Id -eq 4688 -and
    $_.TimeCreated -gt "2024-06-14 18:00" -and
    $_.TimeCreated -lt "2024-06-15 09:00"
} | Select-Object TimeCreated, @{N='Process';E={$_.Properties[5].Value}}, @{N='CmdLine';E={$_.Properties[8].Value}}

# 4. İlk giriş noktasını bul
# Phishing mi? RDP brute-force mu? Zafiyet mi?
grep "Failed password" /var/log/auth.log | awk '{print $11}' | sort | uniq -c | sort -rn
# veya Event ID 4625 analizi

# 5. Lateral movement izini takip et
# SMB trafiği — 4648, 4624 Type 3 olayları
Get-WinEvent -LogName Security | Where-Object {
    $_.Id -eq 4624 -and $_.Properties[8].Value -eq 3  # Network logon
} | Select-Object TimeCreated, @{N='Source';E={$_.Properties[18].Value}}, @{N='User';E={$_.Properties[5].Value}}

# 6. Malware örneğini al (etkilenmemiş sistemden)
# KAPE ile artefakt topla
kape.exe --tsource C: --tdest E:\VAKA-001\ --target !SANS_Triage

# 7. Ransom binary'sini analiz et
sha256sum ransom.exe
# VirusTotal → IOC'ları al
strings ransom.exe | grep -iE "https?://|\.onion"  # C2 adresleri

# 8. Şifreli dosyaları koru — yedekten geri yükle
# Yedek etkilendi mi? Test et
```

### Zaman Çizelgesi (Örnek)

```text
Cuma 23:47  → Phishing e-postası açıldı (muhasebe@sirket.com)
Cuma 23:51  → Word makrosu çalıştı → PowerShell → Payload indirildi
Cuma 23:52  → C2 bağlantısı kuruldu (185.220.101.55:443)
Cumartesi 00:14 → Mimikatz çalıştırıldı → Admin hash alındı
Cumartesi 00:31 → DC01'e lateral movement (PsExec)
Cumartesi 00:45 → Etki alanı admin yetkisi alındı
Cumartesi 02:15 → Şifreleme başladı (3 sunucu)
Pazartesi 08:00 → Kullanıcılar dosyalara erişemediğini fark etti
```

### Sonuç ve Öneriler

```text
Kök neden: Makro etkin Word belgesi içeren phishing
Etki: 3 sunucu, 47 iş istasyonu, tahmini 48 saat iş kaybı
Yedek durumu: NAS yedekleri de etkilendi (aynı ağ segmenti)

Öneriler:
  1. Makroları devre dışı bırak (Group Policy)
  2. Email filtrelemesini güçlendir (.exe, .js, .vbs ekleri engelle)
  3. MFA zorunlu hale getir
  4. Yedekleri ağdan izole et (3-2-1 kuralı)
  5. EDR çözümü kurulumu
  6. Kullanıcı farkındalık eğitimi
```

---

## 📁 Senaryo 2: Insider Threat — Veri Sızıntısı

### Olay Özeti

```text
Bildirim: Rakip firmada eski çalışanın 6 ay önce götürdüğü
          müşteri listesinin kullanıldığı öğrenildi.
Şüpheli : Satış müdürü — 6 ay önce rakibe geçti.
Görev   : Ayrılmadan önce ne götürdü?
```

### Soruşturma

```bash
# 1. DLP log analizi — USB ve bulut transferleri
# (DLP sistemi varsa)
grep "supheli_kullanici" dlp.log | grep -E "USB|OneDrive|Dropbox|Gmail"

# 2. M365 Unified Audit Log — son 6 ayın tüm aktivitesi
Search-UnifiedAuditLog -StartDate "2023-12-01" -EndDate "2024-06-01" \
    -UserIds "satis.muduru@sirket.com" \
    -Operations "FileAccessed,FileDownloaded,FileSyncUploadedFull" | Export-Csv audit.csv

# 3. SharePoint / OneDrive erişim logları
# Hangi dosyaları indirdi?
Get-SPOUserActivity -UserPrincipalName "satis.muduru@sirket.com"

# 4. Email gönderim analizi — kişisel adrese forward mu yaptı?
Search-MailboxAuditLog -Identity "satis.muduru@sirket.com" \
    -LogonTypes Owner \
    -Operations SendAs,Send \
    -StartDate "2024-05-01" -EndDate "2024-06-01" |
    Where-Object {$_.ExternalAccess -eq $true}

# 5. USB cihaz kaydı (Windows Registry)
# HKLM\SYSTEM\CurrentControlSet\Enum\USBSTOR
rip.pl -r SYSTEM -p usbstor

# Event ID 4663 — Dosya erişimi (Obje auditing aktifse)
Get-WinEvent -LogName Security | Where-Object {
    $_.Id -eq 4663 -and $_.Message -like "*musteri_listesi*"
}

# 6. SRUM analizi — Ne kadar veri gönderildi?
SrumECmd.exe -f SRUDB.dat --csv çıktı\
# → Hangi uygulama ne kadar dış veri gönderdi?

# 7. Baskı logları — Fiziksel kopyalama
# C:\Windows\System32\spool\PRINTERS\ log
```

### Bulgular

```text
Ayrılmadan 3 gün önce (2024-05-28):
  ✓ 14:23 — "Musteri_DB_2024.xlsx" indirildi (SharePoint)
  ✓ 14:31 — "Teklif_Şablonları.zip" indirildi (SharePoint)
  ✓ 14:45 — USB cihazı takıldı (SanDisk 64GB, SN: XXXXX)
  ✓ 15:02 — 2 dosya kişisel Gmail adresine e-posta ile gönderildi

Kanıtlar:
  → M365 Audit Log (FileDownloaded, Send)
  → USB kayıt: USBSTOR registry
  → Email: Exchange transport log
```

---

## 📁 Senaryo 3: CEO Fraud (BEC)

### Olay Özeti

```text
Olay: Muhasebe, "CEO"dan gelen e-posta talimatıyla
      1.2 milyon TL yurt dışına transfer yaptı.
Soru: E-posta sahte mi? Sistem ele geçirildi mi?
```

### E-posta Analizi

```bash
# Orijinal e-postayı al (.eml veya .msg)
python3 << 'EOF'
import email

with open("ceo_email.eml", "rb") as f:
    msg = email.message_from_bytes(f.read())

print("=== Başlık Analizi ===")
print("From:", msg["From"])
print("Reply-To:", msg["Reply-To"])
print("Return-Path:", msg["Return-Path"])

print("\n=== Received Satırları (Alttan Oku) ===")
for i, received in enumerate(reversed(msg.get_all("Received", []))):
    print(f"\nAdım {i+1}:")
    print(received)

print("\n=== Kimlik Doğrulama ===")
print(msg.get("Authentication-Results", "YOK"))
print("DKIM:", msg.get("DKIM-Signature", "YOK")[:50])
EOF

# Sonuç analizi:
# From: ceo@sirket.com (görünen)
# Reply-To: ceo@s1rket.com (farklı! Homoglyph: i → 1)
# SPF: FAIL → sirket.com gönderenin IP'sine izin vermiyor
# DKIM: none → İmzalanmamış
# Gerçek gönderen IP: 185.220.101.99 (Romanya)

# Sistem ele geçirildi mi kontrol et
# CEO'nun M365 hesabı giriş logları
Get-AzureADAuditSignInLogs -Filter "userPrincipalName eq 'ceo@sirket.com'" |
    Select-Object CreatedDateTime, IPAddress, Location, RiskState

# Şüpheli giriş: Romanya IP → Impossible Travel!
```

### Bulgular

```text
E-posta sahte olduğu kanıtlandı:
  ✓ Reply-To: farklı domain (homoglyph saldırısı)
  ✓ SPF: FAIL
  ✓ DKIM: none
  ✓ Gönderen IP: 185.220.101.99 → Tor exit node

CEO hesabı: Ele GEÇİRİLMEDİ
  → M365 loglarında şüpheli giriş yok
  → Saldırgan e-posta sahteliği kullandı (hesaba girmedi)
```

---

## 📁 Senaryo 4: APT Soruşturması

### Olay Özeti

```text
Tehdit istihbarat firması: "Devlet destekli APT grubunun
sirket.com'u hedef aldığı bilgisi alındı"
Bulgular: Dış IP'ye şüpheli outbound bağlantı var
```

### Soruşturma

```bash
# 1. Şüpheli IP'yi OSINT ile araştır
whois 185.220.101.55
curl "https://www.virustotal.com/api/v3/ip_addresses/185.220.101.55" -H "x-apikey: KEY"
# Shodan, AbuseIPDB, AlienVault OTX

# 2. Ağ loglarında bu IP'yi ara
grep "185.220.101.55" /var/log/firewall.log
tshark -r trafik.pcap -Y "ip.addr == 185.220.101.55"

# Beacon interval analizi (düzenli bağlantı = C2)
grep "185.220.101.55" conn.log | awk '{print $1}' | sort

# 3. Hangi iç sistem bağlandı?
grep "185.220.101.55" conn.log | awk '{print $3}' | sort | uniq -c

# 4. Etkilenen sistemin belleğini al
sudo avml /tmp/etkilenen_ram.lime

# 5. Volatility ile analiz
python3 vol.py -f etkilenen_ram.lime windows.malfind
python3 vol.py -f etkilenen_ram.lime windows.netscan | grep "185.220.101.55"
python3 vol.py -f etkilenen_ram.lime windows.pstree

# 6. MITRE ATT&CK ile haritalama
# Tespit edilen TTP'leri ATT&CK matrisine yerleştir
# T1566.001 → Spearphishing Attachment
# T1059.001 → PowerShell
# T1055     → Process Injection
# T1003.001 → LSASS Memory (Mimikatz)
# T1021.001 → RDP (Lateral Movement)
# T1041     → Exfiltration Over C2 Channel
```

### MITRE ATT&CK Özet

```text
Initial Access:  T1566.001 Phishing Attachment
Execution:       T1059.001 PowerShell, T1204.002 Malicious File
Persistence:     T1053.005 Scheduled Task, T1547.001 Registry Run
Privilege Esc:   T1055 Process Injection, T1078 Valid Accounts
Defense Evasion: T1070.001 Clear Windows Event Logs
Credential:      T1003.001 LSASS Memory
Lateral:         T1021.001 RDP
Exfiltration:    T1041 Exfiltration Over C2 Channel
```

---

## 📁 Senaryo 5: CTF — Adli Bilişim Sorusu

### Soru: "Saldırgan hangi dosyayı çaldı?"

```bash
# Disk imajı verildi: challenge.img

# 1. Yapıyı keşfet
mmls challenge.img
# Partition 1: NTFS, offset 2048

# 2. Dosya sistemi listesi
fls -r -o 2048 challenge.img

# 3. Zaman çizelgesi oluştur
fls -r -m / -o 2048 challenge.img > body.txt
mactime -b body.txt > timeline.txt
sort -t'|' -k1 timeline.txt | tail -50
# Son oluşturulan/değiştirilen dosyalar

# 4. Silinmiş dosyaları bul
fls -r -d -o 2048 challenge.img
# * = Silinmiş

# 5. Silinen dosyayı kurtar
icat -o 2048 challenge.img 45 > kurtarilan.dat
file kurtarilan.dat
strings kurtarilan.dat

# 6. Bellek analizi (ram.raw varsa)
python3 vol.py -f ram.raw windows.pstree
python3 vol.py -f ram.raw windows.cmdline
python3 vol.py -f ram.raw windows.filescan | grep -i flag

# 7. Steganografi var mı?
binwalk resim.jpg
zsteg resim.png
steghide extract -sf resim.jpg

# FLAG: FLAG{adli_bilisim_ustasi_2024}
```

---

## 🎯 Tüm Senaryolar İçin Evrensel Metodoloji

```text
1. KORUMA  → Orijinali değiştirme, hash al
2. KAPSAM  → Hangi sistemler, hangi zaman dilimi?
3. TRİAJ   → Hızlı önceliklendirme, kritik sistemi önce al
4. ZİNCİR  → Belge, belge, belge!
5. ANALİZ  → Disk → Bellek → Ağ → Log sırasıyla
6. ZAMANÇİZ→ Her olayı kronolojik tabloya ekle
7. IOC     → IP, domain, hash, araç adları çıkar
8. RAPOR   → Bulgular olgusal, tarafsız, tekrarlanabilir
```

---

## 🎯 Özet

```diff
+ Ransomware: Patient Zero → İlk giriş → Lateral movement → Şifreleme zinciri
+ Insider Threat: DLP + Email + USB + SharePoint logları birlikte analiz edilmeli
+ BEC/CEO Fraud: E-posta başlığı + SPF/DKIM/DMARC gerçeği ortaya koyar
+ APT: MITRE ATT&CK ile TTP haritalama tehdit aktörünü tanımlar
+ CTF: fls -d silinmiş dosyalar, mactime zaman sırası, zsteg/binwalk gizli veri
+ Tüm vakalarda zaman çizelgesi hikayeyi anlatır
+ Metodoloji: Koru → Topla → Analiz et → Raporla
```
