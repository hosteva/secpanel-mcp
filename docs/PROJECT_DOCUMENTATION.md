# Hosteva SecPanel - Proje ve MCP Mimarisi Dokümantasyonu (v1.2.0)

Bu doküman, **Hosteva SecPanel** güvenlik platformunun, **Model Context Protocol (MCP)** sunucusunun ve yapay zeka ajanları ile entegrasyon modelinin uçtan uca mimarisini, veri akışını ve operasyonel standartlarını açıklamaktadır.

---

## 1. Yönetici Özeti ve Vizyon

**Hosteva SecPanel**, modern yazılım projelerindeki bağımlılıkları, açık kaynak kütüphaneleri ve altyapı bileşenlerini **300.000+ canlı CVE zafiyet istihbarat veritabanı**, **EPSS istismar tahmin modelleri** ve **CISA KEV (Known Exploited Vulnerabilities)** kataloğu ile gerçek zamanlı eşleştiren kurumsal bir güvenlik ekosistemidir.

### 🎯 Temel Yetenekler
1. **Model Context Protocol (MCP) Entegrasyonu:** Cursor, Claude Desktop, Antigravity IDE, VS Code Copilot ve Windsurf gibi yapay zeka geliştirme ortamlarına tek tıkla bağlanır.
2. **Otomatik Proje Taraması (Zero-Config Auto-Scan):** MCP bir projeye eklendiği anda veya hiçbir argüman almadan (`{}`) çağrıldığında, çalışma dizinindeki `package-lock.json`, `composer.lock`, `requirements.txt`, `yarn.lock`, `pnpm-lock.yaml`, `Pipfile.lock` ve `poetry.lock` dosyalarını otomatik tespit eder ve tarar.
3. **Zenginleştirilmiş JSON Çıktısı:** Salt CVE listesi yerine;
   - Öncelik Skoru (Priority Score: 1-100)
   - Risk Düzeyi (`CRITICAL_URGENT`, `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`)
   - CISA KEV Aktif İstismar Tehdit Uyarıları
   - EPSS İstismar İhtimal Yüzdesi
   - Anında Kopyala-Çalıştır Onarım Komutları (`npm install ...`, `composer require ...`, `pip install ...`)
   - Proje Güvenlik Notu (`A+`, `A`, `B`, `C`, `D`, `F`) ve Güvenlik Skoru (0-100)
4. **Çift Modlu Çalışma:** Hem MCP Stdio JSON-RPC sunucusu hem de doğrudan terminal CLI aracı (`--scan`) olarak çalışabilir. CI/CD pipeline'larında `exit 1` ile güvenlik kapısı oluşturabilir.

---

## 2. Sistem Mimarisi

```mermaid
graph TD
    subgraph "Geliştirici Ortamı (IDE & CLI)"
        IDE["Yapay Zeka IDE (Cursor / Claude / Antigravity)"]
        CLI["Terminal CLI (npx @hosteva/secpanel-mcp --scan)"]
        HOOK["Git Pre-Commit Hook / CI Pipeline"]
    end

    subgraph "Hosteva SecPanel MCP Sunucusu (mcp/index.js)"
        STDIO["Stdio JSON-RPC Handler"]
        AUTODISCOV["Otomatik Bağımlılık ve Alt Dizin Keşfi"]
        CHUNK["15-Paket Mikro-Batch Bölücü"]
        RESOLVE["Akıllı API Anahtarı Çözücü (.env / mcp.json)"]
    end

    subgraph "SecPanel API Ağ Geçidi (https://secpanel.hosteva.net)"
        SECAPI["/api/v1/mcp/* (Rate Limit & Tenant Auth)"]
        MATCHER["Package Matcher (Semver Engine & LRU Cache)"]
        DB[(MariaDB 300.000+ CVE, EPSS & CISA KEV)]
        TRACKER["Proje Sağlık ve Diferansiyel Değişim Takibi"]
        MAILER["Kritik Zafiyet Anlık E-Posta Bildirimi"]
    end

    IDE -->|stdio JSON-RPC| STDIO
    CLI -->|CLI Scan| AUTODISCOV
    HOOK -->|Exit Code 0/1| AUTODISCOV

    STDIO --> AUTODISCOV
    AUTODISCOV --> CHUNK
    CHUNK --> RESOLVE
    RESOLVE -->|HTTPS REST API| SECAPI

    SECAPI --> MATCHER
    MATCHER --> DB
    SECAPI --> TRACKER
    SECAPI --> MAILER
```

---

## 3. Dizin ve Dosya Yapısı

