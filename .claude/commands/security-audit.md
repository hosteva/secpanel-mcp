---
description: "Hosteva SecPanel multi-phase autonomous security audit command for codebases, PRs, and dependencies with zero-hallucination verification"
---

# 🛡️ Hosteva SecPanel: Otonom Güvenlik İnceleme Komutu

Bu komut, kod tabanını Hosteva SecPanel MCP istihbarat motoruyla bağlayarak uçtan uca çok aşamalı ve **sıfır halüsinasyon garantili** bir güvenlik denetimi gerçekleştirir.

## 🧠 Sıfır Halüsinasyon İlkesi:
- Asla SecPanel MCP çıktısında yer almayan hayali bir CVE kodu uydurma.
- Yalnızca `audit_project`, `scan_dependencies` veya `check_package` tarafından resmi olarak dönen kanıtları baz al.
- Hedef yama sürümünü daima `get_cve_remediation` çıktısındaki doğrulanmış `safe_versions` değerinden seç.

## Denetim Aşamaları:

1. **Bağımlılık Taraması (Hosteva MCP):**
   - Projedeki `package-lock.json`, `composer.lock`, `requirements.txt` vb. kilitli bağımlılıkları `hosteva-security:audit_project` veya `scan_dependencies` ile tara.
   - 410.000+ CVE havuzu, CISA KEV ve EPSS tehdit skorlarını çek.

2. **Girdi ve Yetki Güvenliği Analizi:**
   - Git diff veya hedef dosyalardaki tüm kullanıcı girdilerini (Taint Analysis) izle.
   - SQL Enjeksiyonu, IDOR (Nesne Düzeyinde Yetkisiz Erişim), XSS, Komut Enjeksiyonu ve CSRF açıklarını araştır.
   - Açık metin token veya şifre sızıntılarını (Zero Secret Leakage) tara.

3. **İstismar Doğrulama (False-Positive Elemesi):**
   - Tespit edilen şüpheli kodları `hosteva-security:verify_vulnerability` ile analiz et.
   - Gerçekten tetiklenebilir olmayan ölü kodları rapordan temizle.

4. **Kusursuz Yama Üretimi:**
   - `hosteva-security:get_cve_remediation` ile doğrulanmış yama rehberini çek.
   - Kodu doğrudan onaracak drop-in replacement diff üret ve sözdizimi doğrulaması yap.
