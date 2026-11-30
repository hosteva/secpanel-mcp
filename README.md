# 🛡️ Hosteva SecPanel: 5-in-1 Otonom Güvenlik & MCP Sunucusu

[![Version](https://img.shields.io/badge/version-1.3.0-blue.svg?style=flat-square)](https://github.com/hosteva/secpanel-mcp)
[![MCP Protocol](https://img.shields.io/badge/MCP%20Protocol-2024--11--05-8A2BE2.svg?style=flat-square)](https://modelcontextprotocol.io/)
[![Database](https://img.shields.io/badge/CVE%20Database-410%2C000%2B-orange.svg?style=flat-square)](https://secpanel.hosteva.net)
[![Threat Intel](https://img.shields.io/badge/Intel-CISA%20KEV%20%7C%20EPSS%20v3-red.svg?style=flat-square)](https://secpanel.hosteva.net)
[![Security Guarantee](https://img.shields.io/badge/Security-Zero%20Code%20Modification-success.svg?style=flat-square)](https://secpanel.hosteva.net)
[![License](https://img.shields.io/badge/license-MIT-green.svg?style=flat-square)](LICENSE)

**Hosteva SecPanel Resmi Model Context Protocol (MCP) Sunucusu ve 5'i 1 Arada Otonom Güvenlik Çerçevesi.**  
Cursor, Claude Code, Antigravity IDE, Windsurf ve VS Code gibi yapay zeka kodlama ajanlarını doğrudan Hosteva'nın 410.000+ doğrulanmış CVE zafiyet kütüphanesi, EPSS sömürü olasılığı tahminleri, CISA KEV aktif tehdit kataloğu ve otonom yama motoruyla donatır.

---

## 🏛️ 5'i 1 Arada Otonom Güvenlik Çerçevesi (5-in-1 Architecture)

Hosteva SecPanel, yapay zeka modellerini yüzeysel bir kodlayıcıdan **Kıdemli Uygulama Güvenliği (AppSec) Denetçisine** dönüştüren 5 temel sütuna sahiptir:

1. **6 Aşamalı Otonom Denetim Motoru (`SKILL.md`):** Keşif, güven sınırları, leke analizi (taint tracing), canlı MCP CVE taraması, istismar doğrulama ve sıfır hata yama döngüsü.
2. **Canlı STRIDE Tehdit Modellemesi:** Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service ve Elevation of Privilege tehditlerinin kod düzeyinde analizi.
3. **Defansif Kodlama ve Sıfır Sızıntı Standartları (`.cursorrules` & Rules):** Açık metin token sızıntılarının (Zero Secret Leakage), istemci DOM yetki sızıntılarının (Zero DOM Leakage) ve güvensiz dinamik SQL sorgularının anında engellenmesi.
4. **Kurumsal Uyumluluk Matrisi (OWASP & MITRE ATT&CK):** Tüm bulguların CVSS v3.1, EPSS ve CISA KEV istihbaratıyla doğrulanarak yanlış pozitiflerin (False Positives) elenmesi.
5. **Ajan Savunması (Agent Hardening):** Prompt Injection ve zararlı komut yürütme girişimlerine karşı AI ajanının korunması.

---

## 🔒 %100 Sıfır Kod Değişikliği ve Gizlilik Garantisi

> [!IMPORTANT]
> **🛡️ KODLARINIZA, SUNUCUNUZA VEYA VERİ TABANINIZA ASLA DOKUNULMAZ:**
> Hosteva SecPanel MCP servisi **kesinlikle salt-okunur (read-only)** bir güvenlik istihbarat köprüsüdür.
>
> 1. **Sıfır Kod Müdahalesi:** Proje dosyalarınızda, kaynak kodunuzda veya veritabanınızda onayınız olmadan hiçbir değişiklik yapılmaz.
> 2. **Kaynak Kodu Karşıya Yüklenmez:** Projenizin kaynak kodları veya iş mantığı kesinlikle sunuculara iletilmez. Yalnızca kütüphane adı ve sürüm dizgileri (örneğin `axios@1.0.0` veya `guzzlehttp/guzzle@7.4.0`) şifreli TLS bağlantısıyla sorgulanır.
> 3. **Tamamen Şeffaf ve Açık:** Güvenlik açıkları SecPanel havuzundan çekilir ve yapay zeka asistanınıza uygulanabilir güvenli kod yama diff'leri halinde sunulur.

---

## 💬 İlk Prompt Rehberi (Quick Start Prompts)

MCP sunucusunu IDE'nize bağladıktan sonra, asistanınıza (Cursor Chat, Claude Code, Antigravity vb.) doğrudan şu komutları vererek otonom motoru çalıştırabilirsiniz:

### 1. 6 Aşamalı Tam Güvenlik Denetimi
```text
Hosteva SecPanel 6 aşamalı denetim motorunu çalıştır: Projedeki tüm bağımlılıkları ve kod güvenliğini tara, CISA KEV ve EPSS tehditlerini doğrula ve anında uygulayabileceğim güvenli yama kodlarını sun.
```

### 2. Kütüphane Kurulumu Öncesi Güvenlik Doğrulaması
```text
check_package ile lodash@4.17.15 paketini SecPanel havuzunda doğrula, CVE açığı var mı bildir.
```

### 3. Zafiyet İstismar Doğrulayıcısı (False-Positive Elimination)
```text
verify_vulnerability ile CVE-2024-38856 zafiyetini incele, EPSS sömürü olasılığını ve bu koddaki risk durumunu teyit et.
```

### 4. CVE Özelinde Yama ve Çözüm Rehberi
```text
get_cve_remediation ile CVE-2024-38856 için Hosteva doğrulanmış çözüm adımlarını ve hedef güvenli sürümü getir.
```

---

## 🚀 Hızlı Kurulum (IDE & Ajan Entegrasyonu)

### 1. Cursor IDE (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "hosteva-security": {
      "command": "npx",
      "args": ["-y", "github:hosteva/secpanel-mcp"],
      "env": {
        "SECPANEL_URL": "https://secpanel.hosteva.net",
        "SECPANEL_API_KEY": "sec_live_YOUR_API_KEY_HERE"
      }
    }
  }
}
```

### 2. Claude Code CLI (`~/.claude.json` veya `claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "hosteva-security": {
      "command": "npx",
      "args": ["-y", "github:hosteva/secpanel-mcp"],
      "env": {
        "SECPANEL_URL": "https://secpanel.hosteva.net",
        "SECPANEL_API_KEY": "sec_live_YOUR_API_KEY_HERE"
      }
    }
  }
}
```

### 3. Antigravity IDE (`.agents/mcp_config.json`)
```json
{
  "mcpServers": {
    "hosteva-security": {
      "command": "npx",
      "args": ["-y", "github:hosteva/secpanel-mcp"],
      "env": {
        "SECPANEL_URL": "https://secpanel.hosteva.net",
        "SECPANEL_API_KEY": "sec_live_YOUR_API_KEY_HERE"
      }
    }
  }
}
```

---

## 🛠️ MCP Araçları (Tools) ve Yetenek Listesi

| Araç Adı | Açıklama |
|---|---|
| `scan_dependencies` | Proje lock dosyalarını (npm, composer, pip vb.) otomatik tespit eder ve tüm bağımlılıkları SecPanel zafiyet motoruna gönderir. |
| `audit_project` | Tek tıkla proje güvenlik denetimi yapar, güvenlik skoru (A-F), CISA KEV tehditleri ve hazır yama komutlarını döner. |
| `verify_vulnerability` | **(Yeni)** Zafiyetin kod bağlamında istismar edilebilirliğini (EPSS ve CISA KEV) analiz eder, yanlış pozitifleri eler. |
| `check_package` | Belirli bir paket ve sürüm için anlık CVE ve risk sorgulaması yapar. |
| `get_cve_remediation` | Belirli bir CVE için doğrulanmış Türkçe analiz, güvenli hedef sürüm ve çözüm adımlarını üretir. |
| `get_quota_status` | Kalan günlük tarama kotasını ve dakikalık istek limitlerini sorgular. |

---

## 💻 Bağımsız Terminal CLI Tarayıcısı (Standalone CLI)

SecPanel'i herhangi bir yapay zeka aracı olmadan doğrudan CI/CD pipeline'larınızda veya terminalinizde bağımsız bir CLI güvenlik tarayıcısı olarak çalıştırabilirsiniz:

```bash
# Bulunduğunuz dizindeki projeyi anında tara
npx github:hosteva/secpanel-mcp --scan
```

---

## 📄 Lisans ve Katkı
Bu yazılım **MIT Lisansı** ile sunulmaktadır.  
Geliştirici ve Güvenlik Portalı: [https://secpanel.hosteva.net](https://secpanel.hosteva.net)
