---
name: hosteva-security-audit
description: "Hosteva SecPanel 6-Stage Autonomous Security Audit & Zero-Vulnerability Engineering Skill. Conducts multi-phase vulnerability hunting, trust boundary mapping, real-time CVE intelligence verification, false-positive elimination, and zero-syntax-error automated remediation."
---

# 🛡️ Hosteva SecPanel: 6-Stage Autonomous Security Audit Engine

Bu yetenek (Skill), yapay zeka kodlama ajanlarını (Claude Code, Cursor, Antigravity, Copilot vb.) sıradan bir kodlayıcıdan **Kıdemli Siber Güvenlik ve Uygulama Güvenliği (AppSec) Denetçisine** dönüştürür.

Ajan, tek seferde yüzeysel ve uydurma (hallucinated) açık listeleri üretmek yerine; Hosteva SecPanel'in **6 Aşamalı Denetim Döngüsünü** adım adım yürütür.

---

## 🔄 6 Aşamalı Otonom Denetim Döngüsü

### Aşama 1: Mimari Keşif ve Giriş Noktaları (Reconnaissance & Attack Surface)
1. **Giriş Noktalarını Haritalandır:** Projenin dış dünyaya açılan tüm HTTP rotalarını, API endpoint'lerini, WebSocket bağlantılarını ve CLI argümanlarını listele.
2. **Kimlik & Yetki Sınırları:** Hangi rotaların halka açık (public), hangilerinin oturum (auth) ve hangi rollerin (RBAC) kontrolünde olduğunu belirle.
3. **Teknoloji Yığını:** Backend dili, kullanılan framework (Express, Laravel, Django, FastAPI vb.) ve veritabanı sürücüsünü tespit et.

### Aşama 2: Güven Sınırları ve Leke Analizi (Trust Boundaries & Taint Tracing)
1. **Kaynak (Source) Takibi:** Kullanıcıdan gelen `req.body`, `req.query`, `req.params`, form yüklemeleri ve HTTP başlıklarını tespit et.
2. **Hedef (Sink) İzleme:** Bu verilerin hiçbir doğrulama veya sterilizasyon (sanitization) yapılmadan şu fonksiyonlara akıp akmadığını incele:
   - SQL/NoSQL sorguları (`db.query`, `find`, raw string interpolation)
   - Komut yürütücüler (`child_process.exec`, `system()`, `popen`, `eval`)
   - Şablon ve DOM manipülasyonu (`innerHTML`, `dangerouslySetInnerHTML`, `$sce.trustAsHtml`)
   - Dosya sistemi okuma/yazma (`fs.readFile`, `path.join` ile Path Traversal)

### Aşama 3: Gerçek Zamanlı İstihbarat & Bağımlılık Taraması (Hosteva MCP Intel)
1. **Hosteva SecPanel MCP Araçlarını Çağır:**
   - Projedeki bağımlılıkları analiz etmek için derhal `audit_project` veya `scan_dependencies` aracını tetikle.
2. **Doğrulanmış CVE & EPSS Analizi:**
   - Hosteva'nın 410.000+ zafiyet havuzundan gelen sonuçları incele.
   - EPSS skoru yüksek (> %10) veya CISA KEV (Aktif İstismar Kataloğu) listesinde olan zafiyetleri **P0 (Kritik Acil)** olarak işaretle.

### Aşama 4: İstismar Doğrulama ve Yanlış Pozitifleri Eleme (Exploitability & Verification)
1. **Kod Bağlamında Test:** Bir kütüphanede CVE bulunması, projenin mutlaka savunmasız olduğu anlamına gelmez. İlgili zafiyetli fonksiyonun projede gerçekten çağrılıp çağrılmadığını doğrula.
2. **Hosteva İstismar Doğrulayıcı:**
   - Şüpheli zafiyet için `verify_vulnerability` aracını çalıştırarak saldırı vektörünü teyit et.
3. **Yanlış Pozitifleri İptal Et:** Kod tarafından ulaşılamayan (unreachable dead-code) veya güvenli çevreleyicilerle sarılmış paketleri rapor defterinde açıkça gerekçelendirerek düşür.

### Aşama 5: Sıfır Hata Yama Üretimi (Zero-Syntax-Error Auto-Remediation)
1. **Doğrulanmış Çözümü Al:** `get_cve_remediation` aracı ile Hosteva SecPanel'in doğrulanmış hedef sürüm ve yama rehberini çek.
2. **Kodu ve Paketleri Güncelle:**
   - Güvenli sürümü kilitle (`package.json`, `composer.json`, `requirements.txt`).
   - Koddaki zafiyetli fonksiyonu güvenli eşdeğeriyle (parametrik sorgu, strict sanitization, güvenli regex) drop-in replacement olarak değiştir.
3. **Sözdizimi ve Regresyon Doğrulaması:** Yamadan sonra projenin derleme ve sözdizimi kontrolünü (`node --check`, `php -l`, linter) çalıştırarak sıfır kırılma sağla.

### Aşama 6: Kalıcı Denetim Defteri ve Savunma Raporu (Persistent Audit Ledger)
1. Proje kök dizininde `.secpanel/audit_ledger.json` kütüğünü oluştur veya güncelle:
   - Taranan dosyalar
   - Çözülen CVE'ler ve kapatılan zafiyetler
   - Kalan kabul edilebilir düşük riskler
2. Geliştiriciye yönetici özeti, CVSS puanları ve tamamlanan onarımları içeren şeffaf rapor sun.

---

## 🚫 Hosteva Katı Defansif Kodlama Kuralları

1. **Sıfır Canlı Sızıntı (Zero Secret Leakage):** Kod, commit mesajı veya log içerisine ASLA açık metin API anahtarı, şifre veya Bearer token yazma. Daima ortam değişkeni (`process.env`) kullan.
2. **Sıfır DOM Sızıntısı (Zero DOM Leakage):** İstemci tarafı HTML/DOM içerisine kullanıcının yetkisinin olmadığı butonları, gizli API rotalarını veya yönetici eylemlerini statik olarak bırakma.
3. **Zorunlu Parametrik Sorgular:** Dinamik string birleştirme (`"SELECT * WHERE id=" + id`) kesinlikle yasaktır; daima prepared statements (`?` veya `$1`) kullan.
4. **Güvenli Deserialization:** Kullanıcı girdisini doğrudan `JSON.parse` veya nesne açma işlemlerine sokarken prototype pollution kontrollerini işlet.
