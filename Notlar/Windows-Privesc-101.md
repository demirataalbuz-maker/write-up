# 🪟 Windows Privilege Escalation 101 — Temel Notlar

![Konu](https://img.shields.io/badge/Konu-Windows%20PrivEsc-0078D6?style=flat-square&logo=windows&logoColor=white)
![Faz](https://img.shields.io/badge/Faz-Post--Exploitation-red?style=flat-square)
![Seviye](https://img.shields.io/badge/Seviye-Ba%C5%9Flang%C4%B1%C3%A7-brightgreen?style=flat-square)

> Düşük yetkili bir kullanıcıdasın; amaç **SYSTEM** veya **Administrator**. Linux privesc ile aynı mantık, farklı mekanikler.

---

## 🧠 1. Zihniyet

Windows'ta yetki üç şeyden gelir: **token (ayrıcalıklar)**, **servisler** ve **ayarlar (registry/dosya)**. Birinde bir çatlak ararsın.

> 🔑 **Altın cümle:** *"Elimdeki kullanıcının hangi gereksiz ayrıcalığı var, ya da SYSTEM olarak çalışan hangi şeye ben dokunabiliyorum?"*

---

## 🧩 2. Temel kavramlar

| Kavram | Ne demek |
| :--- | :--- |
| **SYSTEM** | En yüksek yetki (Linux'taki root) |
| **Administrator** | Yönetici hesabı |
| **Privileges** | Token ayrıcalıkları: `SeImpersonate`, `SeBackup`, `SeDebug`... |
| **Service** | Arka plan servisleri (çoğu SYSTEM çalışır) |
| **Registry** | Windows ayar veritabanı (şifre saklayabilir) |
| **UAC** | Yetki yükseltme onay mekanizması |

---

## 🎯 3. Tipik privesc vektörleri (ne ararız)

- **`SeImpersonatePrivilege`** → **Potato** saldırıları (JuicyPotato / PrintSpoofer) → SYSTEM
- **Unquoted Service Path** → boşluklu yola sahte exe koy
- **Zayıf servis izinleri** → servisi değiştirip kendi komutunu çalıştır
- **AlwaysInstallElevated** → .msi'yi SYSTEM olarak kurdur
- **Kayıtlı creds** → `cmdkey /list`, registry, `Unattend.xml`, config
- **DLL Hijacking** → eksik DLL'in yerine kendininkini koy
- **Kernel exploit** → yamasız sistemse

---

## 🔧 4. Araçlar

| Araç | Ne işe yarar |
| :--- | :--- |
| **winPEAS** ⭐ | Tüm Windows privesc yollarını otomatik tarar |
| **PowerUp.ps1** | PowerShell ile servis/ayar açıkları bulur |
| **Seatbelt** | Sistem bilgisi/güvenlik ayarı toplar |
| **accesschk** | Servis/dosya izinlerini kontrol eder |

---

## 🗺️ 5. Metodoloji akışı

```
1. Oryantasyon → whoami /priv · whoami /groups · systeminfo
2. Otomatik    → winPEAS çalıştır
3. Elle bak    → SeImpersonate? servis izinleri? kayıtlı creds?
4. Vektör seç  → en net olanı
5. İstismar    → SYSTEM / Administrator shell
```

---

## ⚡ Özet (tek cümle)

> **Windows privesc = token / servis / ayar çatlağı.** `winPEAS` tarar; `whoami /priv` ilk bakılacak (özellikle `SeImpersonate` → Potato → SYSTEM).

---
[← Ana Sayfaya Dön](../README.md)
