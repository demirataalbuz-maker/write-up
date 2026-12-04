# 🔵 Blue Team / DFIR 101 — Temel Notlar

![Konu](https://img.shields.io/badge/Konu-Blue%20Team%20%2F%20DFIR-1f6feb?style=flat-square)
![Odak](https://img.shields.io/badge/Odak-Savunma%20%2F%20Soru%C5%9Fturma-blue?style=flat-square)
![Seviye](https://img.shields.io/badge/Seviye-Orta-orange?style=flat-square)

> **DİKKAT: Burada saldırmıyorsun — SORUŞTURUYORSUN/savunuyorsun.** Red'in tam tersi. (Summit odası bu türdü.) DFIR = Digital Forensics & Incident Response.

---

## 🧠 1. Zihniyet

Sen **dedektifsin** 🕵️. Saldırgan sisteme iz bırakır; senin işin o izleri okuyup **ne olduğunun hikayesini** kurmak: kim, ne zaman, nasıl, ne aldı.

> 🔑 **Altın cümle:** *"Normal ne? Bu ondan nasıl sapıyor?"* — Tespit, **anormalliği** fark etmektir (baseline'dan sapma).

---

## 🧩 2. Temel kavramlar

| Kavram | Ne demek |
| :--- | :--- |
| **Log** | Olay kaydı (sunucu, uygulama, sistem) |
| **SIEM** | Logları toplayıp sorgulatan merkez (Splunk, ELK) |
| **Event ID** | Windows olay numarası (ör. 4624 giriş, 4688 process) |
| **pcap** | Yakalanmış ağ trafiği (Wireshark açar) |
| **IOC** | Indicator of Compromise — saldırı izi (IP, hash, domain) |
| **Timeline** | Olayların zaman sıralı dizilişi |
| **MITRE ATT&CK** | Saldırgan tekniklerinin standart haritası (TTP) |

---

## 🎯 3. Görev türleri (ne yaparız)

- **Log analizi** → SIEM'de anormal giriş/komut ara (Splunk sorguları)
- **Ağ trafiği analizi** → Wireshark/Zeek ile pcap incele (exfiltration, C2)
- **Bellek analizi** → Volatility ile RAM'den zararlı process/bağlantı çıkar
- **Disk / artefakt** → dosya zaman damgaları, kayıt defteri, tarayıcı geçmişi
- **Phishing analizi** → zararlı mail/ek inceleme
- **Tespit kuralı yazma** → **Sigma** (log) / **YARA** (dosya) imzaları
- **ATT&CK eşleme** → gözlemleri saldırgan tekniklerine bağla

---

## 🔧 4. Araçlar

| Araç | Ne işe yarar |
| :--- | :--- |
| **Splunk / ELK** ⭐ | Log toplama + sorgulama (SIEM) |
| **Wireshark / Zeek** | Ağ trafiği analizi |
| **Volatility** | Bellek (RAM) adli analizi |
| **Autopsy** | Disk adli analizi |
| **Sigma / YARA** | Tespit kuralı (log / dosya imzası) |
| **CyberChef** | Veri çözme/dönüştürme (base64, XOR...) |

---

## 🗺️ 5. Metodoloji akışı

```
1. Collect   → logları/pcap/bellek/diski topla
2. Analyze   → anormalliği bul (ne zaman ne oldu)
3. Correlate → olayları birleştir → timeline kur, IOC çıkar
4. Detect    → Sigma / YARA tespit kuralı yaz
5. Respond   → MITRE ATT&CK'e eşle + rapor + müdahale
```

---

## ⚡ Özet (tek cümle)

> **Blue = dedektiflik.** İzleri topla, timeline kur, faili ve yöntemini (ATT&CK) çıkar. Saldırmazsın — **anormalliği yakalarsın.**

---
[← Ana Sayfaya Dön](../README.md)
