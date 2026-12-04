# 🏢 Active Directory 101 — Temel Notlar

![Konu](https://img.shields.io/badge/Konu-Active%20Directory-0078D6?style=flat-square&logo=windows&logoColor=white)
![Odak](https://img.shields.io/badge/Odak-Domain%20%2F%20Kurumsal-red?style=flat-square)
![Seviye](https://img.shields.io/badge/Seviye-Orta-orange?style=flat-square)

> Artık tek makine değil, bir **ağ (domain)**. Kurumsal red team'in kalbi. Amaç: bir kullanıcıdan başlayıp **Domain Admin**'e ulaşmak.

---

## 🧠 1. Zihniyet

AD'de tek bir zayıf kullanıcı, **tüm domain'e** açılan ilk kapıdır. Tek bir exploit değil, **ilişki zinciri** takip edersin: "bu kullanıcı → şu gruba → şu makineye → DC'ye."

> 🔑 **Altın cümle:** *"Elimdeki kimlikten Domain Admin'e giden bir YOL var mı?"* — AD saldırısı tek sıçrama değil, **yol bulmacasıdır** (yatay + dikey hareket).

---

## 🧩 2. Temel kavramlar

| Kavram | Ne demek |
| :--- | :--- |
| **Domain** | Merkezi yönetilen kullanıcı/makine topluluğu |
| **Domain Controller (DC)** | Domain'i yöneten sunucu — **nihai hedef** |
| **Kerberos** | Kimlik doğrulama protokolü (TGT / TGS biletleri) |
| **NTLM hash** | Şifrenin hash hali (şifre yerine kullanılabilir → PtH) |
| **SPN** | Servis hesabı tanımı (Kerberoasting hedefi) |
| **LDAP** | Dizin sorgu protokolü (enum için) |
| **GPO** | Grup ilkeleri (kötüye kullanılabilir) |

---

## 🎯 3. Tipik teknikler (ne yaparız)

- **Password Spray** → bir şifreyi tüm kullanıcılarda dene
- **AS-REP Roasting** → ön-kimlik doğrulaması kapalı hesapların hash'ini al
- **Kerberoasting** → servis hesabı biletini al → offline kır
- **Pass-the-Hash (PtH)** → şifre yerine NTLM hash ile giriş
- **Pass-the-Ticket** → çalınan Kerberos bileti ile giriş
- **DCSync** → DC'den tüm hash'leri çek (replikasyon taklidi)
- **Golden / Silver Ticket** → sahte Kerberos bileti (kalıcılık)
- **ACL / Delegation abuse** → yanlış izinlerle yetki zinciri

---

## 🔧 4. Araçlar

| Araç | Ne işe yarar |
| :--- | :--- |
| **BloodHound / SharpHound** ⭐ | Saldırı yolunu **görsel** çıkarır (kim → kime) |
| **impacket** | secretsdump, GetUserSPNs, psexec... (İsviçre çakısı) |
| **CrackMapExec (nxc)** | Toplu enum / PtH / spray |
| **mimikatz / Rubeus** | Hash/bilet çalma ve kullanma |
| **enum4linux / ldapsearch** | Domain enumerasyonu |

---

## 🗺️ 5. Metodoloji akışı

```
1. Recon       → domain enum (enum4linux, crackmapexec, ldapsearch)
2. Foothold    → password spray / AS-REP roast → bir user ele geçir
3. Map         → BloodHound ile saldırı yolunu çıkar
4. Lateral     → Kerberoasting, Pass-the-Hash, Pass-the-Ticket
5. Domain Admin → DCSync / Golden Ticket → DC → tüm ağ senin 👑
```

---

## ⚡ Özet (tek cümle)

> **AD = ilişki ve yol avı.** `BloodHound` yolu çizer; bir kullanıcıdan başlayıp (spray/roast) kat kat yükselerek Domain Controller'a ulaşırsın.

---
[← Ana Sayfaya Dön](../README.md)
