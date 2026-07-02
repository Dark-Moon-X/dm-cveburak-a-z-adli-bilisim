# ⚖️ Hukuki Çerçeve

> Türkiye'de ve uluslararası alanda adli bilişimi düzenleyen yasalar, delil hukuku kuralları ve zincir muhafaza gereklilikleri.

---

## 🇹🇷 Türkiye'de Yasal Dayanak

### Türk Ceza Kanunu — Bilişim Suçları

```text
TCK Madde 243 — Bilişim Sistemine Girme
  Yetkisiz sisteme erişim → 1-3 yıl hapis

TCK Madde 244 — Sistemi Engelleme, Bozma, Verileri Yok Etme
  Sistemin işleyişini bozma → 1-5 yıl hapis
  Verileri değiştirme / silme → 2-6 yıl hapis

TCK Madde 245 — Banka veya Kredi Kartlarının Kötüye Kullanılması
  Kart sahteciliği → 3-7 yıl hapis

TCK Madde 245/A — Yasak Cihaz veya Program
  Hacking araçları bulundurma / yayma → 1-3 yıl hapis
```

### Ceza Muhakemesi Kanunu — Dijital Delil

```text
CMK Madde 134 — Bilgisayarlarda Arama, Kopyalama ve El Koyma
  Hâkim kararıyla bilgisayar ve sistemlerde arama yapılabilir.
  Kopyalama ile el koyma mümkündür.
  Şifreli verilerin çözülmesi talep edilebilir.

CMK Madde 135 — İletişimin Tespiti
  Dinleme ve kayıt için hâkim kararı zorunludur.

CMK Madde 217 — Delil Serbestisi
  Her türlü delil kullanılabilir (dijital dahil).
```

### KVKK (Kişisel Verilerin Korunması Kanunu)

```text
Adli analiz sırasında kişisel verilere erişim:
  - Resmi görev kapsamında olmalı
  - Yetkili merci kararı gerekebilir
  - Elde edilen veriler amaç dışı kullanılamaz
  - Veri minimizasyonu ilkesi uygulanır
```

---

## 🌍 Uluslararası Hukuki Çerçeve

```text
Budapeşte Sözleşmesi (2001):
  Siber Suçlar Sözleşmesi
  Türkiye 2014'te onayladı
  Elektronik delil toplama standartları
  Uluslararası işbirliği mekanizmaları

GDPR (AB — 2018):
  AB vatandaşlarına ait verilerin analizi
  Veri ihlali bildirimi: 72 saat
  Adli analistin sınırları

ISO/IEC 27037:2012:
  Dijital delil tanımlama, toplama, edinme rehberi

ISO/IEC 27041 / 27042 / 27043:
  Adli soruşturma rehberleri
```

---

## 🔗 Zincir Muhafaza (Chain of Custody)

```text
Delilin mahkemede kabul görmesi için
el değiştirdiği her aşamanın kayıt altına alınması.
```

### Zincir Muhafaza Formu

```text
┌──────────────────────────────────────────────────────────────┐
│                  ZİNCİR MUHAFAZA FORMU                      │
├─────────────────┬────────────────────────────────────────────┤
│ Olay No         │ 2024-INC-0042                             │
│ Delil No        │ EV-001                                    │
│ Delil Türü      │ 1TB Samsung SSD (Seri: S4EVNX0R...)       │
│ Bulunduğu Yer   │ Şüpheli masaüstü bilgisayarı              │
│ Toplayan Kişi   │ Uzm. Ahmet Yılmaz (Sicil: 1234)          │
│ Toplama Tarihi  │ 15.06.2024 — 14:32                        │
│ Mühürleme       │ Evet / Mühür No: TM-2024-001              │
├──────────────────┬──────────────┬───────────────────────────┤
│ Teslim Eden      │ Teslim Alan   │ Tarih / İmza              │
│ A. Yılmaz        │ Lab-B. Demir  │ 15.06.2024 16:00 / imza  │
│ Lab-B. Demir     │ Mahkeme       │ 20.06.2024 09:30 / imza  │
└──────────────────┴──────────────┴───────────────────────────┘
```

---

## 📋 Delil Geçerliliği Koşulları

```text
Mahkemede kabul edilebilir dijital delil için:

1. Özgünlük    : Delilin kaynağı kanıtlanabilmeli
2. Bütünlük    : Hash değeri eşleşmeli, değiştirilmemiş olmalı
3. Güvenilirlik: Araç ve yöntemler bilimsel kabul görmeli
4. İnandırıcılık: Hakim ve jüriye anlaşılır sunulabilmeli
```

---

## 🚫 Delili Hukuka Aykırı Kılan Durumlar

```diff
- Yetkisiz arama / el koyma (hâkim kararı yoksa)
- Write blocker kullanılmadan delile müdahale
- Hash değerinin alınmaması (bütünlük kanıtlanamaz)
- Zincir muhafaza formunun eksik tutulması
- Özel hayatın gizliliğini ihlal eden yöntemler
- Manipüle edilmiş veya sahte delil
```

---

## 🎯 Özet

```diff
+ TCK 243-245 bilişim suçlarını düzenler
+ CMK 134 dijital aramaya yasal zemin sağlar
+ Zincir muhafaza delilin mahkemede geçerliliği için şarttır
+ Budapeşte Sözleşmesi uluslararası işbirliğini kolaylaştırır
+ Hash değeri = Delil bütünlüğünün matematiksel kanıtı
+ Yetkisiz toplanan delil mahkemede reddedilebilir
```
