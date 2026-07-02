# 📝 Raporlama

> Adli bilişim raporu yazımı, mahkeme belgesi standartları, teknik ve yönetim raporları ile uzman tanıklık hazırlığı.

---

## 📖 Neden Doğru Raporlama Kritiktir?

```text
En mükemmel analiz bile:
  → Yanlış raporlanırsa mahkemede reddedilebilir
  → Anlaşılmaz yazılırsa hâkim/jüri ikna olmaz
  → Eksik belgelenirse güvenilirlik zedelenir
  → Taraflı görünürse uzman güvenilirliği düşer
```

---

## 📋 Rapor Türleri

```text
1. Teknik Rapor
   Hedef kitle: Diğer analistler, teknik ekip
   İçerik: Detaylı metodoloji, komutlar, hash değerleri

2. Yönetici Özeti (Executive Summary)
   Hedef kitle: C-Suite, hukuk, yönetim kurulu
   İçerik: Ne oldu, etki, alınan önlemler, maliyet

3. Mahkeme / Hukuki Rapor
   Hedef kitle: Hâkim, savcı, avukat, jüri
   İçerik: Bulgular, metodoloji, sınırlılıklar, uzman görüşü
   Standart: Daubert / Frye testi, ISO 27037

4. Olay Müdahale Raporu (IR Report)
   Hedef kitle: Yönetim, sigorta, düzenleyici kurum
   İçerik: Olay zaman çizelgesi, etki, alınan aksiyon
```

---

## 🏗️ Teknik Rapor Yapısı

```text
1. Kapak Sayfası
   - Vaka numarası
   - Raporu hazırlayan (isim, unvan, sertifikalar)
   - Tarih
   - Gizlilik derecesi
   - Müvekkil / kurum bilgisi

2. Yönetici Özeti (1 Sayfa)
   - Olay özeti
   - Temel bulgular
   - Öneri ve aksiyon maddeleri

3. İçindekiler

4. Sözlük / Kısaltmalar

5. Görev Tanımı ve Kapsam
   - Analiz talep eden kim?
   - Hangi soruları cevaplamak isteniyor?
   - Hangi sistemler incelendi?
   - Kapsam dışı olanlar

6. Metodoloji
   - Kullanılan araçlar ve sürümleri
   - Analiz adımları
   - Zincir muhafaza bilgisi

7. Teknik Bulgular
   - Kronolojik sırayla
   - Her bulgu için kanıt
   - Ekran görüntüleri / çıktılar

8. Analiz ve Yorumlama
   - Bulgular ne anlama geliyor?
   - Alternatif açıklamalar değerlendirildi mi?

9. Sonuç
   - Temel sonuçlar
   - Sınırlılıklar

10. Ekler
    - Ham veri
    - Hash değerleri
    - Araç çıktıları
    - Zincir muhafaza formu
```

---

## ✍️ Etkili Rapor Yazım İlkeleri

### Netlik ve Tarafsızlık

```diff
✗ YANLIŞ: "Şüpheli açıkça suçlu görünmektedir."
✓ DOĞRU:  "Analiz bulguları, şüphelinin hesabından 14:32'de oturum açıldığını göstermektedir."

✗ YANLIŞ: "Sisteme muhtemelen girildi."
✓ DOĞRU:  "Event ID 4624 kaydı, 192.168.1.100 IP adresinden başarılı RDP oturumu açıldığını göstermektedir."

✗ YANLIŞ: "Zararlı yazılım tespit ettim."
✓ DOĞRU:  "SHA256 değeri [HASH] olan dosya, Kaspersky ve Bitdefender tarafından Trojan.GenericKD.47... olarak tanımlandı."
```

### Tekrarlanabilirlik

```text
Rapor yeterince detaylı olmalı ki:
  → Başka bir analist aynı adımları izleyerek
  → Aynı araçlarla
  → Aynı sonuca ulaşabilsin

Her komut kaydedilmeli:
  Girdi: sha256sum delil.img
  Çıktı: 3a7bd3e2360a3d29eea436fcfb7e44c735d117c42d1c1835420b6b9942dd4f1b  delil.img
```

### Hash Değerleri Her Adımda

```text
Her delil için:
  MD5:    d8e8fca2dc0f896fd7cb4cb0031ba249
  SHA256: 3a7bd3e2360a3d29eea436fcfb7e44c7...

Her imaj için:
  Kaynak hash:  [değer]
  İmaj hash:    [değer]
  Eşleşme:      ✓ Doğrulandı
```

---

## 📊 Zaman Çizelgesi Tablosu

