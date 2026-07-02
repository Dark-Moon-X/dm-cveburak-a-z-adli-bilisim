# ☁️ Bulut Adli Bilişim

> AWS, Azure, GCP ve SaaS platformlarında delil toplama, log analizi ve bulut ortamı soruşturma teknikleri.

---

## 🌩️ Bulut Adli Bilişimin Zorlukları

```text
Zorluklar:
  - Fiziksel erişim yok (donanıma el koyamazsın)
  - Çok kiracılı ortam (shared infrastructure)
  - Log saklama süresi sınırlı (varsayılan genellikle 90 gün)
  - Coğrafi dağıtık (hangi ülkenin hukuku?)
  - Hizmet sağlayıcıdan log talep edilmesi gerekebilir
  - Anlık silme / scale-down → Delil kaybolabilir
  - Şifreli depolama (CSP anahtar yönetir)
```

---

## ☁️ AWS Adli Bilişim

### Temel Log Kaynakları

```text
AWS CloudTrail     → API çağrıları (kim, ne yaptı, ne zaman)
AWS CloudWatch     → Metrik ve uygulama logları
AWS VPC Flow Logs  → Ağ trafiği (IP, port, izin/red)
AWS S3 Access Logs → Nesne depolama erişim logları
AWS GuardDuty      → Tehdit tespiti bulguları
AWS Config         → Yapılandırma değişiklikleri
AWS WAF Logs       → Web uygulama güvenlik duvarı
```

```bash
# AWS CLI ile CloudTrail logları
aws cloudtrail lookup-events \
  --start-time 2024-06-01 \
  --end-time 2024-06-15 \
  --lookup-attributes AttributeKey=Username,AttributeValue=admin

# Belirli API çağrısı ara
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=DeleteBucket

# S3'ten CloudTrail loglarını indir
aws s3 sync s3://my-cloudtrail-bucket/AWSLogs/ ./ct-logs/

# Tüm S3 API olayları
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventSource,AttributeValue=s3.amazonaws.com
```

### EC2 Anlık Görüntü (Snapshot) Adli İmaj

```bash
# Şüpheli instance'ın volumunu durdur ve snapshot al
aws ec2 stop-instances --instance-ids i-0abc123def456

aws ec2 create-snapshot \
  --volume-id vol-0abc123 \
  --description "Adli kopya - Vaka 2024-001"

# Snapshot'ı adli iş istasyonuna mount et
aws ec2 create-volume \
  --snapshot-id snap-0abc123 \
  --availability-zone us-east-1a

aws ec2 attach-volume \
  --volume-id vol-0newvol \
  --instance-id i-forensic \
  --device /dev/xvdf

# Bağlandıktan sonra Linux'ta mount
sudo mount -o ro /dev/xvdf1 /mnt/delil
```

---

## 🔵 Azure Adli Bilişim

```bash
# Azure Activity Log
az monitor activity-log list \
  --start-time 2024-06-01T00:00:00 \
  --end-time 2024-06-15T23:59:59 \
  --output json > activity.json

# Sign-in logları (Entra ID)
az ad audit-log list --filter "createdDateTime ge 2024-06-01"

# VM disk snapshot
az snapshot create \
  --name forensic-snapshot \
  --resource-group myRG \
  --source /subscriptions/.../disks/vm-osdisk

# Microsoft Sentinel log sorgusu (KQL)
# SecurityEvent
# | where EventID == 4688
# | where TimeGenerated > ago(7d)
# | project TimeGenerated, Computer, Account, NewProcessName, CommandLine
```

---

## 🟡 GCP Adli Bilişim

```bash
# Cloud Audit Logs
gcloud logging read \
  'logName="projects/myproject/logs/cloudaudit.googleapis.com%2Factivity"' \
  --freshness=7d \
  --format=json > audit.json

# Admin Activity
gcloud logging read \
  'protoPayload.methodName="storage.buckets.delete"' \
  --format=json
```

---

## 📧 SaaS Adli Bilişim

### Microsoft 365

```powershell
# Unified Audit Log
Search-UnifiedAuditLog \
  -StartDate 2024-06-01 \
  -EndDate 2024-06-15 \
  -Operations "MailItemsAccessed,FileAccessed,UserLoggedIn" \
  -ResultSize 5000 | Export-Csv audit.csv

# Mailbox audit
Search-MailboxAuditLog \
  -Identity "hedef@sirket.com" \
  -StartDate 2024-06-01 \
  -EndDate 2024-06-15 \
  -LogonTypes Admin,Delegate,Owner

# eDiscovery arama
New-ComplianceSearch -Name "VakaArama" \
  -ExchangeLocation "hedef@sirket.com" \
  -ContentMatchQuery "parola OR şifre OR gizli"
```

---

## 🎯 Özet

```diff
+ Bulut adli bilişimde fiziksel erişim yoktur — log ve snapshot kritik
+ CloudTrail (AWS) / Activity Log (Azure) tüm API çağrılarını kaydeder
+ VPC Flow Logs ağ trafiğini (kaynak/hedef IP+port) kayıt altına alır
+ Log saklama süresi varsayılan 90 gün — olay öncesinde arşivleme şart
+ EC2 snapshot adli disk kopyası için en iyi yöntemdir
+ Bulut delili için hizmet sağlayıcıdan yasal talep gerekebilir
+ M365 Unified Audit Log kullanıcı aktivitesini merkezi kayıt altında tutar
```
