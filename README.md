# External AI Handoff - Antigravity Skill

[![Antigravity Skill](https://img.shields.io/badge/Antigravity-Skill-blue.svg)](https://github.com/code-ex/external-ai-handoff)

Geliştirme yaparken karşılaşılan yüksek karmaşıklıktaki mimari kararları, zorlu algoritmaları veya derin muhakeme (reasoning) gerektiren bug'ları daha güçlü bir dış yapay zeka modeline eksiksiz bağlamla aktarmak ve gelen çözümü projeye güvenle entegre etmek için tasarlanmış bir **Antigravity Agent Skill**'idir.

---

## 🎯 Nasıl Çalışır?

1. **Outbound Handoff (Giden Paket):** Asistana *"Bunu diğer yapay zekaya soracağım, handoff promptu hazırla"* dediğinizde; projenin teknoloji yığınını, ilgili kod parçalarını, başarısız denemeleri ve kısıtları dış modelin tek seferde anlayacağı bağımsız (self-contained) bir Markdown bloğu haline getirir.
2. **Inbound Integration (Gelen Çözüm):** Güçlü modelden aldığınız yanıtı sohbete geri yapıştırdığınızda; asistan çözümü yerel kod tabanıyla (importlar, tip imzaları, yan etkiler) karşılaştırır, uyarlar ve dosyalara uygular.

---

## 💻 Kurulum

### Yöntem 1: Global Kurulum (Tüm Projeler İçin - Önerilen)

Tüm Antigravity çalışma alanlarınızda aktif olması için global yetenek dizinine klonlayın:

```bash
# Windows (PowerShell)
git clone https://github.com/code-ex/external-ai-handoff.git "$env:USERPROFILE\.gemini\config\skills\external-ai-handoff"

# Linux / macOS
git clone https://github.com/code-ex/external-ai-handoff.git ~/.gemini/config/skills/external-ai-handoff
```

### Yöntem 2: Çalışma Alanı (Workspace) Kurulumu

Yalnızca tek bir projede geçerli olmasını isterseniz:

```bash
mkdir -p .agents/skills
git clone https://github.com/code-ex/external-ai-handoff.git .agents/skills/external-ai-handoff
```

---

## 💡 Kullanım Örnekleri

**Prompt oluşturmak için:**
> "Bu modüldeki eşzamanlılık (concurrency) sorununu çözemedik. Güçlü modele göndereceğim, bana bir handoff promptu hazırla."

**Cevabı entegre etmek için:**
> "Diğer modelden şu yanıtı aldım, kontrol edip projeye uygular mısın: [Yanıtı Yapıştır]"

---

## 🔗 Antigravity Mühendislik Ekosistemi (Birlikte Daha İyi Çalışır)

Bu repo tek başına kullanılabildiği gibi, aşağıdaki tamamlayıcı Antigravity skill repolarıyla **doğrudan bağlantı noktalarına** sahiptir ve birlikte kurulduğunda çok daha yüksek kaliteli bağlam paketleri ve güvenli kod entegrasyonu sağlar:

```mermaid
flowchart LR
    A["1. Oturum Başlangıcı\nproject-version-tracker\n(.agents/VERSION_LOG.md)"] --> B["2. Keşif & Mimari Karar\nrepo-discovery\n(SYSTEM_MAP.md + 4 Başlık)"]
    B -- "Derin darboğaz / kritik karar" --> C["3. Dış Model Desteği\nexternal-ai-handoff\n(Self-Contained Paket & Entegrasyon)"]
    C --> B
    B --> D["4. Kodlama & Senkronizasyon\nSYSTEM_MAP.md + VERSION_LOG.md"]
```

| Repo | Rolü | `external-ai-handoff` ile Bağlantı Noktası |
| :--- | :--- | :--- |
| **[external-ai-handoff](https://github.com/code-ex/external-ai-handoff)** *(Bu Repo)* | Karmaşık mimari/algoritmik problemler için bağımsız (self-contained) prompt paketi üretme ve dış çözümü projeye entegre etme | Derin muhakeme gereken kritik engellerde dış modelle köprü kurar. |
| **[repo-discovery](https://github.com/code-ex/repo-discovery)** | Kod öncesi keşif (Pre-Flight Check), Anti-Reinvention, 4 maddelik Mimari Muhakeme ve yaşayan `SYSTEM_MAP.md` haritası | Giden handoff paketine `SYSTEM_MAP.md` mimari katmanlarını ve mevcut modül sözleşmelerini besler; dış modelden dönen çözümün mevcut yapıları ezmeden (Anti-Reinvention) entegre edilmesini güvence altına alır. |
| **[project-version-tracker](https://github.com/code-ex/project-version-tracker)** | Semantik versiyonlama (`vX.Y.Z`), `.agents/VERSION_LOG.md` kalıcı AI hafızası ve `Caution-While-Approaching` regresyon kalkanı | Giden prompta `.agents/VERSION_LOG.md` içindeki regresyon kalkanı ve başarısız geçmiş denemeleri ekler; gelen çözüm uygulandıktan sonra otomatik SemVer kaydıyla kalıcı hafızaya işler. |
