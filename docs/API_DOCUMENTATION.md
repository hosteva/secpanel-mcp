# Hosteva SecPanel MCP & REST API Teknik Referansı (v1.2.0)

Hosteva SecPanel API'si, yazılım projelerindeki bağımlılıkları zafiyetler (CVE), sömürülebilirlik ihtimalleri (EPSS), CISA KEV kayıtları ve Türkçe AI onarım rehberliği için sorgulayan RESTful ve Model Context Protocol (MCP) uyumlu bir servistir.

---

## 1. Temel Bilgiler ve Ağ Geçidi

- **Temel URL:** `https://secpanel.hosteva.net/api/v1/mcp`
- **Protokol:** HTTPS (TLS 1.3)
- **Veri Formatı:** JSON (`application/json; charset=utf-8`)
- **OpenAPI Şeması:** `https://secpanel.hosteva.net/api/v1/mcp/openapi.json`
- **Karakter Seti:** UTF-8

---

## 2. Kimlik Doğrulama (Authentication)

Korumalı tüm uç noktalar için geçerli bir SecPanel API anahtarı gereklidir. API anahtarı `Authorization: Bearer <key>` veya `X-API-KEY: <key>` başlığı ile iletilmelidir.

```http
Authorization: Bearer sec_live_YOUR_API_KEY_HERE
```

### Hata Kodları (Kimlik Doğrulama):
| HTTP Kodu | Hata Kodu | Açıklama |
| :--- | :--- | :--- |
| `401 Unauthorized` | `AUTH_KEY_REQUIRED` | İstekte API anahtarı sağlanmadı. |
| `401 Unauthorized` | `AUTH_KEY_INVALID` | Sağlanan API anahtarı geçersiz veya veri tabanında bulunamadı. |
| `403 Forbidden` | `AUTH_KEY_DISABLED` | API anahtarı yönetici tarafından pasifleştirilmiş. |
| `403 Forbidden` | `ACCOUNT_SUSPENDED` | Müşteri hesabı askıya alınmış veya faturası ödenmemiş. |
| `403 Forbidden` | `IP_NOT_ALLOWED` | Anahtar için tanımlı IP kısıtlamasına takıldı. |

---

## 3. Uç Noktalar (Endpoints)

### 3.1. Servis Sağlık Durumu (Health Check)
Servisin ve API ağ geçidinin ayakta olup olmadığını kontrol eder. Kimlik doğrulama gerektirmez.

- **Yöntem:** `GET /health`
- **Kimlik Doğrulama:** Yok (Genel erişim)

#### Örnek İstek:
```bash
curl -X GET https://secpanel.hosteva.net/api/v1/mcp/health
```

#### Örnek Yanıt (`200 OK`):
```json
{
  "status": "healthy",
  "service": "Hosteva SecPanel MCP API",
  "version": "1.2.0",
  "timestamp": "2026-10-22T17:00:00.000Z"
}
```

---

### 3.2. API Anahtarı ve Hesap Doğrulama (Verify)
API anahtarının geçerliliğini, tenant (müşteri) bilgilerini, plan tipini ve anlık kalan tarama kotasını doğrular.

- **Yöntem:** `GET /verify`
- **Kimlik Doğrulama:** Gerekli (`Bearer <token>`)

#### Örnek İstek:
```bash
curl -X GET https://secpanel.hosteva.net/api/v1/mcp/verify \
  -H "Authorization: Bearer sec_live_YOUR_API_KEY"
```

#### Örnek Yanıt (`200 OK`):
```json
{
  "success": true,
  "tenant": {
    "id": 1,
    "company_name": "Hosteva Demo Enterprise",
    "email": "destek@hosteva.com",
    "plan": "enterprise"
  },
  "quota": {
    "daily_package_quota": 100000,
    "packages_scanned_today": 12,
    "remaining_quota": 99988,
    "rate_limit_per_min": 1200
  },
  "api_key": {
    "name": "Ornek Anahtar",
    "prefix": "sec_live_a1b2"
  }
}
```

---

