# 🏔️ TryHackMe: Summit — Write-Up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-212C42?style=flat-square&logo=tryhackme&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=flat-square)
![Category](https://img.shields.io/badge/Category-Purple%20Team%20%2F%20SOC-blue?style=flat-square)

---

## 📌 Genel Bakış

* **Platform:** [TryHackMe](https://tryhackme.com/)
* **Oda:** [Summit](https://tryhackme.com/room/summit)
* **Kategori:** Purple Teaming, Tehdit Avcılığı (Threat Hunting), Tespit Mühendisliği (Detection Engineering)
* **Temel Konseptler:** Pyramid of Pain, MITRE ATT&CK, Sysmon, Sigma Kuralları

---

## 📖 Senaryo

**PicoSecure** bünyesinde bir SOC analisti olarak, harici bir sızma testi uzmanı (**Sphinx**) ile iteratif bir Purple Team tatbikatı yürütüyoruz. Sphinx, simüle edilmiş bir kullanıcı bilgisayarına sırayla zararlı yazılımlar ve saldırı teknikleri uyguluyor. Amacımız, **Pyramid of Pain (Acı Piramidi)** basamaklarını tırmanarak her aşamada saldırganı tespit edip engellemek ve operasyon maliyetini artırarak sistemden uzaklaştırmak.

```mermaid
graph TD
    TTP["TTPs (Taktik, Teknik ve Prosedürler) — En Zor"]
    Tools["Tools (Araçlar)"]
    Artifacts["Network / Host Artifacts (Kalıntılar)"]
    Domain["Domain Names (Alan Adları)"]
    IP["IP Addresses (IP Adresleri)"]
    Hash["Hash Values (Hash Değerleri) — En Kolay"]

    TTP --> Tools
    Tools --> Artifacts
    Artifacts --> Domain
    Domain --> IP
    IP --> Hash
```

---

## 🛠️ Aşama Aşama Çözüm

### 1. Seviye: Hash Değeri Engelleme (`sample1.exe`)
* **Piramit Basamağı:** Hash Values
* **Analiz:** `sample1.exe` dosyası **Malware Sandbox** üzerinde analiz edildi.
  * **Tag:** `Trojan.Metasploit.A`
  * **MD5:** `cbda8ae000aa9cbe7c8b982bae006c2a`
  * **SHA1:** `83d2791ca93e58688598485aa62597c0ebbf7610`
  * **SHA256:** `9c550591a25c6228cb7d74d970d133d75c961ffed2ef7180144859cc09efca8c`
* **Aksiyon:** **Manage Hashes** panelinden MD5 hash değeri kara listeye eklendi.
* **Flag 1:** `THM{f3cbf08151a11a6a331db9c6cf5f4fe4}`

---

### 2. Seviye: IP Adresi Engelleme (`sample2.exe`)
* **Piramit Basamağı:** IP Addresses
* **Analiz:** Saldırgan dosyayı değiştirerek hash engelini aştı. Sandbox **Network** sekmesinde C2 bağlantısı tespit edildi:
  * **Hedef IP:** `154.35.10.113`
  * **Port:** `4444` (HTTP `GET /uvLk8YI32`)
* **Aksiyon:** **Firewall Manager** üzerinden dışarı çıkış (Egress) kuralı oluşturuldu:
  * **Type:** `Egress`
  * **Source IP:** `Any`
  * **Destination IP:** `154.35.10.113`
  * **Action:** `Deny`
* **Flag 2:** `THM{2ff48a3421a938b388418be273f4806d}`

---

### 3. Seviye: Alan Adı Engelleme (`sample3.exe`)
* **Piramit Basamağı:** Domain Names
* **Analiz:** Sabit IP engellenince saldırgan alan adına geçti. Sandbox DNS kayıtlarında zararlı domain tespit edildi:
  * **Domain:** `emudyn.bresonicz.info` (`62.123.140.9`)
* **Aksiyon:** **DNS Rule Manager** üzerinden engelleme kuralı tanımlandı:
  * **Category:** `Malware`
  * **Domain Name:** `emudyn.bresonicz.info`
  * **Action:** `Deny`
* **Flag 3:** `THM{4eca9e2f61a19ecd5df34c788e7dce16}`

---

### 4. Seviye: Kayıt Defteri / Savunmayı Atlatma (`sample4.exe`)
* **Piramit Basamağı:** Host Artifacts / Tools
* **Analiz:** Sandbox **Registry Activity** sekmesinde zararlının Windows Defender gerçek zamanlı korumasını kapatmaya çalıştığı görüldü:
  * **Key:** `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows Defender\Real-Time Protection`
  * **Name:** `DisableRealtimeMonitoring`
  * **Value:** `1`
* **Aksiyon:** **Sigma Rule Builder** ile tespit kuralı yazıldı:
  * **Log Source:** `Sysmon Event Logs` → `Registry Modifications`
  * **Registry Key:** `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows Defender\Real-Time Protection`
  * **Registry Name:** `DisableRealtimeMonitoring`
  * **Value:** `1`
  * **MITRE ATT&CK:** `Defense Evasion (TA0005)`
* **Flag 4:** `THM{c956f455fc076aea829799c0876ee399}`

---

### 5. Seviye: TTPs — C2 Beaconing Tespiti (`outgoing_connections.log`)
* **Piramit Basamağı:** TTPs
* **Analiz:** Gelen ağ bağlantı logları incelendiğinde düzenli aralıklarla ve sabit boyutta paket gönderen bir C2 beaconing (kalp atışı) trafiği tespit edildi:
  * **Paket Boyutu:** `97` byte
  * **Sıklık:** Her 30 dakikada bir (`1800` saniye)
* **Aksiyon:** **Sigma Rule Builder** üzerinden ağ davranış kuralı eklendi:
  * **Log Source:** `Sysmon Event Logs` → `Network Connections`
  * **Remote IP / Port:** `Any`
  * **Size:** `97`
  * **Frequency:** `1800`
  * **MITRE ATT&CK:** `Command and Control (TA0011)`
* **Flag 5:** `THM{46b21c4410e47dc5729ceadef0fc722e}`

---

### 6. Seviye: TTPs — Veri Sızdırma / Staging (`commands.log`)
* **Piramit Basamağı:** TTPs (Final)
* **Analiz:** `commands.log` incelendiğinde saldırganın keşif komutlarının çıktılarını kullanıcı ekranından gizleyerek tek bir dosyada topladığı görüldü:
  ```cmd
  dir c:\ >> %temp%\exfiltr8.log
  net localgroup administrator >> %temp%\exfiltr8.log
  systeminfo >> %temp%\exfiltr8.log
  ipconfig /all >> %temp%\exfiltr8.log
  ```
* **Aksiyon:** **Sigma Rule Builder** üzerinden dosya oluşturma kuralı yazıldı:
  * **Log Source:** `Sysmon Event Logs` → `File Creation and Modification`
  * **File Path:** `%temp%`
  * **File Name:** `exfiltr8.log`
  * **MITRE ATT&CK:** `Exfiltration (TA0010)`
* **Final Flag:** `THM{c8951b2ad24bbcbac60c16cf2c83d92c}`

---

## 📊 Özet Tablosu

| Seviye | Piramit Katmanı | Kullanılan Araç | MITRE ATT&CK |
| :--- | :--- | :--- | :--- |
| 1 | Hash Values | Manage Hashes | — |
| 2 | IP Addresses | Firewall Manager (Egress) | — |
| 3 | Domain Names | DNS Rule Manager | — |
| 4 | Host Artifacts | Sigma (Registry) | Defense Evasion (`TA0005`) |
| 5 | TTPs | Sigma (Network) | Command and Control (`TA0011`) |
| 6 | TTPs | Sigma (File Creation) | Exfiltration (`TA0010`) |

---
[← Ana Sayfaya Dön](../../README.md)
