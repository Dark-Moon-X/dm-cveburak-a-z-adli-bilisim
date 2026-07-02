# 🚨 Olay Müdahale (Incident Response)

> Siber olayın tespitinden kapanmasına kadar tüm süreç: ekip organizasyonu, iletişim, containment, eradication ve lessons learned.

---

## 📖 Olay Müdahale Nedir?

```text
Siber olay meydana geldiğinde hasarı minimize etmek,
kurtarma süresini kısaltmak ve tekrarını önlemek için
uygulanan yapılandırılmış süreç.
```

---

## 🔄 PICERL Çerçevesi (SANS)

```text
P → Preparation    (Hazırlık)
I → Identification (Tanımlama)
C → Containment    (Kısıtlama)
E → Eradication    (Yok Etme)
R → Recovery       (Kurtarma)
L → Lessons Learned (Alınan Dersler)
```

### P — Hazırlık

```text
Hazırlıkta yapılması gerekenler:

Ekip:
  ✓ IR ekibini tanımla (kim, görev, iletişim)
  ✓ Servis anlaşmaları (retainer — hızlı destek için)
  ✓ Hukuki ve iletişim ekibini dahil et

Araçlar:
  ✓ IR araç kutusu hazır (USB, laptop, yazılımlar)
  ✓ Log toplama ve merkezi SIEM aktif
  ✓ EDR (Endpoint Detection & Response) kurulu
  ✓ Ağ akış logları (NetFlow/IPFIX) etkin

Süreç:
  ✓ Playbook'lar yazılmış (ransomware, veri ihlali, insider...)
  ✓ Yetkilendirme matrisi net (kim neye karar verir)
  ✓ İletişim planı (ne zaman yönetim, ne zaman basın, ne zaman hukuk?)
  ✓ Masa üstü tatbikatları (tabletop exercise)
  ✓ Yedek ve kurtarma prosedürleri test edilmiş

Yasal:
  ✓ KVKK ihlal bildirimi süreci (72 saat!)
  ✓ Sigorta şirketi iletişim bilgileri
  ✓ Dış hukuk danışmanı bilgileri
```

### I — Tanımlama

```text
Olay nasıl tespit edildi?
  → SIEM alarmı
  → Kullanıcı bildirimi
  → Tehdit istihbaratı
  → Dış bildirim (FBI, CISA, sektör paylaşımı)
  → Ransom notu!

İlk Değerlendirme Soruları:
  □ Hangi sistemler etkilendi?
  □ Ne zaman başladı? (Patient Zero)
  □ Saldırı devam ediyor mu?
  □ Kritik veri sızdı mı?
  □ Olay türü nedir? (Ransomware, APT, insider, veri ihlali...)
  □ Etkinin büyüklüğü nedir? (P1/P2/P3)
```

```bash
# Hızlı sistem triage
# Windows
wmic process list brief > processes.txt
netstat -ano > network.txt
ipconfig /all > network_config.txt
systeminfo > sysinfo.txt
net user > users.txt
net localgroup administrators > admins.txt
schtasks /query /fo CSV > scheduled_tasks.csv
reg export HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run autorun.reg
dir C:\Users\ /s /tc > user_files.txt

# Linux
ps auxf > processes.txt
ss -antp > network.txt
who && last > sessions.txt
crontab -l > cron.txt
ls -la /tmp /dev/shm > tmp_files.txt
find / -mtime -1 -type f 2>/dev/null > recent_files.txt
```

### C — Kısıtlama (Containment)

```text
Kısa Vadeli Kısıtlama (Anında):
  → Etkilenen sistemleri ağdan izole et
  → Tehdit aktörünün C2 bağlantısını kes
  → Etkilenen hesapları devre dışı bırak / parolayı değiştir
  → Şüpheli outbound trafiği firewall'da engelle

Uzun Vadeli Kısıtlama:
  → Etkilenen sistemleri yedek ile değiştir
  → Ağ segmentasyonunu güçlendir
  → Zararlı IOC'ları tüm sistemlerde ara
```

```bash
# Linux — sistemleri ağdan izole et
# Firewall kuralı — sadece IR merkezine izin ver
iptables -I INPUT -s 192.168.100.0/24 -j ACCEPT
iptables -I OUTPUT -d 192.168.100.0/24 -j ACCEPT
iptables -P INPUT DROP
iptables -P OUTPUT DROP
iptables -P FORWARD DROP

# Windows — Güvenlik Duvarı ile izole
netsh advfirewall set allprofiles state on
netsh advfirewall firewall add rule name="IR-Only" dir=in action=allow remoteip=192.168.100.0/24
netsh advfirewall set allprofiles firewallpolicy blockinbound,blockoutbound

# Hesap devre dışı
net user supheli_kullanici /active:no          # Windows
usermod -L supheli_kullanici                    # Linux
```

### E — Yok Etme (Eradication)

```text
Tüm tehdit izlerini sil:
  □ Malware dosyaları sil
  □ Backdoor / webshell temizle
  □ Sahte hesapları sil
  □ Persistence mekanizmalarını kaldır
  □ Zararlı zamanlanmış görevleri sil
  □ Registry persistence temizle
  □ Rootkit kaldır (zor → temiz yükle)
  □ C2 domain / IP'yi SIEM'de izle (tekrar deneyebilirler)

Root Cause Analysis:
  → İlk giriş noktası neydi?
  → Zafiyet yamalandı mı?
  → Kimlik bilgileri değiştirildi mi?
```

### R — Kurtarma (Recovery)