### 3.3. Canlı Kota ve Günlük Kullanım (Quota)
Günlük taranan paket sayısını, kalan kotayı, istek sayısını, tespit edilen kritik açık sayısını ve kullanım yüzdesini döner.

- **Yöntem:** `GET /quota`
- **Kimlik Doğrulama:** Gerekli (`Bearer <token>`)

#### Örnek İstek:
```bash
curl -X GET https://secpanel.hosteva.net/api/v1/mcp/quota \
  -H "Authorization: Bearer sec_live_YOUR_API_KEY"
```

#### Örnek Yanıt (`200 OK`):
```json
{
  "success": true,
  "tenant": {
    "id": 1,
    "company_name": "Hosteva Demo Enterprise",
    "email": "destek@hosteva.com",
    "plan": "enterprise"
  },
  "quota": {
    "daily_package_quota": 100000,
    "packages_scanned_today": 12,
    "remaining_quota": 99988,
    "usage_percent": "0%",
    "rate_limit_per_min": 1200,
    "resets_at": "00:00 UTC"
  },
  "usage_today": {
    "requests": 5,
    "packages_scanned": 12,
    "vulns_detected": 4,
    "critical_vulns": 1
  }
}
```

---

### 3.4. Toplu Bağımlılık Taraması (Scan Dependencies)
Bir projeye ait bağımlılık listesini tarar. Zafiyetleri, CVSS skorlarını, CISA KEV istismar alarmlarını, risk seviyelerini, hazır çözüm komutlarını ve genel güvenlik notunu döner.

- **Yöntem:** `POST /scan`
- **Kimlik Doğrulama:** Gerekli (`Bearer <token>`)
- **İstek Sınırı:** Tek istekte en fazla 500 paket.

#### İstek Gövdesi (Request Body):
```json
{
  "project_name": "ecommerce-frontend",
  "packages": [
    { "name": "axios", "version": "0.21.1", "ecosystem": "npm" },
    { "name": "lodash", "version": "4.17.15", "ecosystem": "npm" },
    { "name": "express", "version": "4.21.2", "ecosystem": "npm" }
  ]
}
```

#### Örnek Yanıt (`200 OK`):
```json
{
  "success": true,
  "project_name": "ecommerce-frontend",
  "timestamp": "2026-10-22T17:05:00.000Z",
  "quota": {
    "daily_package_quota": 100000,
    "packages_scanned_today": 15,
    "remaining_quota": 99985,
    "packages_in_this_scan": 3,
    "rate_limit_per_min": 1200,
    "plan": "enterprise",
    "resets_at": "00:00 UTC"
  },
  "summary": {
    "scanned_packages": 3,
    "vulnerable_packages": 2,
    "total_vulnerabilities": 5,
    "critical_vulnerabilities": 0,
    "high_vulnerabilities": 4,
    "medium_vulnerabilities": 1,
    "low_vulnerabilities": 0,
    "cisa_kev_count": 0,
    "exploitable_vulns_count": 1,
    "security_score": 78,
    "security_grade": "B",
    "quick_fix_commands": [
      "npm install axios@^1.7.4",
      "npm install lodash@^4.17.21"
    ],
    "compliance": {
      "cisa_kev_clean": true,
      "owasp_a06_status": "ACTION_REQUIRED"
    }
  },
  "scan_metadata": {
    "engine": "Hosteva SecPanel Core v1.2",
    "database": "300,000+ live CVE signatures",
    "scanned_at": "2026-10-22T17:05:00.000Z"
  },
  "packages": [
    {
      "name": "lodash",
      "version": "4.17.15",
      "ecosystem": "npm",
      "vulnerable": true,
      "vulnerabilities": [
        {
          "id": 241053,
          "cve_id": "CVE-2021-23337",
          "title": "Lodash versions prior to 4.17.21 are vulnerable to Command Injection via the template function.",
          "description_tr": "Lodash 4.17.21 öncesi sürümlerde template fonksiyonu üzerinden komut enjeksiyonu açığı bulunmaktadır.",
          "severity": "high",
          "risk_level": "HIGH",
          "priority_score": 68,
          "cvss_score": 7.2,
          "cvss_vector": "CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H",
          "epss_score": 0.21333,
          "epss_percentile": 0.97595,
          "cisa_kev": false,
          "exploit_available": false,
          "published_date": "2021-02-15T10:15:12.000Z",
          "source": "nvd",
          "affected_versions": "< 4.17.21",
          "fixed_version": "4.17.21",
          "patched_version": "4.17.21",
          "remediation": {
            "action": "v4.17.21 veya daha güncel bir sürüme yükseltin.",
            "fix_command": "npm install lodash@^4.17.21",
            "threat_intel": "📊 EPSS İstismar Olasılığı: %21.3 seviyesindedir (Dünya genelinde ilk %2'lik dilim).",
            "recommendation_tr": "Lodash paketini en az 4.17.21 sürümüne güncelleyin."
          }
        }
      ]
    }
  ]
}
```

