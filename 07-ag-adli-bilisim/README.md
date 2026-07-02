# 🌐 Ağ Adli Bilişim

> Ağ trafiğinin yakalanması, PCAP analizi, protokol inceleme ve saldırı tespiti.

---

## 📡 Ağ Delili Kaynakları

```text
Pasif Kaynaklar (Yakalama):
  PCAP dosyaları       → Wireshark, tcpdump
  NetFlow kayıtları    → Router/switch istatistikleri
  IDS/IPS logları      → Snort, Suricata uyarıları
  Firewall logları     → Allow/Deny kayıtları
  Proxy logları        → HTTP trafik kayıtları
  DNS logları          → Sorgu kayıtları

Aktif Kaynaklar:
  SIEM korelasyonu     → Elastic, Splunk
  NDR sistemleri       → Darktrace, Vectra
```

---

## 🦈 Wireshark ile PCAP Analizi

```bash
# Komut satırı analizi — tshark
tshark -r trafik.pcap

# Belirli protokol filtrele
tshark -r trafik.pcap -Y "http"
tshark -r trafik.pcap -Y "dns"
tshark -r trafik.pcap -Y "smtp or pop or imap"

# İstatistikler
tshark -r trafik.pcap -q -z conv,tcp        # TCP konuşmaları
tshark -r trafik.pcap -q -z io,stat,0       # Trafik istatistiği
tshark -r trafik.pcap -q -z http,tree       # HTTP istatistiği

# IP adresi bazlı
tshark -r trafik.pcap -Y "ip.addr == 192.168.1.100"

# Büyük dosyalar
tshark -r trafik.pcap -Y "tcp.port == 4444"  # C2 tespiti
```

### Wireshark Filtreleri

```text
# İçerik arama
http contains "password"
http contains "login"
tcp contains "cmd.exe"

# DNS exfiltration şüphesi
dns.qry.name contains ".xyz"
dns.resp.len > 200              # Uzun DNS yanıtı

# Büyük transferler
frame.len > 1400
tcp.len > 1000

# Belirli User-Agent
http.user_agent contains "curl"
http.user_agent contains "python"

# POST istekleri
http.request.method == "POST"
```

---

## 📁 PCAP'tan Dosya Çıkarma

```bash
# NetworkMiner (GUI, Windows/Mono)
# PCAP'ı aç → Otomatik dosyaları çıkarır

# Wireshark GUI
# File → Export Objects → HTTP / IMF / SMB

# tshark ile
tshark -r trafik.pcap \
  --export-objects http,/cikartilan/http/
```

---

## 🔍 Saldırı Tespiti

### Port Tarama (Nmap / SYN Scan)

```text
Belirtiler:
  Tek kaynaktan → Çok farklı porta → Çok kısa sürede
  SYN → RST/ACK (kapalı port) tekrarı

Wireshark:
  tcp.flags.syn == 1 && tcp.flags.ack == 0
```

### C2 (Command & Control) Tespiti

```text
Belirtiler:
  Düzenli aralıklarla dış IP'ye bağlantı (beacon)
  Alışılmadık portlar (4444, 8080, 443 — ama sertifikasız)
  DNS uzun isimler veya alt domainler (DNS tünel)
  Şifreli trafik → Normal olmayan pattern

tshark -r trafik.pcap -Y "tcp.port == 4444"
tshark -r trafik.pcap -q -z conv,tcp | sort -k7 -n -r | head
```

### Veri Sızıntısı (Exfiltration)

```text
Belirtiler:
  İç → Dış yönde anormal yüksek trafik
  DNS TXT sorguları ile veri çıkarma
  ICMP payload anormal büyük
  Şifreli trafik yeni/bilinmeyen hedefe

tshark -r trafik.pcap -q -z conv,tcp | awk '{print $1,$5,$8,$10}'
```

---

## 🛠️ Ağ Analiz Araçları

```bash
# Zeek (Bro) — Bağlantı logları
zeek -r trafik.pcap
ls *.log
# conn.log, dns.log, http.log, ssl.log, files.log

# Suricata — IDS kuralı tabanlı
suricata -r trafik.pcap -l /output/
cat /output/fast.log   # Uyarılar

# NetworkMiner — Dosya çıkarma
mono NetworkMiner.exe trafik.pcap

# ngrep — Ağ grep
ngrep -I trafik.pcap "password" port 80
```

---

## 🎯 Özet

```diff
+ PCAP ağ trafiğinin birebir kaydıdır
+ Wireshark / tshark en temel analiz araçlarıdır
+ Zeek conn.log bağlantı istatistiklerini otomatik üretir
+ DNS, HTTP, SMTP protokolleri sızıntı analizi için kritik
+ Beacon trafik düzenli aralıklı C2 bağlantısına işaret eder
+ DNS exfiltration uzun subdomain sorgularıyla gerçekleşir
```
