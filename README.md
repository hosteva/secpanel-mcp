# 🛡️ Hosteva SecPanel MCP Server (`@hosteva/secpanel-mcp`)

[![npm version](https://img.shields.io/badge/version-1.2.0-blue.svg?style=flat-square)](https://github.com/hosteva/secpanel-mcp)
[![MCP Protocol](https://img.shields.io/badge/MCP%20Protocol-2024--11--05-8A2BE2.svg?style=flat-square)](https://modelcontextprotocol.io/)
[![Database](https://img.shields.io/badge/CVE%20Database-300%2C000%2B-orange.svg?style=flat-square)](https://secpanel.hosteva.net)
[![Threat Intel](https://img.shields.io/badge/Intel-CISA%20KEV%20%7C%20EPSS%20v3-red.svg?style=flat-square)](https://secpanel.hosteva.net)
[![Security Guarantee](https://img.shields.io/badge/Security-Zero%20Code%20Modification-success.svg?style=flat-square)](https://secpanel.hosteva.net)
[![License](https://img.shields.io/badge/license-MIT-green.svg?style=flat-square)](LICENSE)

Official **Model Context Protocol (MCP)** server for **Hosteva SecPanel**. Seamlessly connects Cursor, Claude, Antigravity IDE, Windsurf, and VS Code with Hosteva's real-time 300,000+ vulnerability intelligence database, EPSS exploit predictions, CISA KEV active exploitation catalog, and instant AI remediation engine.

---

## 🔒 %100 Sıfır Kod Değişikliği ve Gizlilik Garantisi (Zero Code Modification Guarantee)

> [!IMPORTANT]
> **🛡️ KODLARINIZA, SUNUCUNUZA VEYA VERİ TABANINIZA ASLA DOKUNULMAZ:**
> Hosteva SecPanel MCP servisi **kesinlikle salt-okunur (read-only)** bir güvenlik istihbarat köprüsüdür.
>
> 1. **Sıfır Kod Müdahalesi:** Proje dosyalarınızda, kaynak kodunuzda veya veritabanınızda hiçbir değişiklik yapılmaz ve sunucunuza müdahale edilmez.
> 2. **Kaynak Kodu Karşıya Yüklenmez:** Projenizin kaynak kodları veya iş mantığı kesinlikle sunuculara iletilmez. Yalnızca kütüphane adı ve sürüm dizgileri (örneğin `axios@1.0.0` veya `guzzlehttp/guzzle@7.4.0`) şifreli TLS bağlantısıyla sorgulanır.
> 3. **Tamamen Şeffaf ve Açık:** Güvenlik açıkları SecPanel havuzundan çekilir ve yapay zeka asistanınıza uygulanabilir güvenli terminal komutları halinde sunulur.

---

## 💬 İlk Prompt Rehberi (Quick Start Prompt)

MCP sunucusunu IDE'nize ekledikten sonra, asistanınıza (Cursor Chat, Claude, Antigravity vb.) doğrudan şu promptu yapıştırarak tek tıkla projenizi taratabilirsiniz:

```text
Hosteva SecPanel'i kullanarak bu projenin tüm bağımlılıklarını ve güvenlik açıklarını tara, kritik CVE zafiyetlerini ve anında uygulayabileceğim çözüm komutlarını listele.
```

### Alternatif Kısayol Komutları:
* **Tek Tıkla Tam Proje Denetimi:** `"audit_project ile tüm projeyi otomatik tara ve güvenlik skorunu çıkar."`
* **Kurulum Öncesi Paket Güvenlik Kontrolü:** `"check_package ile lodash@4.17.15 güvenli mi kontrol et."`
* **CVE Özelinde Çözüm ve Yama Rehberi:** `"get_cve_remediation ile CVE-2024-38856 için çözüm adımlarını göster."`
* **Canlı Kota ve Limit Sorgusu:** `"get_quota_status ile kalan paket tarama kotamı sorgula."`

---

## 🚀 Hızlı Kurulum (IDE Yapılandırması)

### 1. Cursor IDE (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "hosteva-security": {
      "command": "npx",
      "args": ["-y", "@hosteva/secpanel-mcp"],
      "env": {
        "SECPANEL_URL": "https://secpanel.hosteva.net",
        "SECPANEL_API_KEY": "YOUR_API_KEY_HERE"
      }
    }
  }
}
```

### 2. Antigravity IDE (`.agents/mcp_config.json`)
```json
{
  "mcpServers": {
    "hosteva-security": {
      "command": "node",
      "args": ["mcp/index.js"],
      "env": {
        "SECPANEL_URL": "https://secpanel.hosteva.net",
        "SECPANEL_API_KEY": "YOUR_API_KEY_HERE"
      }
    }
  }
}
```

### 3. Claude Desktop (`claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "hosteva-security": {
      "command": "npx",
      "args": ["-y", "@hosteva/secpanel-mcp"],
      "env": {
        "SECPANEL_URL": "https://secpanel.hosteva.net",
        "SECPANEL_API_KEY": "YOUR_API_KEY_HERE"
      }
    }
  }
}
```

---

## 💻 Bağımsız Terminal CLI Tarayıcısı (Standalone CLI Scanner)

SecPanel'i herhangi bir yapay zeka aracı olmadan doğrudan terminalinizde veya CI/CD süreçlerinizde bağımsız bir CLI güvenlik aracı olarak çalıştırabilirsiniz:

```bash
# Bulunduğunuz dizindeki tüm projeyi anında tara
npx @hosteva/secpanel-mcp --scan

# Veya yerel kurulum üzerinden
node mcp/index.js --scan
```

### CI/CD Pipeline Entegrasyonu (Build Koruma)
Kritik bir güvenlik açığı tespit edildiğinde CLI `exit 1` kodu döner. Bu sayede güvenli olmayan paket içeren kodların canlıya çıkması GitHub Actions veya GitLab CI üzerinde engellenir:

```bash
npx @hosteva/secpanel-mcp --scan || exit 1
```

---

## 🏗️ Güvenli Mimari Akışı (Architecture)

```mermaid
graph LR
    subgraph Local["Yerel Çalışma Ortamı (Geliştirici)"]
        Proj["Proje Dosyaları (package.json, lockfile)"]
        MCP["Hosteva SecPanel MCP (Yerel Node.js)"]
        AI["Yapay Zeka Ajanı (Cursor / Claude / Antigravity)"]
    end
    
    subgraph Cloud["Hosteva Güvenlik Bulutu (HTTPS/TLS)"]
        API["SecPanel MCP API Ağ Geçidi"]
        DB[("300K+ Zafiyet & CVE Veritabanı")]
        Intel["CISA KEV + EPSS v3 İstihbarat Motoru"]
    end

    Proj -->|"Salt-Okunur Paket Listesi"| MCP
    MCP -->|"TLS Üzerinden Sadece Paket Adı & Sürüm"| API
    API --> DB & Intel
    Intel -->|"Skor, Çözüm Komutu & CVE Detayı"| MCP
    MCP -->|"Zenginleştirilmiş JSON & Güvenlik Garantisi"| AI
```

---

## 🛠️ MCP Araçları (Tools)

| Araç Adı | Açıklama | Otomatik Algılama |
| :--- | :--- | :---: |
| `audit_project` | Parametresiz çağrıldığında tüm alt klasörleri (`app/`, `backend/`, `src/`) ve lockfile dosyalarını otomatik tespit eder, projenin güvenlik notunu (A+ ... F) çıkarır. | ✅ |
| `scan_dependencies` | Belirtilen veya otomatik tespit edilen paket listesini 300K+ CVE havuzunda tarar, çözüm komutlarını üretir. | ✅ |
| `check_package` | `name` ve `version` parametreleriyle tek bir paketi kurulum öncesinde denetler. Kalan kotayı döner. | ❌ |
| `get_cve_remediation` | Belirli bir CVE için doğrulanmış Türkçe onarım rehberini, geçici çözümleri (workaround) ve yama bilgilerini getirir. | ❌ |
| `get_quota_status` | Hesabınızın günlük tarama kotasını, kullanılan ve kalan limitleri canlı sorgular. | ❌ |

---

## 📦 Desteklenen Paket Yöneticileri ve Manifestler

SecPanel MCP, aşağıdaki manifest ve kilit dosyalarını hem kök dizinde hem de alt modüllerde (`app/`, `backend/`, `server/`, `client/`, `web/`) otomatik olarak tanır:

* **Node.js:** `package.json`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`
* **PHP:** `composer.json`, `composer.lock`
* **Python:** `requirements.txt`, `Pipfile.lock`, `poetry.lock`
* **Go:** `go.mod`, `go.sum`
* **Rust:** `Cargo.lock`
* **Ruby:** `Gemfile.lock`

---

## 📊 Örnek Yanıt Formatı (Enriched JSON Output)

MCP aracı çalıştığında asistanınıza dönecek JSON verisi en üstte rehberlik ve güven notları ile birlikte zenginleştirilmiş metrikler içerir:

```json
{
  "_security_guarantee": "Hosteva SecPanel MCP is strictly a read-only security intelligence engine. We NEVER modify, write, or access your source code, database, or server configurations. Only library names and version strings are queried over TLS to deliver instant remediation commands.",
  "_first_prompt": "Hosteva SecPanel'i kullanarak bu projenin tum bagimliliklarini ve guvenlik aciklarini tara, kritik CVE zafiyetlerini ve aninda uygulayabilecegim cozum komutlarini listele.",
  "security_score": 88,
  "letter_grade": "B+",
  "status": "vulnerabilities_found",
  "summary": {
    "total_packages_checked": 42,
    "vulnerable_packages": 1,
    "total_vulnerabilities": 1,
    "critical": 0,
    "high": 1,
    "cisa_kev_active_exploits": 0
  },
  "instant_fix_commands": [
    "npm install axios@1.7.4 --save"
  ],
  "cisa_kev_alerts": [],
  "remediation_roadmap": [
    {
      "priority": 1,
      "priority_score": 78,
      "package": "axios@0.21.1",
      "ecosystem": "npm",
      "fix_command": "npm install axios@1.7.4 --save",
      "cve_id": "CVE-2023-45857",
      "severity": "HIGH",
      "cvss": 7.5,
      "epss_percentile": "82.4%"
    }
  ],
  "quota_info": {
    "daily_quota": 500,
    "today_scanned": 42,
    "remaining_quota": 458
  }
}
```

---

## 📚 Dokümantasyon

* [Teknik REST & MCP API Referansı](docs/API_DOCUMENTATION.md)
* [SecPanel Mimari Dokümantasyonu](docs/PROJECT_DOCUMENTATION.md)
* [Hosteva SecPanel Portalı](https://secpanel.hosteva.net)

---

## 📄 Lisans

MIT © [Hosteva Cloud & Security Solutions](https://www.hosteva.com)
