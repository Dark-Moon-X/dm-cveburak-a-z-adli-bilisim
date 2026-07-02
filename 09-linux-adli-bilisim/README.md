# 🐧 Linux Adli Bilişim

> Linux sistemlerindeki kritik artefaktlar: bash history, syslog, cron, auth.log, systemd journal ve dosya izleme.

---

## 🗺️ Linux Artefakt Haritası

```text
Kimlik Doğrulama:
  /var/log/auth.log       → SSH, sudo, su olayları
  /var/log/secure         → (Red Hat/CentOS)
  /var/log/faillog        → Başarısız oturum açmalar
  /etc/passwd             → Kullanıcı listesi
  /etc/shadow             → Parola hash'leri
  /etc/sudoers            → Sudo yetkileri

Sistem:
  /var/log/syslog         → Genel sistem logları
  /var/log/kern.log       → Kernel mesajları
  /var/log/messages       → (Red Hat/CentOS)
  /var/log/dmesg          → Boot mesajları
  journalctl              → systemd journal

Komut Geçmişi:
  ~/.bash_history         → Bash komutları
  ~/.zsh_history          → Zsh komutları
  ~/.python_history       → Python REPL

Zamanlama:
  /etc/cron*              → Cron görevleri
  /var/spool/cron/        → Kullanıcı cron
  /etc/systemd/system/    → systemd servis/timer

Ağ:
  /var/log/nginx/         → Web sunucu logları
  /var/log/apache2/       → Apache logları
  /etc/hosts              → Statik DNS
  ~/.ssh/known_hosts      → Bağlanılan SSH sunucular
  ~/.ssh/authorized_keys  → İzin verilen anahtarlar
```

---

## 🔑 Kimlik Doğrulama Logları

```bash
# auth.log analizi
grep "Failed password" /var/log/auth.log      # Başarısız SSH
grep "Accepted password" /var/log/auth.log    # Başarılı SSH
grep "sudo:" /var/log/auth.log                # sudo kullanımı
grep "su:" /var/log/auth.log                  # su kullanımı

# En çok başarısız deneme yapan IP
grep "Failed password" /var/log/auth.log | \
  grep -oP 'from \K[\d.]+' | \
  sort | uniq -c | sort -rn | head -20

# Brute-force örüntüsü
grep "Failed password" /var/log/auth.log | \
  awk '{print $1,$2,$3}' | uniq -c | sort -rn

# Başarılı + başarısız karşılaştır (credential stuffing)
grep "192.168.1.100" /var/log/auth.log
```

---

## 📜 Bash History Analizi

```bash
# Kullanıcı bash geçmişi
cat /home/kullanici/.bash_history
cat /root/.bash_history

# Zaman damgasıyla (HISTTIMEFORMAT ayarlıysa)
# export HISTTIMEFORMAT="%F %T "
# #1718456789 gibi satırlar

# Şüpheli komutlar
grep -E "nc |ncat|wget|curl|python|perl|ruby|bash -i" ~/.bash_history
grep -E "chmod.*\+x|/tmp/|/dev/shm/" ~/.bash_history
grep -E "base64|xxd|od " ~/.bash_history

# History temizleme kanıtı
# history -c → Sonraki satır boş
# HISTFILE=/dev/null → Kayıt yok
# unset HISTFILE → Kayıt yok
```

---

## ⏰ Cron ve Zamanlanmış Görevler

```bash
# Sistem cron
cat /etc/crontab
ls /etc/cron.d/
ls /etc/cron.daily/
ls /etc/cron.weekly/

# Kullanıcı cron (persistence için yaygın)
crontab -l                    # Mevcut kullanıcı
cat /var/spool/cron/crontabs/ # Tüm kullanıcılar

# systemd timer (modern persistence)
systemctl list-timers --all
ls /etc/systemd/system/*.timer
ls /etc/systemd/system/*.service
```

---

## 🔒 SSH Artefaktları

```bash
# Bağlanılan sunucular
cat ~/.ssh/known_hosts

# Yetkili anahtarlar (backdoor!)
cat ~/.ssh/authorized_keys
cat /root/.ssh/authorized_keys

# Son bağlantılar
last
lastlog
who
w

# SSH yapılandırması
cat /etc/ssh/sshd_config | grep -E "PermitRootLogin|PasswordAuthentication|AllowUsers"
```

---

## 📊 systemd Journal Analizi

```bash
# Tüm loglar
journalctl

# Son N satır
journalctl -n 100

# Belirli servis
journalctl -u ssh.service
journalctl -u nginx.service

# Belirli zaman aralığı
journalctl --since "2024-06-01" --until "2024-06-15"

# Boot logları
journalctl -b -1    # Önceki boot
journalctl -b 0     # Mevcut boot

# Kernel mesajları
journalctl -k

# EVTX gibi JSON çıktı
journalctl -o json > journal.json
```

---

## 🔍 Şüpheli Dosya Tespiti

```bash
# SUID/SGID dosyaları (privilege escalation)
find / -perm /4000 -o -perm /2000 2>/dev/null

# Son X saatte değişen dosyalar
find /etc /bin /sbin /usr/bin -newer /tmp/ref -type f 2>/dev/null

# /tmp ve /dev/shm (malware staging)
ls -la /tmp/
ls -la /dev/shm/
find /tmp /dev/shm -type f -exec file {} \;

# Gizli dosyalar (. ile başlayan)
find /home /root -name ".*" -type f

# Büyük dosyalar (exfil staging)
find / -size +100M -type f 2>/dev/null
```

---

## 🎯 Özet

```diff
+ /var/log/auth.log SSH ve kimlik doğrulama olaylarının temelidir
+ bash_history komut geçmişi tutar (temizleme de ipucudur)
+ Cron ve systemd timer persistence için yaygın kullanılır
+ ~/.ssh/authorized_keys backdoor içerebilir
+ /tmp ve /dev/shm malware staging için tercih edilen konumlardır
+ journalctl systemd sistemlerde merkezi log kaynağıdır
+ SUID dosyaları privilege escalation vektörü olabilir
```