```text
Olayların kronolojik sırası raporun en değerli kısmı olabilir:

Tarih/Saat (UTC)    Kaynak Log         Olay Açıklaması
─────────────────────────────────────────────────────────────────
2024-06-15 08:23    Email Log          phishing@evil.com → cfo@sirket.com "Fatura" e-posta
2024-06-15 08:31    Proxy Log          cfo.pc → bit.ly/xK3m9 → 185.220.101.5
2024-06-15 08:32    EDR Alert          cfo.pc: WINWORD.EXE → cmd.exe → powershell.exe
2024-06-15 08:33    Sysmon 3           cfo.pc: powershell.exe → 185.220.101.5:4444 TCP
2024-06-15 08:45    Sysmon 1           cfo.pc: Mimikatz.exe (hash: abc123)
2024-06-15 09:12    Auth Log (DC)      4648: Lateral movement → FILESERVER01
2024-06-15 09:15    VPN Log            Admin VPN bağlantısı 185.220.101.5
2024-06-15 09:20    DLP Alert          FILESERVER01: 45GB verisi 185.220.101.5'e transfer
```

---

## ⚖️ Mahkeme Raporu Özel Gereksinimleri

```text
Uzman Tanıklık İçin:
  → Sertifikalar ve deneyim belgele
  → Kullanılan araçlar bilimsel kabul görmeli
  → Metodoloji açık ve savunulabilir olmalı
  → Sınırlılıkları dürüstçe belirt
  → Karşı taraf analistinin sorularına hazır ol

Daubert Standardı (ABD) — Türkiye'de Bilirkişilik:
  → Yöntem test edilebilir mi?
  → Hata oranı bilinir mi?
  → Bilimsel toplulukta kabul görmüş mü?
  → Hakem değerlendirmesinden geçmiş mi?

Yasaklar:
  ✗ Kesin yargıda bulun ("Şüpheli yapmıştır")
  ✗ Hukuki değerlendirme yap ("Suçludur")
  ✓ Teknik bulgular sun ("Log verisine göre...")
  ✓ Olasılık belirt ("Yüksek ihtimalle...", "Tutarsızlık yok")
```

---

## 📄 Örnek: Teknik Bulgu Paragrafı

```text
Bulgu No: F-007
Başlık   : Şüpheli Hesap Oluşturma

15 Haziran 2024 tarihinde saat 03:47 UTC'de, DC01 etki alanı denetleyicisinde
Windows Event Log ID 4720 kaydı tespit edilmiştir. Bu kayıt, "DOMAIN\svc_backup"
hesabının "DOMAIN\Administrator" yetkisiyle oluşturulduğunu göstermektedir.

Kanıt:
  Log Kaynağı : DC01 Security.evtx
  Event ID    : 4720
  Zaman       : 2024-06-15T03:47:22.413Z
  Yeni Hesap  : DOMAIN\svc_backup
  Oluşturan   : DOMAIN\Administrator (oturum kimliği: 0x3E7)
  Kaynak IP   : 192.168.10.15

Değerlendirme:
  Oluşturma zamanı (03:47) normal çalışma saatleri dışındadır.
  192.168.10.15 IP adresi, bu vaka kapsamında ele alınan
  WORKSTATION-05 makinesine aittir. Hesap oluşturulmasından 3 dakika sonra
  bu hesap "Domain Admins" grubuna eklenmiştir (Event ID 4728, 03:50 UTC).

Hash:
  Security.evtx SHA256: 7f83b165...
```

---

## 🛠️ Raporlama Araçları

```bash
# KAPE — Otomatik artefakt toplama + rapor
kape.exe --tsource C: --tdest output\ --target !SANS_Triage

# Autopsy — Raporlama modülü
# Generate HTML Report → otomatik rapor

# Plaso / log2timeline — Zaman çizelgesi raporu
log2timeline.py timeline.plaso /delil/disk.img
psort.py -o dynamic -w timeline.csv timeline.plaso

# Timesketch — Görsel zaman çizelgesi
timesketch_importer -u admin -p parola \
  --timeline_name "Vaka-2024" \
  --sketch_id 1 \
  timeline.csv
```

---

## 🎯 Özet

```diff
+ Rapor türleri: Teknik, Yönetici özeti, Mahkeme, IR raporu
+ Bulgular olgusal, tarafsız ve tekrarlanabilir olmalı
+ Her bulgu kanıt kaynağı ve hash değeriyle desteklenmeli
+ Kronolojik zaman çizelgesi raporun en değerli bölümü
+ Mahkeme raporunda hukuki yorum yapılmaz, teknik bulgu sunulur
+ Sınırlılıkları gizlemek güvenilirliği zedeler
+ Zincir muhafaza formu ekinde bulunmalı
+ Araçlar ve sürüm numaraları her zaman belgelenmeli
```
