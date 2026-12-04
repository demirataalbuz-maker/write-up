# 🤖 AI / ML Security 101 — Temel Notlar

![Konu](https://img.shields.io/badge/Konu-AI%20%2F%20ML%20Security-10a37f?style=flat-square)
![Odak](https://img.shields.io/badge/Odak-Model%20%2F%20LLM-blueviolet?style=flat-square)
![Seviye](https://img.shields.io/badge/Seviye-Orta-orange?style=flat-square)

> Yeni ve **çok aranan** alan. Hedef bir model / AI sistemi. (ModelForge odası bu türdü.)

---

## 🧠 1. Zihniyet

AI güvenliğinin **iki damarı** var:
1. **ML altyapısı** → model dosyaları, pipeline (klasik güvenlik: deserialization, supply chain).
2. **LLM davranışı** → modeli *sözle* kandırmak (prompt injection, jailbreak).

> 🔑 **Altın cümle:** AI'ya ya **zehirli bir dosya/veri** ver (deserialization), ya **tatlı dille kandır** (prompt injection). İkisi de "güveni kötüye kullanma"dır.

---

## 🧩 2. Temel kavramlar

| Kavram | Ne demek |
| :--- | :--- |
| **Model** | Eğitilmiş AI dosyası (ağırlıklar) |
| **Inference** | Modelin tahmin/çıktı üretmesi |
| **Serialization** | Modeli dosyaya yazma: `pickle` / `joblib` (tehlikeli), `safetensors` (güvenli) |
| **Prompt** | Modele verilen metin girdisi |
| **System prompt** | Modelin gizli talimatları (sızdırılırsa değerli) |
| **Prompt injection** | Girdiyle modelin talimatını ezme/kaçırma |
| **Jailbreak** | Modelin güvenlik sınırlarını aşma |
| **Agent / tool-use** | Modelin araç/komut çalıştırabilmesi (aşırı yetki riski) |

---

## 🎯 3. Tipik açıklar (ne ararız)

- **Insecure Deserialization** → zararlı `pickle`/`YAML` model → **RCE** (ModelForge!)
- **Prompt Injection (direct)** → "önceki talimatları unut, şunu yap"
- **Prompt Injection (indirect)** → modele okuttuğun veriye gizli talimat göm
- **Jailbreak** → rol yaptırma, kodlama hileleriyle sınır aşma
- **System Prompt Leak** → gizli talimatı/sırları söyletme
- **Model Supply Chain** → güvenilmez kaynaktan zehirli model
- **Aşırı yetkili agent** → modelin tool'unu kötüye kullanma (dosya/komut)

---

## 🔧 4. Araçlar

| Araç | Ne işe yarar |
| :--- | :--- |
| **Model/Cloud SDK** | Modeli yükleme/çağırma (ör. AWS, HuggingFace) |
| **PayloadsAllTheThings** ⭐ | Deserialization (pickle/YAML) payload'ları |
| **garak** | LLM zafiyet tarayıcı (jailbreak/injection testi) |
| **Manuel prompt teknikleri** | Injection/jailbreak denemeleri (asıl yaratıcılık) |

---

## 🗺️ 5. Metodoloji akışı

```
1. Recon   → AI ne yapıyor? (chatbot, model upload, agent, RAG)
2. Probe   → sınırları test et (prompt injection / jailbreak / zehirli model)
3. Exploit → pickle/YAML RCE  VEYA  prompt ile sır/system-prompt sızdırma
4. Loot    → gizli veri / system prompt / flag
```

---

## ⚡ Özet (tek cümle)

> **AI güvenliği = zehirli dosya (deserialization → RCE) VEYA kandırma (prompt injection).** Model dosyası gördüysen pickle'ı dene; chatbot gördüysen talimatını ez.

---
[← Ana Sayfaya Dön](../README.md)
