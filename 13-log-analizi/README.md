# 📋 Log Analizi

> Windows Event Log, Linux Syslog, web sunucu logları ve SIEM korelasyonu ile olay aydınlatma.

---

## 🎯 Log Analizinin Amacı

```text
Ne oldu?     → Olay türü
Ne zaman?    → Zaman damgası
Kim yaptı?   → Kullanıcı / IP
Nereden?     → Kaynak host / IP
Neye yaptı?  → Hedef sistem / dosya / servis
Nasıl yaptı? → Kullanılan araç / yöntem
```

---

## 🪟 Windows Event Log

### Log Konumları

```text
C:\Windows\System32\winevt\Logs\
  Security.evtx        → Oturum açma, nesne erişimi, hesap yönetimi
  System.evtx          → Servis, donanım, sürücü olayları
  Application.evtx     → Uygulama hataları ve bilgileri
  Microsoft-Windows-PowerShell%4Operational.evtx → PS logları
  Microsoft-Windows-Sysmon%4Operational.evtx     → Sysmon (varsa)
  Microsoft-Windows-TaskScheduler%4Operational.evtx → Zamanlanmış görev
  Microsoft-Windows-TerminalServices-*.evtx → RDP olayları
```

### Kritik Event ID'ler Özet Tablosu

```text
Kategori         EventID  Açıklama
─────────────────────────────────────────────────────
Oturum Açma      4624     Başarılı giriş
                 4625     Başarısız giriş
                 4634     Oturum kapatma
                 4648     Farklı kimlikle giriş (RunAs)
                 4672     Özel ayrıcalık atandı (admin giriş)
                 4776     NTLM kimlik doğrulama

Hesap Yönetimi   4720     Hesap oluşturuldu
                 4726     Hesap silindi
                 4728     Global grup üyesi eklendi
                 4732     Yerel grup üyesi eklendi
                 4738     Hesap değiştirildi

Proses           4688     Proses oluşturuldu
                 4689     Proses sonlandı
                 4698     Zamanlanmış görev oluşturuldu

Nesne Erişimi    4663     Nesneye erişim
                 4656     Nesne tanıtıcı talep edildi

Ağ               5156     Ağ bağlantısı izin verildi
                 5157     Ağ bağlantısı engellendi

Servis           7045     Yeni servis kuruldu
                 7036     Servis başladı/durdu

PowerShell       4103     Modül günlüğü
                 4104     Script block günlüğü
                 4105     Script başladı
                 4106     Script bitti

RDP              4778     RDP oturumu yeniden bağlandı
                 4779     RDP oturumu kesildi
                 TerminalServices-LocalSessionManager
                 21       RDP giriş başarılı
                 23       RDP oturum kapatma
                 24       RDP bağlantı kesildi
                 25       RDP oturum yeniden bağlandı
```

### Windows Log Analizi Komutları

```powershell
# Son 100 başarısız giriş
Get-WinEvent -LogName Security |
  Where-Object {$_.Id -eq 4625} |
  Select-Object -First 100 |
  Select-Object TimeCreated,
    @{N='User';E={$_.Properties[5].Value}},
    @{N='IP';E={$_.Properties[19].Value}},
    @{N='Logon Type';E={$_.Properties[10].Value}}

# Belirli kullanıcının tüm aktivitesi
Get-WinEvent -LogName Security |
  Where-Object {$_.Message -like "*hedef.kullanici*"} |
  Sort-Object TimeCreated |
  Format-Table TimeCreated, Id, Message -Wrap

# PowerShell komut geçmişi (loglanmışsa)
Get-WinEvent -LogName 'Microsoft-Windows-PowerShell/Operational' |
  Where-Object {$_.Id -eq 4104} |
  Select-Object TimeCreated, Message

# 4688 — Proses analizi (komut satırı argümanları)
Get-WinEvent -LogName Security |
  Where-Object {$_.Id -eq 4688} |
  ForEach-Object {
    [PSCustomObject]@{
      Time    = $_.TimeCreated
      Process = $_.Properties[5].Value
      CmdLine = $_.Properties[8].Value
      ParentPID = $_.Properties[7].Value
    }
  } | Where-Object {$_.Process -match "powershell|cmd|wscript|cscript|mshta|rundll32"}
```

---

## 🐧 Linux Log Analizi

### Temel Log Dosyaları

```bash
# Auth log — kimlik doğrulama
/var/log/auth.log           # Debian/Ubuntu
/var/log/secure             # RHEL/CentOS

# Sistem logları
/var/log/syslog             # Debian/Ubuntu
/var/log/messages           # RHEL/CentOS

# Kernel
/var/log/kern.log
dmesg

# Uygulama logları
/var/log/nginx/access.log
/var/log/nginx/error.log
/var/log/apache2/access.log
/var/log/mysql/error.log
```

### Linux Log Analiz Komutları

```bash
# SSH brute-force saldırısı tespiti
grep "Failed password" /var/log/auth.log | \
  awk '{print $11}' | sort | uniq -c | sort -rn | head -20

# Başarılı SSH girişler
grep "Accepted" /var/log/auth.log | \
  awk '{print $1,$2,$3,$9,$11}' | sort

# Root oturum açmalar
grep "session opened for user root" /var/log/auth.log

# sudo kötüye kullanımı
grep "sudo" /var/log/auth.log | grep -v "pam_unix"

# Belirli IP'nin tüm aktivitesi
grep "192.168.1.100" /var/log/auth.log /var/log/syslog

# Son X dakikadaki loglar
awk -v d="$(date --date='60 minutes ago' '+%b %e %H:%M')" \
  '$0 >= d' /var/log/syslog
```

---

