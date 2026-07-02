# 📧 E-posta Adli Bilişim

> E-posta başlık analizi, phishing tespiti, gönderen doğrulama, e-posta artefaktları ve sahte e-posta tespiti.

---

## 📨 E-posta Adli Bilişimin Önemi

```text
E-posta saldırıları:
  Phishing       → Kimlik avı bağlantısı
  Spear Phishing → Hedefe özel kimlik avı
  BEC            → İş e-postası ele geçirme (CEO Fraud)
  Malspam        → Zararlı ek içeren e-posta
  Whaling        → Üst düzey yönetici hedefli

Soruşturulan senaryolar:
  "Bu e-posta gerçekten CEO'dan mı geldi?"
  "Hangi IP'den gönderildi?"
  "Bağlantı ne zaman tıklandı?"
  "Ek dosya açıldı mı?"
```

---

## 📋 E-posta Başlığı (Header) Analizi

### Temel Başlık Alanları

```text
From:       → Göndericinin görünen adresi (SAHTELENEBİLİR)
Reply-To:   → Yanıt adresi (phishing'de farklı olabilir)
To:         → Alıcı
Subject:    → Konu
Date:       → Gönderim tarihi (sahtelenebilir)
Message-ID: → Benzersiz mesaj kimliği

Received:   → Her mail sunucusunun eklediği iz (ALTTAKİ EN ESKİ)
              En alta doğru: Gerçek gönderen sunucu
              En üste doğru: Alıcının mail sunucusu
```

### Kimlik Doğrulama Başlıkları

```text
Authentication-Results: → SPF, DKIM, DMARC sonuçları

Örnek başarılı:
Authentication-Results: mx.google.com;
   spf=pass (google.com: domain of ali@sirket.com designates 203.0.113.1 as permitted sender)
   dkim=pass header.i=@sirket.com
   dmarc=pass (p=REJECT) header.from=sirket.com

Örnek şüpheli:
Authentication-Results: mx.google.com;
   spf=fail (sirket.com: 185.220.101.1 is not permitted sender)
   dkim=none
   dmarc=fail
```

### Received: Satırlarından Gönderen IP Tespiti

```text
Orijinal e-posta başlığı (alttan okuyun):

Received: from mail.sirket.com (mail.sirket.com [203.0.113.1])  ← EN ESKİ (Gerçek kaynak)
        by mx1.hedef.com (Postfix) with ESMTP id AB12C
        for <veli@hedef.com>; Mon, 15 Jun 2024 14:23:01 +0300

Received: from [192.168.1.50] (unknown [185.220.101.99])         ← ŞÜPHELİ IP
        by mail.sirket.com (Postfix) with ESMTP
        for <veli@hedef.com>; Mon, 15 Jun 2024 14:22:58 +0300

→ Gerçek gönderen: 185.220.101.99 (Tor exit node!)
```

---

## 🔍 SPF / DKIM / DMARC Analizi

### SPF (Sender Policy Framework)

```text
DNS TXT kaydı: hangi IP'lerin bu domain adına e-posta gönderebileceğini belirtir.

sirket.com TXT "v=spf1 ip4:203.0.113.0/24 include:_spf.google.com ~all"

Sonuçlar:
  pass    → İzinli IP'den geldi
  fail    → İzinsiz IP'den geldi, SPF politikası REDDET diyor
  softfail → İzinsiz ama politika ŞÜPHE olarak işaretle diyor (~all)
  none    → SPF kaydı yok
```

```bash
# SPF kaydını sorgula
dig TXT sirket.com | grep spf
nslookup -type=TXT sirket.com

# Manuel SPF kontrolü
python3 -c "
import spf
result, code, explanation = spf.check(i='185.220.101.99', s='ceo@sirket.com', h='mail.sirket.com')
print(f'Sonuç: {result} ({code}): {explanation}')
"
```

### DKIM (DomainKeys Identified Mail)

```text
E-postanın içeriği gönderen sunucu tarafından imzalanır.
İmza başlıkta saklanır:

DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/relaxed;
    d=sirket.com; s=selector1;
    h=from:to:subject:date:message-id;
    bh=47DEQpj8HBSa+/TImW+5JCeuQeRkm5NMpJWZG3hSuFU=;
    b=AbCdEf1234...

DNS'te kontrol:
  selector1._domainkey.sirket.com TXT "v=DKIM1; k=rsa; p=MIGfMA0G..."
```

### DMARC

