# 📝 Notlar & Cheat-Sheet'ler

Her yeni konuya başlarken aldığım temel **"101"** notları — hızlı referans ve tekrar için. Hepsi aynı kalıpta:
**zihniyet → temel kavramlar → tipik açıklar → araçlar → metodoloji akışı → tek cümle özet.**

---

## 🔴 Saldırı (Red / Offensive)

| Not | Konu |
| :--- | :--- |
| [🌐 Web Pentest 101](./Web-Pentest-101.md) | HTTP, girdi noktaları, OWASP açıkları (SQLi/SSTI/IDOR...) |
| [🐧 Linux Privesc 101](./Linux-Privesc-101.md) | sudo / SUID / cron, linpeas, GTFOBins |
| [🪟 Windows Privesc 101](./Windows-Privesc-101.md) | token / servis / registry, winPEAS, Potato |
| [🏢 Active Directory 101](./Active-Directory-101.md) | Kerberos, BloodHound, Domain Admin yolu |
| [☁️ Cloud Pentest 101](./Cloud-Pentest-101.md) | AWS, Cognito, IAM, DynamoDB; bulut zihniyeti |
| [🤖 AI / ML Security 101](./AI-ML-Security-101.md) | deserialization RCE, prompt injection, jailbreak |

## 🔵 Savunma (Blue / Defensive)

| Not | Konu |
| :--- | :--- |
| [🔵 Blue Team / DFIR 101](./Blue-Team-DFIR-101.md) | log / SIEM, timeline, Sigma/YARA, MITRE ATT&CK |

---

## 🧭 Önerilen çalışma sırası

```
ÖNCE (THM ekmeği):   Web · Linux Privesc · Windows Privesc
SONRA:               Active Directory · Cloud
DENGE İÇİN:          Blue · AI  (günlük red/blue/AI karışımı)
İLERİDE:             macOS · Mobile · Wireless
```

> 💡 Hepsi aynı 5 fazın (keşif → gir → yüksel → ganimet) farklı kılıkları.
> Red'de "makine", Cloud'da "izin", Blue'da "soruşturma", AI'da "kandırma", AD'de "kat kat tırmanma".

---
[← Ana Sayfaya Dön](../README.md)
