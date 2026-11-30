# 🛡️ Hosteva SecPanel: 5-in-1 Otonom Güvenlik Mimarisi

**Resmi Dokümantasyon:** Hosteva Security Architecture Standard  
**Kapsam:** AI Kodlama Ajanları, CI/CD Pipeline'ları, Geliştirici Ortamları (Cursor, Claude Code, Antigravity)

---

## 🎯 Giriş

Modern yazılım geliştirme süreçlerinde güvenlik yalnızca periyodik bir "tarama raporu" almaktan ibaret değildir. Hosteva SecPanel, yapay zeka kodlama ajanlarını ve geliştirme araçlarını doğrudan **5'i 1 Arada Otonom Güvenlik Savunma Motoru** ile donatır.

Bu mimari; statik kod analizini, küresel CVE istihbaratını, dinamik leke analizini, defansif kodlama kurallarını ve otonom yama üretimini tek bir çatı altında birleştirir.

---

## 🏛️ 5 Temel Güvenlik Sütunu (5-in-1 Pillars)

```
┌────────────────────────────────────────────────────────────────────────┐
│             HOSTEVAN SECPANEL 5-IN-1 OTONOM GÜVENLİK MOTORU            │
├───────────────┬───────────────┬───────────────┬──────────────┬─────────┤
│   SÜTUN 1     │    SÜTUN 2    │    SÜTUN 3    │   SÜTUN 4    │ SÜTUN 5 │
│   6 Aşamalı   │    STRIDE     │ Sıfır Sızıntı │ Kurumsal     │ Ajan    │
│   Otonom      │    Tehdit     │ ve Defansif   │ Standart     │ Savunma │
│   Denetim     │  Modellemesi  │ Kodlama       │ (OWASP/MITRE)│ & Güven │
└───────────────┴───────────────┴───────────────┴──────────────┴─────────┘
```

---

### SÜTUN 1: 6 Aşamalı Otonom Denetim Motoru (Phased Audit & Verification Engine)
Yapay zeka modellerinin aceleyle yüzeysel veya uydurma liste çıkarmasını engelleyen, katı adımlarla çalışan denetim mekanizmasıdır:
1. **Mimari Keşif (Reconnaissance):** Tüm giriş kapılarını (API, WebSocket, CLI) haritalandırır.
2. **Güven Sınırları (Trust Boundaries):** Kullanıcı verisinin ulaştığı hassas fonksiyonları (Sink) tespit eder.
3. **Canlı Zafiyet İstihbaratı:** Hosteva MCP aracılığıyla 410.000+ CVE, EPSS exploit olasılığı ve CISA KEV aktif tehditlerini çeker.
4. **İstismar & Doğrulama:** Açığın kod bağlamında gerçekten tetiklenip tetiklenemeyeceğini test eder; yanlış pozitifleri eler.
5. **Sıfır Hata Yama:** SecPanel'in doğrulanmış hedef sürüm ve yama rehberini koda uygular.
6. **Kalıcı Denetim Defteri:** `.secpanel/audit_ledger.json` dosyasıyla taranan her satırı kayıt altına alır.

---

### SÜTUN 2: Canlı Mimari Tehdit Modellemesi (STRIDE Threat Modeling)
Kod tabanı yazılırken ya da incelenirken Microsoft/OWASP standardı olan STRIDE metodolojisini kod seviyesinde işletir:
- **S**poofing (Kimlik Sahtekarlığı): Zayıf oturum, JWT imza kontrolsüzlüğü.
- **T**ampering (Veri Tahrifatı): CSRF token eksikliği, şifrelenmemiş veri transferi.
- **R**epudiation (İnkar Edilemezlik): Güvenlik açısından kritik işlemlerin loglanmaması.
- **I**nformation Disclosure (Bilgi İfşası): Hata mesajlarında stack-trace veya SQL dökülmesi.
- **D**enial of Service (Hizmet Engelleme): Limitsiz dosya yükleme, regex DoS (ReDoS), bellek sızıntıları.
- **E**levation of Privilege (Yetki Yükseltme): IDOR / BOLA açıkları, rol kontrolsüz API erişimi.

---

### SÜTUN 3: Sıfır Sızıntı ve Defansif Kodlama (Zero Secret & Zero DOM Leakage)
- **Zero Secret Leakage:** Canlı ortamda kullanılan hiçbir API anahtarı, Bearer token veya şifre koda yazılamaz. Kodlama anında linter tarafından bloke edilir.
- **Zero DOM Leakage:** İstemci tarafında yetkisiz rollerin görmemesi gereken hiçbir HTML elemanı statik olarak sunulamaz; her şey oturum izniyle dinamik render edilir.
- **Zorunlu Parametrik Sorgulama:** Ham SQL birleştirmeleri mutlak surette engellenir.

---

### SÜTUN 4: Kurumsal Uyumluluk Matrisi (OWASP ASVS & MITRE ATT&CK)
Bulunan tüm güvenlik bulguları kurumsal standartlara göre sınıflandırılır:
- **CWE / CVSS v3.1:** Zafiyetin ciddiyet seviyesi (Critical, High, Medium, Low).
- **EPSS (Exploit Prediction Scoring System):** Zafiyetin önümüzdeki 30 gün içinde siber saldırganlarca kullanılma yüzdesi.
- **CISA KEV:** Zafiyetin dünyada fiilen istismar edildiğinin kanıtı.

---

### SÜTUN 5: Ajan Savunması ve Güvenli Araç Yürütme (Agent Hardening)
AI kodlama ajanlarının üçüncü taraf açık kaynak kütüphanelerden veya zararlı commit'lerden gelen **Prompt Injection** saldırılarıyla manipüle edilmesini önleyen güvenlik kalkanıdır:
- Güvenli komut çalıştırma sınırları (Arbitrary shell execution engeli).
- Dış ağlara yetkisiz veri sızdırma (Data exfiltration) koruması.
