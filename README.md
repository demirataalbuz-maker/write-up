# TryHackMe: Summit — Purple Team & Detection Engineering Write-Up

![TryHackMe Summit Banner](https://tryhackme-images.s3.amazonaws.com/room-icons/91a8507c37617b01b6378411d73a72ea.png)

## 📌 Genel Bakış (Overview)
* **Platform:** [TryHackMe](https://tryhackme.com/)
* **Oda Adı:** [Summit](https://tryhackme.com/room/summit)
* **Zorluk:** Orta (Medium) / SOC Level 1
* **Kategori:** Purple Teaming, Tehdit Avcılığı (Threat Hunting), Tespit Mühendisliği (Detection Engineering)
* **Temel Konsept:** **Pyramid of Pain (Acı Piramidi)** ve **MITRE ATT&CK**

---

## 📖 Senaryo ve Amaç (Scenario)
**PicoSecure** kurumu bünyesinde bir Mavi Takım (Blue Team / SOC Analisti) olarak görev alıyoruz. Şirketin savunma ve tespit kabiliyetlerini test etmek amacıyla harici bir sızma testi uzmanı (**Sphinx**) ile kontrollü bir Purple Team tatbikatı yürütüyoruz.

Sphinx, şirket ağına sızmak için giderek karmaşıklaşan zararlı yazılımlar (`sample1.exe`'den başlayarak) ve teknikler denemektedir. Bizim amacımız ise **Pyramid of Pain (Acı Piramidi)** basamaklarını sırayla tırmanarak her aşamada saldırganın hareketlerini analiz etmek, savunma sistemlerimizi (Hashes, Firewall, DNS, Sysmon/Sigma) yapılandırıp saldırganı kalıcı olarak püskürtmektir.

---

## 🔺 Pyramid of Pain (Acı Piramidi) Nedir?
Acı Piramidi, bir saldırganın kullandığı göstergeleri (IOC) engellediğimizde ona yaşattığımız operasyonel maliyeti ve zorluğu ifade eder:

```mermaid
graph TD
    TTP["TTPs (Taktik, Teknik ve Prosedürler) - En Yüksek Acı"]
    Tools["Tools (Araçlar)"]
    Artifacts["Network / Host Artifacts (Kalıntılar)"]
    Domain["Domain Names (Alan Adları)"]
    IP["IP Addresses (IP Adresleri)"]
    Hash["Hash Values (Hash Değerleri) - En Kolay"]

    TTP --> Tools
    Tools --> Artifacts
    Artifacts --> Domain
    Domain --> IP
    IP --> Hash
```

---

## 🛠️ Aşama Aşama Çözüm (Walkthrough)

### 1. Seviye: Hash Değeri Seviyesi (`sample1.exe`)
* **Piramit Basamağı:** Hash Values (Trivial / Kolay)
* **Analiz:** 
  `sample1.exe` dosyası **Malware Sandbox** ortamına yüklendi ve statik analizi gerçekleştirildi.
  * **MD5:** `cbda8ae000aa9cbe7c8b982bae006c2a`
  * **SHA256:** `9c550591a25c6228cb7d74d970d133d75c961ffed2ef7180144859cc09efca8c`
* **Alınan Aksiyon:** 
  **Manage Hashes** yönetim paneline gidilerek MD5 algoritması seçildi ve hash değeri kara listeye (Blocklist) eklendi.
* **Sonuç:** Saldırganın zararlı dosyası hash tabanlı olarak engellendi.
* **Bayrak (Flag 1):** `THM{f3cbf08151a11a6a331db9c6cf5f4fe4}`

---

### 2. Seviye: IP Adresi Seviyesi (`sample2.exe`)
* **Piramit Basamağı:** IP Addresses (Easy / Kolay)
* **Analiz:** 
  Saldırgan dosyanın kodunu güncelleyerek hash filtresini atlattı. Dosya yeniden Sandbox'a atıldı ve **Network Activity (Ağ Trafiği)** incelendi:
  * Hedef (C2) IP: `154.35.10.113`
  * Port: `4444` (Standart Metasploit payload portu)
  * İstek: `GET /uvLk8YI32`
* **Alınan Aksiyon:** 
  İç ağdaki sistemlerin zararlının komuta kontrol sunucusuyla konuşmasını engellemek için **Firewall Manager** üzerinde bir çıkış (Egress) kuralı yazıldı:
  * **Type:** `Egress` (Outbound)
  * **Source:** `Any`
  * **Destination:** `154.35.10.113`
  * **Action:** `Deny`
* **Sonuç:** C2 sunucusuyla olan tüm ağ çıkış trafiği kesildi.
* **Bayrak (Flag 2):** `THM{2ff48a3421a938b388418be273f4806d}`

---

### 3. Seviye: Alan Adı Seviyesi (`sample3.exe`)
* **Piramit Basamağı:** Domain Names (Simple / Basit)
* **Analiz:** 
  Statik IP'si engellenen saldırgan, dinamik DNS/Domain altyapısına geçti. Sandbox ağ trafiğinde DNS sorguları incelendi:
  * Çözümlenen Domain: `emudyn.bresonicz.info`
  * IP: `62.123.140.9`
* **Alınan Aksiyon:** 
  Saldırgan IP adresini değiştirse bile alan adını çözememesi için **DNS Rule Manager** kullanıldı:
  * **Category:** `Malware`
  * **Domain Name:** `emudyn.bresonicz.info`
  * **Action:** `Deny`
* **Sonuç:** Zararlı domain adı şirket DNS sunucusunda bloklandı.
* **Bayrak (Flag 3):** `THM{4eca9e2f61a19ecd5df34c788e7dce16}`

---

### 4. Seviye: Savunmayı Atlatma / Kayıt Defteri (`sample4.exe`)
* **Piramit Basamağı:** Tools & Host Artifacts (Annoying / Can Sıkıcı)
* **Analiz:** 
  Saldırgan ağ tabanlı engellemeleri aşmak için host üzerinde antivirüs yazılımını devre dışı bırakmayı hedefledi. Sandbox'ın **Registry Activity** raporu incelendiğinde zararlının şu anahtarı değiştirdiği tespit edildi:
  * **Process:** `sample4.exe`
  * **Key:** `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows Defender\Real-Time Protection`
  * **Name:** `DisableRealtimeMonitoring`
  * **Value:** `1` (Antivirüsün gerçek zamanlı korumasını kapatma girişimi)
  * **Taktik:** MITRE ATT&CK **Defense Evasion (TA0005)**
* **Alınan Aksiyon:** 
  **Sigma Rule Builder** kullanılarak bir host tespit kuralı oluşturuldu:
  * **Log Source:** Sysmon Event Logs $\rightarrow$ `Registry Modifications`
  * **Target Key:** `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows Defender\Real-Time Protection`
  * **Target Name:** `DisableRealtimeMonitoring`
  * **Value:** `1`
  * **Tactic:** `Defense Evasion`
* **Sonuç:** Antivirüsü kapatmaya çalışan zararlı aktivite Sysmon aracılığıyla anında yakalandı.
* **Bayrak (Flag 4):** `THM{c956f455fc076aea829799c0876ee399}`

---

### 5. Seviye: TTPs — Düzenli Ağ Sinyali / Beaconing (`outgoing_connections.log`)
* **Piramit Basamağı:** TTPs (Tough / Zor)
* **Analiz:** 
  Saldırgan doğrudan çalıştırılabilir bir dosya göndermek yerine arka planda gizlenen bir ajanın ağ loglarını (`outgoing_connections.log`) bıraktı. Loglar analiz edildiğinde klasik bir **C2 Beaconing (Kalp Atışı)** davranışı saptandı:
  * Giden tüm sinyal paketlerinin boyutu: Sabit **`97` byte**
  * Sinyal gönderim sıklığı: Tam olarak her 30 dakikada bir (**`1800` saniye**)
  * Taktik: MITRE ATT&CK **Command and Control (TA0011)**
* **Alınan Aksiyon:** 
  Ağ tabanlı davranış kuralı için **Sigma Rule Builder** konfigüre edildi:
  * **Log Source:** Sysmon Event Logs $\rightarrow$ `Network Connections`
  * **Packet Size:** `97`
  * **Frequency:** `1800`
  * **Remote IP/Port:** `Any`
  * **Tactic:** `Command and Control (TA0011)`
* **Sonuç:** Gizli C2 sinyalleşmesi davranışsal olarak tespit edilip izole edildi.
* **Bayrak (Flag 5):** `THM{46b21c4410e47dc5729ceadef0fc722e}`

---

### 6. Seviye: TTPs — Veri Sızdırma / Data Staging (`commands.log`)
* **Piramit Basamağı:** TTPs (Tough / Zor) - Final
* **Analiz:** 
  Sphinx tarafından gönderilen `commands.log` dosyasında sistem keşif komutlarının çıktılarının gizlice tek bir dosyaya yönlendirildiği görüldü:
  ```cmd
  dir c:\ >> %temp%\exfiltr8.log
  net localgroup administrator >> %temp%\exfiltr8.log
  systeminfo >> %temp%\exfiltr8.log
  ipconfig /all >> %temp%\exfiltr8.log
  ```
  `>>` operatörü kullanılarak komut çıktıları kullanıcı ekranından gizlenmiş ve `%temp%\exfiltr8.log` dosyasında paketlenmiştir. Bu aktivite **Exfiltration / Veri Sızdırma (TA0010)** tekniğidir.
* **Alınan Aksiyon:** 
  Dosya oluşturma aktivitesini yakalamak için son Sigma kuralı tanımlandı:
  * **Log Source:** Sysmon Event Logs $\rightarrow$ `File Creation and Modification`
  * **File Path:** `%temp%`
  * **File Name:** `exfiltr8.log`
  * **Tactic:** `Exfiltration (TA0010)`
* **Sonuç:** Bilgi kaçırma girişimi başarıyla engellendi, saldırgan pes etti ve tatbikat başarıyla sonuçlandı.
* **Final Bayrağı (Flag 6):** `THM{c8951b2ad24bbcbac60c16cf2c83d92c}`

---

## 🎯 Çıkarılan Dersler (Key Takeaways)
1. **Hash Engellemek Yetersizdir:** Koddaki 1 byte'lık değişiklik hash değerini tamamen değiştirir.
2. **IP ve Domain Seviyesi Savunma:** Ağ seviyesindeki bloklamalar saldırganın yeni altyapı satın almasını veya domain kaydetmesini gerektirerek operasyonel maliyetini artırır.
3. **Davranışsal Tespit (TTPs) En Etkili Savunmadır:** Saldırgan araçlarını ve IP'lerini değiştirebilir; ancak sistem keşif yöntemleri, C2 beaconing ritimleri ve veri kaçırma kalıpları gibi davranışlarını kolay kolay değiştiremez. Sigma ve Sysmon gibi araçlar sayesinde tehditler davranış aşamasında etkisiz hale getirilebilir.

---
*Bu rapor Purple Teaming ve Detection Engineering pratikleri kapsamında hazırlanmıştır.*
