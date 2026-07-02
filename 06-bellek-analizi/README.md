# 🧠 Bellek Analizi

> RAM, çalışan prosesler, ağ bağlantıları, şifreleme anahtarları ve kötü amaçlı yazılız izlerini barındıran en değerli volatil delildir.

---

## 💡 Neden Bellek Analizi?

```text
RAM'de Bulunabilenler:
  ✓ Çalışan prosesler (gizlenmiş olanlar dahil)
  ✓ Ağ bağlantıları ve açık socketler
  ✓ Açık dosyalar ve handle'lar
  ✓ Şifreleme anahtarları (BitLocker, TrueCrypt)
  ✓ Parolalar (clear-text)
  ✓ Tarayıcı geçmişi ve form verileri
  ✓ Clipbord içeriği
  ✓ Process injection izleri
  ✓ Rootkit ve fileless malware kalıntıları
```

---

## 📸 RAM Dump Alma

```bash
# Linux — AVML (Azure, AWS, GCP destekler)
sudo avml /media/usb/ram.lime

# Linux — LiME (Loadable Kernel Module)
git clone https://github.com/504ensicsLabs/LiME
cd LiME/src && make
sudo insmod lime.ko "path=/media/usb/ram.lime format=lime"

# Windows — WinPmem
winpmem_mini_x64.exe ram.raw

# Windows — DumpIt
DumpIt.exe

# macOS — osxpmem
sudo ./osxpmem -o ram.aff4
```

---

## 🔬 Volatility 3 ile Analiz

```bash
# Profil tespiti gerekmez (Volatility 3)
# Python ile çalıştır:
python3 vol.py -f ram.lime [plugin]

# KISA TAKIM:
VOL="python3 vol.py -f ram.lime"
```

### Sistem Bilgisi

```bash
$VOL windows.info          # Windows versiyon bilgisi
$VOL windows.cmdline       # Komut satırı argümanları
$VOL windows.envars        # Ortam değişkenleri
```

### Proses Analizi

```bash
# Çalışan proseslerin listesi (ağaç görünümü)
$VOL windows.pstree

# Detaylı proses listesi
$VOL windows.pslist

# Gizlenmiş prosesleri bul (DKOM saldırıları)
$VOL windows.psscan

# pslist vs psscan karşılaştır → Fark = Rootkit!
$VOL windows.pslist > pslist.txt
$VOL windows.psscan > psscan.txt
diff pslist.txt psscan.txt

# Proses DUMP et (çalışan exe'yi diske yaz)
$VOL -o output/ windows.procdump --pid 1234
```

### Ağ Bağlantıları

```bash
# Aktif ve kapalı ağ bağlantıları
$VOL windows.netstat
$VOL windows.netscan

# Çıktı örneği:
# Offset  Proto  LocalAddr:Port  ForeignAddr:Port  State   PID  Process
# 0xab12  TCPv4  192.168.1.5:49234  185.100.1.1:443  ESTABLISHED  4892  chrome.exe
# 0xcd34  TCPv4  0.0.0.0:4444      0.0.0.0:0         LISTEN       1234  malware.exe
# ↑ Port 4444 = Metasploit default → ŞÜPHELİ!
```

### DLL ve Modül Analizi

```bash
# Prosese yüklenen DLL'ler
$VOL windows.dlllist --pid 1234

# Çekirdeğe yüklenen sürücüler
$VOL windows.driverscan
$VOL windows.modules

# Yüklü modüllerde gizlenmiş olanlar
$VOL windows.modscan
```

### Enjeksiyon ve Gizli Kod Tespiti

```bash
# Şüpheli bellek bölgeleri (inject edilmiş kod)
$VOL windows.malfind

# Çıktı örneği:
# PID    Process   Start       End         Tag  Protection
# 1234   svchost   0x00400000  0x0040ffff  VadS PAGE_EXECUTE_READWRITE
# → Yazılabilir + çalıştırılabilir = ŞÜPHELİ

# Shellcode veya PE header tespiti
$VOL windows.malfind --dump -o output/

# Hollowing (proses boşaltma) tespiti
$VOL windows.hollowprocesses
```

### Kayıt Defteri (Registry) Bellek Analizi

```bash
$VOL windows.registry.hivelist    # Yüklü hive'lar
$VOL windows.registry.printkey --key "SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
$VOL windows.registry.userassist  # Çalıştırılan programlar
```

### Dosya ve Artefakt

```bash
# Bellekte açık dosyalar
$VOL windows.filescan
$VOL windows.dumpfiles --virtaddr 0xABCDEF

# Clipboard
$VOL windows.clipboard

# Tarayıcı verisi (Chrome, IE)
$VOL windows.iehistory
```

---

## 🐧 Linux Bellek Analizi

```bash
$VOL="python3 vol.py -f ram.lime"

$VOL linux.pslist
$VOL linux.pstree
$VOL linux.bash           # Bash geçmişi (cleartext!)
$VOL linux.netstat
$VOL linux.lsof           # Açık dosyalar
$VOL linux.malfind        # Şüpheli bölgeler
$VOL linux.check_creds    # Kernel credential değişiklikleri
```

---

## 🎯 Şüpheli Proses Analizi Kontrol Listesi

```text
Her proses için sor:

1. İsim meşru mu?
   svchost.exe → Meşru ama "svch0st.exe", "scvhost.exe" → SAHTE

2. Doğru konumdan mı çalışıyor?
   svchost.exe → C:\Windows\System32\ olmak zorunda
   Başka yerden çalışıyorsa → ŞÜPHELİ

3. Parent process doğru mu?
   svchost.exe parent → services.exe olmalı
   cmd.exe parent → explorer.exe (kullanıcı) veya svchost.exe
   cmd.exe parent → word.exe → ŞÜPHELİ (macro çalıştı!)

4. Ağ bağlantısı meşru mu?
   word.exe + TCP 443 dışa → ŞÜPHELİ

5. DLL'ler imzalı mı?
   İmzasız DLL → Process injection şüphesi
```

---

## 🏆 Bellek İçinden Parola Çıkarma

```bash
# LSASS prosesini dump et
$VOL windows.lsadump        # LSA secret'lar
$VOL windows.hashdump        # NTLM hash'leri

# Mimikatz ile (canlı sistemde)
mimikatz# sekurlsa::logonpasswords

# Bellek dumptan Mimikatz
mimikatz# sekurlsa::minidump lsass.dmp
mimikatz# sekurlsa::logonpasswords
```

---

## 🎯 Özet

```diff
+ RAM volatil: Güç kesilince her şey gider — önce topla
+ Volatility 3 Windows ve Linux bellek analizi için temel araç
+ pstree + psscan karşılaştırması gizli prosesleri ortaya çıkarır
+ malfind inject edilmiş veya shellcode içeren bellek bölgelerini bulur
+ Ağ bağlantıları (netstat) C2 tespiti için kritik
+ LSASS dumpı NTLM hash ve cleartext parola içerebilir
+ Proses parent-child ilişkisi anomali tespitinde kilit role sahip
```