## 🌐 Web Sunucu Log Analizi

### Apache / Nginx Access Log Formatı

```text
Combined Log Format:
IP - Kullanıcı [Tarih] "Metod URI Protokol" StatusKodu Boyut "Referer" "UserAgent"

Örnek:
185.220.101.1 - - [15/Jun/2024:14:23:01 +0300] "GET /admin/login HTTP/1.1" 200 4821 "-" "python-requests/2.28.0"
                                                                                              ↑ Otomasyon aracı!
```

```bash
# En çok istek yapan IP'ler
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -20

# 404 hataları (dizin tarama tespiti)
grep " 404 " access.log | awk '{print $7}' | sort | uniq -c | sort -rn | head -20

# SQL injection denemeleri
grep -iE "union.*select|select.*from|' or '1'='1|drop table" access.log

# XSS denemeleri
grep -iE "<script>|javascript:|onerror=|onload=" access.log

# Şüpheli User-Agent'lar
awk -F'"' '{print $6}' access.log | sort | uniq -c | sort -rn | \
  grep -iE "sqlmap|nikto|nmap|masscan|zgrab|curl|python|wget"

# POST isteklerindeki büyük veriler (exfiltration)
awk '$7=="POST" && $10>10000' access.log

# Belirli saatlerde anormal artış
awk '{print $4}' access.log | cut -d: -f2 | sort | uniq -c | sort -rn
```

---

## 🔭 Sysmon ile Gelişmiş Logging

```xml
<!-- Sysmon yapılandırması — Temel kurallar -->
<Sysmon schemaversion="4.82">
  <EventFiltering>
    <!-- Proses oluşturma (EventID 1) -->
    <RuleGroup name="ProcessCreate" groupRelation="or">
      <ProcessCreate onmatch="include">
        <Image condition="end with">powershell.exe</Image>
        <Image condition="end with">cmd.exe</Image>
        <Image condition="end with">wscript.exe</Image>
        <Image condition="end with">mshta.exe</Image>
        <Image condition="end with">rundll32.exe</Image>
      </ProcessCreate>
    </RuleGroup>

    <!-- Ağ bağlantısı (EventID 3) -->
    <NetworkConnect onmatch="exclude">
      <DestinationPort condition="is">80</DestinationPort>
      <DestinationPort condition="is">443</DestinationPort>
    </NetworkConnect>
  </EventFiltering>
</Sysmon>
```

```bash
# Sysmon kurulum
sysmon64.exe -accepteula -i sysmon-config.xml

# Sysmon Event ID'leri:
# 1  → Proses oluşturma
# 2  → Dosya oluşturma zamanı değişti
# 3  → Ağ bağlantısı
# 7  → Image yüklendi (DLL)
# 8  → CreateRemoteThread
# 10 → Proses erişimi (LSASS dump!)
# 11 → Dosya oluşturma
# 12 → Registry oluşturma
# 13 → Registry değer ayarlama
# 22 → DNS sorgusu
# 23 → Dosya silme
```

---

## 📊 SIEM ile Log Korelasyonu

### Elastic Stack (ELK) ile

```bash
# Filebeat ile log gönder
filebeat -e -c filebeat.yml

# Kibana'da sorgu:
# event.code: 4625 AND winlog.event_data.IpAddress: *

# KQL örneği — brute force tespiti
event.code: 4625
| stats count by source.ip, user.name, @timestamp
| where count > 10
```

### Sigma Kuralı ile Korelasyon

```yaml
# sigma/rules/supheli_powershell.yml
title: Şüpheli PowerShell Çalıştırma
status: experimental
logsource:
  product: windows
  service: security
detection:
  selection:
    EventID: 4688
    NewProcessName|endswith: '\powershell.exe'
    CommandLine|contains:
      - '-enc '
      - '-EncodedCommand'
      - 'IEX'
      - 'Invoke-Expression'
      - 'DownloadString'
  condition: selection
falsepositives:
  - Meşru yönetim scriptleri
level: high
```

```bash
# Sigma kuralını farklı SIEM formatlarına çevir
sigma convert -t splunk rules/supheli_powershell.yml
sigma convert -t elastic-query rules/supheli_powershell.yml
sigma convert -t qradar rules/supheli_powershell.yml
```

---

## ⏱️ Zaman Çizelgesi Korelasyonu

```bash
# Farklı log kaynaklarını birleştir
# 1. Windows Event Log → CSV
EvtxECmd.exe -d C:\Windows\System32\winevt\Logs\ --csv . --csvf events.csv

# 2. Web log → CSV
awk '{print $4","$1","$7","$9}' access.log > web.csv

# 3. Auth log → CSV
awk '{print $1" "$2" "$3","$6","$9","$11}' /var/log/auth.log > auth.csv

# 4. Hepsini birleştirip sırala
cat events.csv web.csv auth.csv | sort > master_timeline.csv

# 5. Belirli zaman dilimini filtrele
awk -F, '$1 >= "2024-06-15T14:00" && $1 <= "2024-06-15T16:00"' master_timeline.csv
```

---

## 🎯 Özet

```diff
+ Log analizi "ne oldu, ne zaman, kim yaptı" sorularını cevaplar
+ Windows 4624/4625/4688 oturum ve proses olayları için kritik
+ Sysmon Windows log kalitesini dramatik şekilde artırır
+ Web sunucu logları SQL injection, XSS, dizin tarama tespiti sağlar
+ SIEM korelasyonu tek kaynak yetersiz kalındığında devreye girer
+ Sigma kuralları SIEM bağımsız tehdit tespiti için standarttır
+ Zaman çizelgesi farklı log kaynaklarını kronolojik olarak birleştirir
```