```text
SPF ve DKIM başarısız olunca ne yapılacağını belirtir.

sirket.com TXT "v=DMARC1; p=reject; rua=mailto:dmarc@sirket.com"

p=none     → Sadece raporla
p=quarantine → Spam'e taşı
p=reject   → Reddet
```

---

## 🕵️ Phishing Tespiti

### Görsel İnceleme Kontrolleri

```diff
Şüpheli Göstergeler:
- From: CEO <ceo@sirket.com> ama Reply-To: hacker@evil.com
- Homoglyph saldırısı: sirket.com → sırket.com (ı≠i)
- Subdomain kandırmacası: paypal.com.evil.ru → evil.ru
- URL kısaltıcı: bit.ly/xK3mP9
- Aciliyet yaratan dil: "HEMEN", "SON SAAT", "Hesabınız kapatılacak"
- Kötü dil bilgisi, yazım hataları
- İstem dışı ek (invoice.pdf.exe)
```

### URL Analizi

```bash
# URL'yi analiz et (çalıştırmadan!)
curl -I --max-redirs 5 "https://supheli-link.com/login" 2>&1 | grep -E "Location:|HTTP/"

# Yönlendirme zinciri takip et
wget --spider --server-response "https://bit.ly/XXXX" 2>&1 | grep -E "Location:|HTTP"

# VirusTotal URL kontrolü
curl -s "https://www.virustotal.com/api/v3/urls" \
  --request POST \
  --header "x-apikey: API_KEY" \
  --form url="https://supheli-link.com"

# URLScan.io
curl -s -X POST "https://urlscan.io/api/v1/scan/" \
  -H "API-Key: API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://supheli-link.com","visibility":"private"}'
```

---

## 📁 E-posta Formatları ve Artefaktlar

```text
Formatlar:
  .eml   → Tek e-posta (RFC 2822)
  .msg   → Outlook formatı
  .mbox  → Çoklu e-posta kutusu (Unix)
  .pst   → Outlook arşiv dosyası (tüm posta kutusu)
  .ost   → Outlook offline dosyası

Microsoft 365 / Exchange:
  Unified Audit Log → M365 aktivite kaydı
  Message Trace     → E-posta teslim takibi
  eDiscovery        → Hukuki e-posta arama
```

```bash
# Python ile EML analizi
python3 << 'EOF'
import email, email.utils

with open('supheli.eml', 'rb') as f:
    msg = email.message_from_bytes(f.read())

print("From:", msg['From'])
print("Reply-To:", msg['Reply-To'])
print("To:", msg['To'])
print("Subject:", msg['Subject'])
print("Date:", msg['Date'])
print("Message-ID:", msg['Message-ID'])
print("\n--- Received Headers ---")
for received in msg.get_all('Received', []):
    print(received[:100])
print("\n--- Auth Results ---")
print(msg.get('Authentication-Results', 'YOK'))
EOF

# Ekleri çıkar
python3 << 'EOF'
import email, os

with open('supheli.eml', 'rb') as f:
    msg = email.message_from_bytes(f.read())

for part in msg.walk():
    if part.get_content_maintype() == 'multipart':
        continue
    filename = part.get_filename()
    if filename:
        with open(f'ekler/{filename}', 'wb') as f:
            f.write(part.get_payload(decode=True))
        print(f'Ek çıkarıldı: {filename}')
EOF
```

---

## 📦 PST / MSG Analizi

```bash
# libpst ile PST dosyasını aç
readpst -r -o /çıktı/ arşiv.pst

# MSG dosyası
python3 -c "
import extract_msg
msg = extract_msg.Message('supheli.msg')
print('Konu:', msg.subject)
print('Gönderen:', msg.sender)
print('Tarih:', msg.date)
print('İçerik:', msg.body[:500])
"

# Autopsy → Email Parser modülü otomatik halleder
```

---

## 🎯 Özet

```diff
+ E-posta başlığındaki Received satırları gerçek kaynağı gösterir (alttan oku)
+ SPF/DKIM/DMARC başarısız → E-posta sahteki veya ele geçirilmiş
+ From ve Reply-To farklıysa phishing şüphesi yüksek
+ Homoglyph, subdomain ve URL kısaltıcı tespiti görsel inceleme gerektirir
+ .eml ve .msg dosyaları Python ile analiz edilebilir
+ PST/OST dosyaları tüm posta kutusunu içerir (en zengin kaynak)
+ Eklerdeki çalıştırılabilir dosyalar sandbox'ta analiz edilmeli
```