```text
Sistemi güvenli şekilde üretime döndür:
  □ Temiz yedekten geri yükle
  □ Yamalar uygulandı mı? (zafiyet kapatıldı mı?)
  □ Sistemi izleme altına al (EDR, SIEM alarmları)
  □ Kullanıcılara bilgi ver
  □ Kademeli servis geri dönüşü (hepsini aynı anda değil)
```

### L — Alınan Dersler (Lessons Learned)

```text
Olay kapandıktan sonra 2 hafta içinde:

  □ Olay zaman çizelgesi oluştur
  □ Ne iyi çalıştı, ne çalışmadı?
  □ Tespit süresi (MTTD) neydi?
  □ Müdahale süresi (MTTR) neydi?
  □ Kontroller yeterliydi mi?
  □ Eğitim ihtiyacı var mı?
  □ Playbook güncelleme gerekiyor mu?
  □ Yönetim raporu hazırla
```

---

## 📋 Olay Türü Playbook'ları

### Ransomware Playbook

```text
Tespit:
  → Dosyalar .locked / .encrypt uzantısı aldı
  → Ransom notu masaüstünde
  → Ağda anormal SMB trafiği (lateral movement)
  → AV/EDR uyarısı

Anında Yapılacaklar (ilk 15 dakika):
  1. Etkilenen sistemleri ağdan KES (yayılımı durdur)
  2. Etkilenen sistemlere dokunma (delil kaybı riski)
  3. IR ekibini ve yönetimi bilgilendir
  4. Fidye ödemeden önce hukuki danış
  5. Yedeklerin etkilenip etkilenmediğini kontrol et

Analiz:
  6. Ransomware türünü tespit et → ID Ransomware (https://id-ransomware.malwarehunterteam.com)
  7. Decryptor mevcut mu? → No More Ransom projesi
  8. Patient Zero'yu bul (kim / ne zaman çalıştırdı?)
  9. Lateral movement izini takip et
  10. C2 IP/domain tespit et ve engelle

Kurtarma:
  11. Temiz yedekten geri yükle
  12. Zafiyeti kapat (phishing, RDP, zafiyet)
  13. Tüm parolaları değiştir
  14. MFA etkinleştir
```

### Veri İhlali Playbook

```text
Tespit:
  → DLP alarmı (büyük veri transfer)
  → Dark web'de şirket verisi
  → Müşteri bildirimleri
  → Dış sızma testi bildirimi

Analiz:
  1. Hangi veri sızdı? (kişisel, finansal, ticari sır)
  2. Kaç kişi etkilendi?
  3. Veri nereye gitti?
  4. Nasıl çalındı? (içeriden, dışarıdan, bulut yanlış yapılandırma)

Yasal Yükümlülükler:
  KVKK: 72 saat içinde Kişisel Verileri Koruma Kurulu'na bildir
  GDPR: 72 saat içinde ilgili DPA'ya bildir
  Etkilenen kişileri bilgilendir
```

### Insider Threat Playbook

```text
Tespit:
  → DLP: Kurumsal veri USB'ye / kişisel buluta kopyalandı
  → Anormal çalışma saatleri erişimi
  → Meslektaş bildirimi
  → İşten ayrılan çalışan + anormal veri erişimi

Dikkat Noktası:
  → Soruşturma gizli tutulmalı
  → Hukuki izin alınmalı
  → HR ve hukuk dahil edilmeli
  → Yanlış suçlamadan kaçın

Analiz:
  → DLP log analizi
  → M365 / SharePoint erişim logları
  → Email gönderim analizi
  → Baskı logları
  → Badge erişim logları ile ağ logunu karşılaştır
```

---

## 📊 IR Metrikleri

```text
MTTD (Mean Time to Detect):
  Olayın başlaması → Tespit edilmesi arası süre

MTTI (Mean Time to Identify):
  Tespit → Kapsam belirleme arası süre

MTTC (Mean Time to Contain):
  Tespit → Kontrol altına alma arası süre

MTTR (Mean Time to Respond/Recover):
  Tespit → Tam kurtarma arası süre

Hedefler:
  MTTD: < 24 saat
  MTTC: < 4 saat (kritik sistemler)
  MTTR: < 72 saat (kritik sistemler)
```

---

## 🧰 IR Araç Kutusu

```text
Donanım:
  ✓ Adli iş istasyonu (yüksek RAM, hızlı disk)
  ✓ Write blocker (donanımsal)
  ✓ Temiz USB sürücüler (yeterli kapasitede)
  ✓ Ağ switch ve patch kabloları
  ✓ KVM switch (fiziksel erişim için)

Yazılım (USB'de hazır):
  ✓ FTK Imager Lite
  ✓ WinPmem / AVML
  ✓ Volatility 3
  ✓ Nirsoft araçları (LastActivityView, NetworkActivityView...)
  ✓ Autoruns / Process Explorer (Sysinternals)
  ✓ Eric Zimmerman araçları
  ✓ KAPE (Kroll Artifact Parser and Extractor)
  ✓ Velociraptor agent
```

---

## 🎯 Özet

```diff
+ PICERL: Hazırlık → Tanımlama → Kısıtlama → Yok Etme → Kurtarma → Ders
+ Hazırlık aşaması en önemlidir — olay sırasında geç kalınır
+ Containment ağ izolasyonuyla başlar
+ KVKK/GDPR veri ihlali bildirimi 72 saat
+ Ransomware'de önce fidye ödemeden önce yedek + decryptor araştır
+ MTTD / MTTR metrikleri IR olgunluğunu ölçer
+ Lessons Learned aynı olayın tekrarını önler
+ IR araç kutusu önceden hazır ve test edilmiş olmalı
```
