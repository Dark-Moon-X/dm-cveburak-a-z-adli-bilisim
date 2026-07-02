# 🎭 Steganografi

> Dijital medya dosyalarına gizlenen verilerin tespiti, analizi ve çıkarılması.

---

## 📖 Steganografi Nedir?

```text
Kriptografi   : Mesajı şifreler ama mesajın var olduğu bilinir
Steganografi  : Mesajı bir taşıyıcı içine saklar, varlığı gizlenir

Taşıyıcılar:
  Resim dosyaları (JPEG, PNG, BMP, GIF)
  Ses dosyaları  (MP3, WAV)
  Video dosyaları
  PDF belgeleri
  Metin dosyaları (boşluk, tab, Unicode)
  Ağ paketleri   (IP header alanları)
```

---

## 🔍 Temel Analiz Adımları

### Dosya Hash ve İmza Kontrolü

```bash
# Dosya türü doğrula
file supheli.jpg
xxd supheli.jpg | head -5

# Hash
sha256sum supheli.jpg

# İmza kontrol
# JPEG: FF D8 FF E0
# PNG:  89 50 4E 47
# GIF:  47 49 46 38
```

### Metadata Analizi (EXIF)

```bash
# Resim metadata
exiftool supheli.jpg
exiftool -all supheli.jpg

# Şüpheli metadata:
# Comment: "base64:SGVsbG8gV29ybGQ="
# UserComment, XPComment alanları
# GPS koordinatları (lokasyon tespiti)
# Kamera model bilgisi (gerçek cihaz mı?)
# Yazılım: "Adobe Photoshop" değil "steghide 0.5.1"

# Tüm resimlerden metadata çıkar
exiftool -r -csv /klasör/ > metadata.csv

# Metadata sil (temizle)
exiftool -all= supheli.jpg
```

### Görsel Analiz

```bash
# Dosya boyutu tutarsızlığı?
# 100×100 px JPEG normalde ~5-10 KB
# Ama 500 KB ise → İçinde veri gizlenmiş olabilir

ls -lh *.jpg | awk '{print $5, $9}'

# Kanalları ayır (Stegsolve / zsteg)
python3 -c "
from PIL import Image
img = Image.open('supheli.png')
r, g, b = img.split()
r.save('kanal_r.png')
g.save('kanal_g.png')
b.save('kanal_b.png')
"
```

---

## 🛠️ Analiz Araçları

### zsteg (PNG / BMP)

```bash
gem install zsteg

# Tüm kanalları otomatik analiz et
zsteg supheli.png
zsteg -a supheli.png    # Tüm yöntemler

# Belirli kanal
zsteg -E "b1,rgb,lsb,xy" supheli.png

# Gizli veriyi çıkar
zsteg --extract "b1,r,lsb,xy" supheli.png > gizli_veri.bin
```

### steghide (JPEG / BMP / WAV)

```bash
# Bilgi al
steghide info supheli.jpg

# Gömülü dosyayı çıkar (parola biliniyorsa)
steghide extract -sf supheli.jpg -p "parola123"

# Parolasız deneme
stegcracker supheli.jpg /usr/share/wordlists/rockyou.txt
```

### binwalk (Gömülü Dosya Tespiti)

```bash
# Gömülü dosyaları bul
binwalk supheli.jpg

# Otomatik çıkar
binwalk -e supheli.jpg
binwalk --dd='.*' supheli.jpg   # Her şeyi çıkar

# Örnek çıktı:
# DECIMAL  HEXADECIMAL  DESCRIPTION
# 0        0x0          JPEG image data
# 45231    0xB0EF       Zip archive data (gömülü ZIP!)
```

### foremost (Dosya Kurtarma)

```bash
foremost -t jpg,zip,pdf -i supheli.jpg -o /çıktı/
```

### Sonic Visualizer (Ses Steganografisi)

```text
WAV/MP3 dosyası aç
Layer → Spectogram ekle
Görsel frekans analizi
Görünmeyen frekanslarda gizli mesaj?

LSB steganografi için:
  Düşük frekanslarda veri gizlenmiş olabilir
```

---

## 🔢 LSB (Least Significant Bit) Steganografi

```text
Her pikselin renk değerinin en düşük bitine veri gizlenir.
Görsel değişim insan gözüyle seçilemez.

Örnek:
  Orijinal piksel (R): 10110110 (182)
  Gizlenecek bit: 1
  Değiştirilmiş:  10110111 (183) ← Fark 1 birim, görünmez!

1 MB PNG → ~100 KB veri gizlenebilir (yaklaşık)
```

```python
# LSB steganografi tespiti — PIL ile
from PIL import Image
import numpy as np

img = Image.open('supheli.png')
pixels = np.array(img)

# LSB bit'lerini çıkar
lsb = pixels & 1  # En düşük bit
print("LSB dağılımı:", np.sum(lsb))

# Rastgele dağılım değilse → Steganografi şüphesi
# Chi-square testi
from scipy.stats import chisquare
expected = np.ones(256) * (lsb.size / 256)
freq = np.bincount(lsb.flatten(), minlength=256)
stat, p = chisquare(freq, expected)
print(f"Chi-square: {stat:.2f}, p-value: {p:.4f}")
# p < 0.05 → Rastgele değil → Steganografi olabilir
```

---

## 📄 PDF Steganografisi

```bash
# PDF içindeki gizli katmanlar
pdfinfo supheli.pdf
pdfimages -all supheli.pdf ./çıkarılan/

# Gizli metin (beyaz yazı beyaz arka plan)
pdftotext supheli.pdf -

# JavaScript içeriği (tehlikeli)
python3 -c "
import PyPDF2
with open('supheli.pdf', 'rb') as f:
    reader = PyPDF2.PdfReader(f)
    for i, page in enumerate(reader.pages):
        text = page.extract_text()
        if text:
            print(f'Sayfa {i}: {text[:200]}')
"

# peepdf (gelişmiş PDF analizi)
peepdf supheli.pdf
peepdf> info
peepdf> js   # JavaScript bölümlerini listele
```

---

## 🌐 Ağ Steganografisi

```text
IP Header:
  IPID alanı (16 bit) → Veri gizlenebilir
  TTL alanı           → Veri gizlenebilir
  Fragment Offset     → Veri gizlenebilir

TCP Header:
  Sequence numarası   → İnce veri kanalı
  Urgent Pointer      → Veri gizlenebilir

DNS:
  Uzun subdomain sorgular → Veri exfiltration
  "aGVsbG8gd29ybGQ.evil.com" → base64 gömülü veri
```

```bash
# DNS exfiltration tespiti
tshark -r trafik.pcap -Y "dns" -T fields -e dns.qry.name | \
  awk '{print length($0), $0}' | sort -rn | head -20
# Çok uzun domainler → Şüpheli

# PCAP'ta ASCII string'ler
strings trafik.pcap | grep -E "^[A-Za-z0-9+/]{20,}={0,2}$" | base64 -d 2>/dev/null
```

---

## 🎯 Özet

```diff
+ Steganografi veri gizler, kriptografi şifreler — birlikte kullanılabilir
+ binwalk gömülü dosyaları otomatik tespit eder
+ exiftool metadata'da gizli veriyi ortaya çıkarır
+ zsteg PNG/BMP, steghide JPEG/WAV için temel araçlardır
+ LSB tekniği insan gözüne görünmez değişiklikle veri saklar
+ Dosya boyutu / piksel sayısı orantısı steganografi işareti olabilir
+ Chi-square testi LSB steganografisini istatistiksel olarak tespit edebilir
+ DNS exfiltration uzun subdomain sorguları şeklinde gerçekleşir
```