---

### 3.5. Tekil Paket Zafiyet Kontrolü (Check Package)
Geliştirici veya ajan yeni bir kütüphane kurmadan önce tekil paketi ve hedef sürümünü anlık sorgulayabilir.

- **Yöntem:** `POST /check-package`
- **Kimlik Doğrulama:** Gerekli (`Bearer <token>`)

#### İstek Gövdesi:
```json
{
  "name": "guzzlehttp/guzzle",
  "version": "7.4.0",
  "ecosystem": "composer"
}
```

#### Örnek Yanıt:
```json
{
  "success": true,
  "timestamp": "2026-10-22T17:10:00.000Z",
  "quota": {
    "daily_package_quota": 100000,
    "packages_scanned_today": 16,
    "remaining_quota": 99984,
    "rate_limit_per_min": 1200,
    "plan": "enterprise",
    "resets_at": "00:00 UTC"
  },
  "name": "guzzlehttp/guzzle",
  "version": "7.4.0",
  "ecosystem": "composer",
  "vulnerable": false,
  "vulnerabilities": []
}
```

---

### 3.6. CVE Zafiyet Detayı ve Onarım Bilgisi (CVE Detail)
Belirli bir CVE koduna ait CVSS skoru, EPSS yüzdesi, CISA KEV istismar durumu, Türkçe açıklama ve AI onarım rehberini döner.

- **Yöntem:** `GET /cve/{cveId}`
- **Kimlik Doğrulama:** Gerekli (`Bearer <token>`)

#### Örnek İstek:
```bash
curl -X GET https://secpanel.hosteva.net/api/v1/mcp/cve/CVE-2024-38856 \
  -H "Authorization: Bearer sec_live_YOUR_API_KEY"
```

#### Örnek Yanıt:
```json
{
  "success": true,
  "data": {
    "cve_id": "CVE-2024-38856",
    "title": "Apache OFBiz RCE Vulnerability in ProgramExport",
    "description": "Unauthenticated Remote Code Execution in Apache OFBiz...",
    "description_tr": "Apache OFBiz üzerinde kimlik doğrulama gerektirmeksizin uzaktan kod çalıştırma zafiyeti.",
    "severity": "critical",
    "risk_level": "CRITICAL_URGENT",
    "priority_score": 95,
    "cvss_score": 9.8,
    "cvss_vector": "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H",
    "epss_score": 0.892,
    "epss_percentile": 0.998,
    "cisa_kev": true,
    "exploit_available": true,
    "patch_available": true,
    "published_date": "2024-08-05T12:00:00.000Z",
    "source": "nvd",
    "remediation": {
      "action": "Güvenlik yamasını veya en güncel stabil versiyonu yükleyin.",
      "threat_intel": "🚨 AKTİF İSTİSMAR: Bu zafiyet CISA KEV kataloğunda listelenmiştir ve canlı saldırılarda aktif olarak sömürülmektedir!",
      "recommendation_tr": "Apache OFBiz sürümünü derhal 18.12.15 veya üzerine yükseltin."
    }
  }
}
```
