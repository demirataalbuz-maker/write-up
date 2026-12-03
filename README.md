# 🛡️ Cybersecurity Write-Ups

Bu repo; **TryHackMe**, **HackTheBox** ve çeşitli CTF platformlarında çözdüğüm odaların, makinelerin ve laboratuvarların teknik analizlerini ve çözüm raporlarını (write-up) içerir.

Her platform kendi klasörü altında, her makine/oda ise kendi alt klasöründe yer alır.

---

## 📂 Çözülen Makineler & Odalar

### 🟢 TryHackMe

| Makine / Oda | Kategori | Zorluk | Konular | Rapor |
| :--- | :--- | :--- | :--- | :--- |
| **Beach Bar** | Web Exploitation / Linux PrivEsc | Easy | YAML insecure deserialization RCE, `ps` ile şifre sızması, `su root` | [Raporu Oku](./TryHackMe/Beach%20Bar/README.md) |
| **ModelForge** | Web / ML Security | Medium | pickle RCE, picklescan bypass (CVE-2025-10155), container escape, sudo rsync privesc | [Raporu Oku](./TryHackMe/ModelForge/README.md) |
| **Pickle Rick** | Web Exploitation / CTF | Easy | Web keşfi, komut enjeksiyonu, yetki yükseltme (sudo) | [Raporu Oku](./TryHackMe/Pickle%20Rick/README.md) |
| **Summit** | Purple Team / SOC | Medium | Pyramid of Pain, Sigma, Sysmon, MITRE ATT&CK | [Raporu Oku](./TryHackMe/Summit/README.md) |

---

## 📝 Notlar & Cheat-Sheet'ler

Her yeni konuya başlarken aldığım temel notlar — tekrar ve hızlı referans için.

| Not | Konu | Oku |
| :--- | :--- | :--- |
| **Cloud Pentest 101** | AWS, Cognito, IAM, DynamoDB temelleri; bulut pentest zihniyeti | [Notu Oku](./Notlar/Cloud-Pentest-101.md) |

---

## 📁 Klasör Yapısı

```text
write-up/
├── README.md
├── Notlar/
│   └── Cloud-Pentest-101.md
└── TryHackMe/
    ├── Beach Bar/
    │   └── README.md
    ├── ModelForge/
    │   └── README.md
    ├── Pickle Rick/
    │   └── README.md
    └── Summit/
        └── README.md
```
