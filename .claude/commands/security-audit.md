---
description: "Hosteva SecPanel multi-phase autonomous security audit command for codebases, PRs, and dependencies"
---

# 🛡️ Hosteva SecPanel: Otonom Güvenlik İnceleme Komutu

Bu komut, kod tabanını Hosteva SecPanel MCP istihbarat motoruyla bağlayarak uçtan uca çok aşamalı bir güvenlik denetimi gerçekleştirir.

## Denetim Aşamaları:

1. **Bağımlılık Taraması (Hosteva MCP):**
   - Projedeki `package.json`, `composer.json`, `requirements.txt` vb. bağımlılıkları `hosteva-security:audit_project` veya `scan_dependencies` ile tara.
   - 410.000+ CVE havuzu, CISA KEV ve EPSS tehdit skorlarını çek.

2. **Girdi ve Yetki Güvenliği Analizi:**
   - Git diff veya hedef dosyalardaki tüm kullanıcı girdilerini (Taint Analysis) izle.
   - SQL Enjeksiyonu, IDOR (Nesne Düzeyinde Yetkisiz Erişim), XSS, Komut Enjeksiyonu ve CSRF açıklarını araştır.
   - Açık metin token veya şifre sızıntılarını (Zero Secret Leakage) tara.

3. **İstismar Doğrulama:**
   - Tespit edilen şüpheli kodları `hosteva-security:verify_vulnerability` ile analiz et.
   - Gerçekten tetiklenebilir olmayan yanlış pozitifleri rapordan temizle.

4. **Kusursuz Yama Üretimi:**
   - `hosteva-security:get_cve_remediation` ile doğrulanmış yama rehberini çek.
   - Kodu doğrudan onaracak drop-in replacement diff üret ve sözdizimi doğrulaması yap.