| Dizin / Dosya | Açıklama |
| :--- | :--- |
| `mcp/index.js` | MCP sunucusu (Tools, Prompts, Resources, CLI Scanner, Lockfile Parsers). Sıfır harici bağımlılık. |
| `mcp/package.json` | `@hosteva/secpanel-mcp` v1.2.0 paket konfigürasyonu ve CLI `bin` komutları. |
| `mcp/README.md` | MCP sunucusu için İngilizce & Türkçe kurulum ve entegrasyon kılavuzu. |
| `app/server.js` | SecPanel Express backend ana giriş noktası, IP Guard ve middleware zinciri. |
| `app/routes/mcp.js` | `/api/v1/mcp` REST API yönlendiricisi (`/scan`, `/check-package`, `/cve/:id`, `/quota`, `/verify`, `/health`, `/openapi.json`). |
| `app/services/package_matcher.js` | Zafiyet eşleme motoru, Semver çözümleyicisi, öncelik hesaplayıcısı ve LRU bellek önbelleği. |
| `app/middleware/api_auth.js` | Tenant API anahtarı doğrulama, SHA-256 hash kontrolü, IP izin listesi ve kota düşümü. |
| `docs/API_DOCUMENTATION.md` | SecPanel REST & MCP API detaylı teknik referansı ve şemaları. |
| `docs/PROJECT_DOCUMENTATION.md` | Bu genel proje ve mimari dokümantasyonu. |

---

## 4. MCP Protokol Detayları ve Standartları

SecPanel MCP sunucusu **Model Context Protocol (spec 2024-11-05)** ile %100 uyumludur.

### 🛠️ 1. Araçlar (Tools)
- `scan_dependencies`: Projedeki bağımlılıkları otomatik tarar veya modelin hafızasından doğrudan sağlanan paket listesini inceler.
- `audit_project`: Projeye ilk dahil edildiğinde hiçbir konfigürasyon gerektirmeden çalışan tek tık denetim aracı.
- `check_package`: Belirli bir paket ve versiyon için (örn: `axios@0.21.1`) hızlı zafiyet kontrolü yapar.
- `get_cve_remediation`: CVE kodu için Türkçe AI açıklaması, EPSS ve hedef yama sürümünü getirir.
- `get_quota_status`: Günlük paket tarama kotasını ve kullanım yüzdesini sorgular.

### 📝 2. İpuçları (Prompts)
- `auto_security_scan`: Yapay zeka asistanına mevcut repodaki tüm bağımlılıkları derhal taratıp kapsamlı güvenlik karnesi sunmasını emreder.
- `remediation_guide`: Zafiyet tespit edilen paketler için adım adım güncelleme ve refactoring rehberi üretir.

### 📚 3. Kaynaklar (Resources)
- `secpanel://current-project/status`: Çalışma dizinindeki en son güvenlik tarama durumunu dinamik okur.
- `secpanel://quota`: Canlı kota ve kullanım istatistiğini döner.

---

## 5. Güvenlik, Gizlilik ve Sıfır Müdahale Garantisi (%100 Zero Code Touch)

> 🛡️ **Biz Karşı Sunucuyu veya Kodlarınızı ASLA DEĞİŞTİRMİYORUZ:**
> Hosteva SecPanel MCP, istemcinin veya taranan projenin kaynak kodlarına, ortam değişkenlerine, sunucusuna veya veri tabanına **asla müdahale etmez veya değiştirmez**. 
> Çalışma mantığı son derece sadedir:
> 1. Yerel projeden sadece kütüphane adları ve sürümleri (`axios@0.21.1`, `lodash@4.17.15`) çıkarılır.
> 2. Bu liste şifreli HTTPS kanalıyla SecPanel 300.000+ CVE motoruna iletilir.
> 3. SecPanel bulunan açıkları ve doğrudan terminalde kopyalanıp çalıştırılabilecek çözüm komutlarını (`npm install axios@latest`) yapay zeka asistanınıza döner.
> Kodlarınız, iş mantığınız ve sunucunuz %100 yerelde ve güvendedir.

---

## 6. Hızlı Başlangıç: Yapay Zekaya Ne Söylemelisiniz? (İlk Prompt)

MCP entegrasyonu tamamlandıktan sonra Cursor, Antigravity veya Claude sohbetine şu promptu yapıştırmanız yeterlidir:

```text
Hosteva SecPanel'i kullanarak bu projenin tüm bağımlılıklarını ve güvenlik açıklarını tara, kritik CVE zafiyetlerini ve anında uygulayabileceğim çözüm komutlarını listele.
```

### Alternatif Kısa Komutlar:
- **Tam Proje Denetimi:** `"audit_project ile projeyi baştan sona tara."`
- **Paket Kurulumu Öncesi Kontrol:** `"check_package ile lodash@4.17.15 kütüphanesini kontrol et, güvenli mi?"`
- **CVE Onarım Rehberi:** `"get_cve_remediation ile CVE-2024-38856 açığını kapatmak için rehber hazırla."`

