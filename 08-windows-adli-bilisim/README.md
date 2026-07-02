# 🪟 Windows Adli Bilişim

> Windows sistemlerindeki adli artefaktlar: Registry, Event Log, Prefetch, LNK, Jump List, SRUM ve daha fazlası.

---

## 🗺️ Windows Artefakt Haritası

```text
Kullanıcı Aktivitesi:
  NTUSER.DAT          → Kullanıcı registry (RecentDocs, UserAssist)
  LNK Dosyaları       → Son açılan dosyalar
  Jump Lists          → Uygulamaların son dosyaları
  Shellbags           → Gezilen klasörler
  Prefetch (.pf)      → Çalıştırılan programlar

Sistem:
  Event Log (.evtx)   → Güvenlik, sistem, uygulama olayları
  Registry Hives      → Sistem yapılandırması
  $MFT                → Dosya sistemi kayıtları
  SRUM                → Sistem Kaynak Kullanım İzleme
  Amcache / Shimcache → Program çalıştırma geçmişi
```

---

## 📋 Windows Event Log Analizi

### Kritik Event ID'ler

```text
Kimlik Doğrulama:
  4624 → Başarılı oturum açma
  4625 → Başarısız oturum açma (brute-force!)
  4634 → Oturum kapatma
  4648 → Farklı kimlik bilgileriyle oturum açma
  4768 → Kerberos TGT istendi
  4769 → Kerberos servis bileti istendi
  4771 → Kerberos ön kimlik doğrulama başarısız

Hesap Yönetimi:
  4720 → Yeni kullanıcı hesabı oluşturuldu
  4722 → Hesap etkinleştirildi
  4723 → Parola değiştirme girişimi
  4724 → Parola sıfırlama
  4728 → Gruba üye eklendi (Domain Admins!)
  4732 → Yerel gruba üye eklendi

Proses:
  4688 → Yeni proses oluşturuldu
  4689 → Proses sonlandırıldı

Ağ Paylaşımı:
  5140 → Ağ paylaşımına erişildi
  5145 → Paylaşım dosyasına erişildi

PowerShell:
  4103 → PowerShell modül logu
  4104 → PowerShell script bloğu (obfuscation tespiti)

Servis:
  7045 → Yeni servis yüklendi (persistence!)
  7036 → Servis durumu değişti
```

### Event Log Analizi Komutları

```powershell
# PowerShell ile
Get-WinEvent -LogName Security | Where-Object {$_.Id -eq 4625} | Select-Object TimeCreated, Message

# Belirli tarih aralığı
Get-WinEvent -LogName Security | Where-Object {
  $_.TimeCreated -gt '2024-06-01' -and
  $_.Id -eq 4624
}

# EVTX dosyasını oku (offline analiz)
Get-WinEvent -Path C:\case\Security.evtx | Where-Object {$_.Id -eq 4688}
```

```bash
# Linux'ta EVTX analizi
python3 -m pip install python-evtx
evtx_dump.py Security.evtx | grep -i "4625"

# Eric Zimmerman — EvtxECmd
EvtxECmd.exe -f Security.evtx --csv output\
```

---

## 🗝️ Registry Analizi

### Kritik Registry Konumları

```text
Otomatik Başlatma (Persistence):
  HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
  HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce
  HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
  HKLM\SYSTEM\CurrentControlSet\Services

Son Çalıştırılan Programlar:
  HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\UserAssist
  HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\AppCompatCache (Shimcache)
  HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Amcache.hve

Son Açılan Dosyalar:
  HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs
  HKCU\SOFTWARE\Microsoft\Office\16.0\Word\File MRU

Ağ Bağlantıları:
  HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\NetworkList\Profiles
  (Önceden bağlanılan Wi-Fi ağları)

USB Cihazları:
  HKLM\SYSTEM\CurrentControlSet\Enum\USBSTOR
  HKLM\SYSTEM\CurrentControlSet\Enum\USB
```

```bash
# RegRipper ile
rip.pl -r NTUSER.DAT -p userassist
rip.pl -r SYSTEM -p usbstor
rip.pl -r SOFTWARE -p run

# Registry Explorer (GUI — Eric Zimmerman)
# Hive dosyasını aç → Timeline görüntüle
```

---

## ⚡ Prefetch Analizi

```text
Konum: C:\Windows\Prefetch\*.pf
İçerik:
  - Programın adı
  - Son 8 çalıştırma zamanı
  - Çalıştırılma sayısı
  - Yüklenen DLL'ler
  - Erişilen dosyalar

Örnek: NOTEPAD.EXE-89305D47.pf
  → Notepad çalıştırıldı, hash: 89305D47
```

```bash
# PECmd.exe — Eric Zimmerman
PECmd.exe -f NOTEPAD.EXE-89305D47.pf
PECmd.exe -d C:\Windows\Prefetch\ --csv output\

# Tüm prefetch → CSV
PECmd.exe -d C:\Windows\Prefetch\ --csv . --csvf prefetch.csv
```

---

## 🔗 LNK ve Jump List Analizi

```bash
# LNK Dosyaları
# %APPDATA%\Microsoft\Windows\Recent\*.lnk
# → Hedef dosya yolu, oluşturma/değiştirme zamanı, Volume Serial Number

# LECmd.exe
LECmd.exe -f dosya.lnk
LECmd.exe -d "%APPDATA%\Microsoft\Windows\Recent\" --csv output\

# Jump Lists
# %APPDATA%\Microsoft\Windows\Recent\AutomaticDestinations\*.automaticDestinations-ms
JLECmd.exe -f dosya.automaticDestinations-ms
```

---

## 🛡️ SRUM (System Resource Usage Monitor)

```text
Konum: C:\Windows\System32\sru\SRUDB.dat
İçerik:
  - Uygulama ağ kullanımı (hangi app ne kadar veri gönderdi)
  - Uygulama CPU/bellek kullanımı
  - 30-60 günlük geçmiş
  - Silinmiş uygulamalar bile kayıtlı
```

```bash
# SrumECmd.exe — Eric Zimmerman
SrumECmd.exe -f SRUDB.dat --csv output\

# Analiz: Hangi uygulama ne kadar dış veri gönderdi?
# → Veri sızıntısı tespiti!
```

---

## 🎯 Özet

```diff
+ Windows Event Log güvenlik olaylarının temel kaydıdır
+ 4624/4625 oturum açma, 4688 proses oluşturma kritik ID'ler
+ Registry Run anahtarları persistence tespiti için ilk bakılacak yer
+ Prefetch silinen programların çalıştığını kanıtlar
+ LNK dosyaları hedef dosyanın gerçek yolunu içerir
+ SRUM ağ kullanımını uygulama bazında 30-60 gün tutar
+ Eric Zimmerman araçları (PECmd, LECmd, EvtxECmd) ücretsiz ve güçlüdür
```
