# 🐧 Linux Privilege Escalation 101 — Temel Notlar

![Konu](https://img.shields.io/badge/Konu-Linux%20PrivEsc-FCC624?style=flat-square&logo=linux&logoColor=black)
![Faz](https://img.shields.io/badge/Faz-Post--Exploitation-red?style=flat-square)
![Seviye](https://img.shields.io/badge/Seviye-Ba%C5%9Flang%C4%B1%C3%A7-brightgreen?style=flat-square)

> Shell aldın ama düşük yetkilisin (ör. `www-data`, `app`). Amaç: **root.** Bu bir *post-exploitation* (içeri girdikten sonra) aşamasıdır.

---

## 🧠 1. Zihniyet

Sistemi "kırmazsın" — birinin **yanlış bıraktığı** bir şeyi bulup kullanırsın. Root'a giden yol neredeyse her zaman bir **yapılandırma hatası**ndan geçer.

> 🔑 **Altın cümle:** *"Benden daha yetkili bir şey, benim kontrol edebildiğim bir girdiyi çalıştırıyor/okuyor mu?"* Evetse, orası bir yükseltme kapısıdır.

---

## 🧩 2. Temel kavramlar

| Kavram | Ne demek |
| :--- | :--- |
| **uid / gid / grup** | Kimlik ve üyelikler (`id` komutu) |
| **Dosya izinleri** | `rwx` — kim okuyabilir/yazabilir/çalıştırabilir |
| **sudo** | Başka kullanıcı (genelde root) olarak komut çalıştırma |
| **SUID / SGID** | Çalıştıran kişinin değil, **sahibinin** yetkisiyle koşan binary |
| **cron** | Zamanlanmış görevler (çoğu root çalışır) |
| **PATH** | Komutların arandığı dizin listesi (kaçırılabilir) |

---

## 🎯 3. Tipik privesc vektörleri (ne ararız)

- **sudo misconfig** → `sudo -l`: NOPASSWD veya istismar edilebilir binary → **GTFOBins**
- **SUID binary** → `find / -perm -4000 2>/dev/null` → **GTFOBins**
- **cron job** → root'un çalıştırdığı, bizim **yazabildiğimiz** script
- **sızan şifre** → config dosyaları, `.bash_history`, `ps` (komut satırı), env değişkenleri
- **PATH hijacking** → SUID program göreli komut çağırıyorsa
- **yazılabilir `/etc/passwd`** veya **sudoers**
- **capabilities** → `getcap -r / 2>/dev/null`
- **kernel exploit** → çekirdek eskiyse (son çare)

---

## 🔧 4. Araçlar

| Araç | Ne işe yarar |
| :--- | :--- |
| **linpeas.sh** ⭐ | Tüm privesc yollarını otomatik tarar (renkli raporlar) |
| **GTFOBins** | "Şu binary ile nasıl root olurum" sözlüğü (site) |
| **pspy** | root'un çalıştırdığı cron/process'leri canlı izle |
| **linux-exploit-suggester** | Kernel exploit önerir |

---

## 🗺️ 5. Metodoloji akışı

```
1. Oryantasyon → id · sudo -l · uname -a · hostname
2. Otomatik    → linpeas.sh çalıştır
3. Elle bak    → sudo -l, SUID, cron, sızan creds, env
4. Vektör seç  → en kolay/net olanı (GTFOBins'e bak)
5. İstismar    → root shell → root.txt
```

> 💡 Dumb shell'de ilk iş: `python3 -c 'import pty;pty.spawn("/bin/bash")'` (TTY yükselt).

---

## ⚡ Özet (tek cümle)

> **Linux privesc = yanlış izin/ayar avı.** `linpeas` tarar, `sudo -l` + SUID + cron ilk bakılacaklar, **GTFOBins** nasıl sömüreceğini söyler.

---
[← Ana Sayfaya Dön](../README.md)
