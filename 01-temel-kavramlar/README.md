# 🔍 Temel Kavramlar

> Adli bilişimin tanımı, tarihsel gelişimi, temel prensipleri ve disiplinlerarası konumu.

---

## 📖 Adli Bilişim Nedir?

Adli bilişim (Digital Forensics / Computer Forensics), dijital cihazlarda bulunan verilerin bilimsel yöntemlerle **toplanması, korunması, analiz edilmesi ve mahkemede sunulabilir biçimde raporlanması** disiplinidir.

```text
Siber Olay / Suç
       │
       ▼
  Delil Tespiti
       │
       ▼
  Adli İmaj Alma (Orijinal dokunulmaz)
       │
       ▼
  Analiz (İmaj üzerinde)
       │
       ▼
  Raporlama
       │
       ▼
  Mahkeme / Kurumsal Aksiyon
```

---

## 🌿 Alt Dalları

```text
Adli Bilişim
├── Disk Adli Bilişim       → HDD/SSD/USB analizi
├── Bellek Adli Bilişim     → RAM analizi
├── Ağ Adli Bilişim         → Paket ve trafik analizi
├── Mobil Adli Bilişim      → Akıllı telefon / tablet
├── Bulut Adli Bilişim      → AWS, Azure, SaaS verileri
├── Malware Adli Bilişim    → Zararlı yazılım analizi
├── Veritabanı Adli Bilişim → DB log ve kayıt analizi
├── E-posta Adli Bilişim    → Header ve içerik analizi
└── IoT Adli Bilişim        → Akıllı cihaz, gömülü sistem
```

---

## 📜 Kısa Tarihçe

```text
1984  → FBI CART (Computer Analysis Response Team) kuruldu
1991  → İlk uluslararası bilgisayar suçu konferansı
1995  → IOCE (International Organization on Computer Evidence)
2002  → EnCase adli yazılımı yaygınlaştı
2007  → Volatility (bellek analizi) framework yayımlandı
2011  → Mobil adli bilişim araçları olgunlaştı
2014  → Bulut adli bilişim resmi bir disiplin olarak tanındı
2020+ → Yapay zeka destekli adli analiz araçları
```

---

## ⚖️ Temel Prensipler

### Locard Değişim Prensibi

```text
"Her temas iz bırakır."
— Dr. Edmond Locard (1910)

Dijitalde:
  Sisteme giren saldırgan log bırakır.
  Çalışan bir program bellek izi bırakır.
  Ağ trafiği geçtiği yerde kayıt bırakır.
```

### Bütünlük Prensibi

```text
Delil analiz sürecinde değişmemelidir.

Sağlama:
  Orijinal → Hash al (MD5/SHA256)
  İmaj     → Hash al
  Her ikisi eşleşmeli → Bütünlük kanıtlandı ✓
```

### Zincir Muhafaza (Chain of Custody)

```text
Delilin kim tarafından, ne zaman, nerede
ele geçirildiği ve kimden kime geçtiğinin
kesintisiz kayıt altında tutulması.

Kim aldı? → Kim taşıdı? → Nerede saklandı? → Kim analiz etti?
```

### Tekrarlanabilirlik

```text
Aynı delil üzerinde aynı araçlarla yapılan analiz
aynı sonucu vermelidir.

Mahkemede çürütülebilir olmayan bulgular.
```

---

## 🔬 Adli Bilişim Süreci (PICERL)

```text
P  Preparation   : Hazırlık, araç testi, yetki alma
I  Identification: Olayı ve kapsamı tanımlama
C  Containment   : Yayılımı durdurma
E  Eradication   : Tehdidi temizleme
R  Recovery      : Sistemleri kurtarma
L  Lessons       : Alınan dersler, raporlama
```

---

## 💾 Delil Türleri

```text
Volatil (Uçucu) Deliller:
  RAM içeriği        → Sistem kapanınca kaybolur
  Ağ bağlantıları    → Kapanınca kaybolur
  Çalışan prosesler  → Kapanınca kaybolur
  Clipboard içeriği  → Kaybolur

  → ÖNCE bunları topla!

Non-Volatil Deliller:
  Disk verisi        → Güç kesilse de kalır
  Log dosyaları      → Kalıcı
  E-posta            → Kalıcı
  Dosya meta verisi  → Kalıcı
```

### Delil Toplama Önceliği (RFC 3227)

```text
1. CPU Registers & Cache      (en uçucu)
2. RAM
3. Ağ Durumu / Bağlantılar
4. Çalışan Prosesler
5. Disk (HDD/SSD)
6. Uzak log sunucuları
7. Arşiv medyası              (en az uçucu)
```

---

## 🧰 Temel Kavramlar Sözlüğü

| Terim | Açıklama |
|-------|----------|
| Artifact | Sistemde bırakılan adli iz |
| Write Blocker | Delili değiştirmeden okuyan donanım |
| Forensic Image | Birebir bit kopyası (dd, E01, AFF) |
| Hash | Dosya/disk bütünlüğü parmak izi (MD5, SHA256) |
| Timeline | Zaman çizelgesi (olayların kronolojik sırası) |
| Carving | Serbest alan veya fragmandan dosya kurtarma |
| Metadata | Veri hakkında veri (oluşturma tarihi, yazar vb.) |
| Triage | Hızlı ön analiz, önceliklendirme |
| Slack Space | Dosya sonu ile cluster sonu arasındaki alan |
| MFT | Master File Table (NTFS dosya sistemi dizini) |

---

## 🎯 Özet

```diff
+ Adli bilişim = Topla, Koru, Analiz et, Raporla
+ Locard prensibi: Her temas iz bırakır
+ Zincir muhafaza mahkemede delilin geçerliliği için şarttır
+ Volatil deliller önce toplanmalıdır (RAM, ağ, prosesler)
+ Hash değeri bütünlüğü kanıtlar
+ Orijinal delil hiçbir zaman doğrudan analiz edilmez
```
