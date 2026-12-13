# 🧭 Kariyer Atlası

**Meslekleri test ederek değil, deneyimleyerek keşfet.**

Kariyer Atlası, lise ve üniversite öğrencilerinin meslekleri tanıması için hazırlanmış etkileşimli bir web uygulamasıdır. Kullanıcı 10 kariyer şehrini izometrik bir haritada gezer, 150 mesleği inceler, ilgi alanlarına göre öneriler alır, meslekleri grafiklerle karşılaştırır ve her meslek için kısa bir görev simülasyonu çözer.

Uygulama **tek bir HTML dosyasından** oluşur. Kurulum, derleme, sunucu veya API anahtarı gerektirmez.

> Kariyer Atlası bir keşif rehberidir. Bilimsel bir psikometrik test, yeterlilik ölçümü veya iş garantisi değildir.

---

## ✨ Özellikler

| Modül | Açıklama |
| --- | --- |
| **🗺️ Kariyer Şehirleri** | 10 tematik şehir, her birinde 15 meslek binası. İzometrik SVG harita; sürükleyerek kaydırma, tekerlekle yakınlaştırma ve dokunmatik destek. |
| **💼 150 Meslek** | Her meslek için kısa tanım, eğitim yolu, temel beceriler, 5 boyutlu çalışma profili ve gelecek görünümü. 13 ana dal ve alt dallara göre gruplanır. |
| **🎯 İlgi Alanı Analizi** | 24 ilgi etiketi (ilgi duyuyorum / kaçınırım / seçmedim), çalışma tercihi kaydırıcıları ve Türkçe serbest metin analizi ("ama, ancak, fakat" gibi bağlaçları ve olumsuz ifadeleri ayırt eder). |
| **🧩 16 Soruluk Kişisel Analiz** | Çalışma tarzını ölçen kısa test. Cevaplar öneri motoruna yansır. |
| **⭐ Kişisel Öneriler** | İlgi alanı, test cevapları, çalışma tercihleri ve akademik eğilimden hesaplanan "Keşif Uyumu" puanı ve gerekçesi. Ana dal, şehir, ilgi alanı, gelecek görünümü ve sağlık filtreleri. |
| **⚡ Görev Simülasyonları** | 150 mesleğin hepsi için tek aşamalı mesleki görev. Cevap tarayıcıda, yerel olarak değerlendirilir. Öncesi ve sonrası "bu mesleği ne kadar istiyorum?" puanlaması da yapılır. |
| **⚖️ Karşılaştırma** | En fazla 3 meslek yan yana: uyum halkaları, üst üste çizilen radar grafiği (kullanıcının kendi tercihleriyle birlikte), boyut boyut çubuklar, ilgi alanı haritası ve otomatik "Öne çıkanlar" özeti. |
| **🔭 Kariyer Geleceği** | Her meslek için gelecek görünümü sınıfı ve TÜİK, İŞKUR, YÖK Atlas, MYK, WEF, O*NET gibi resmî kaynaklara bağlantılar. |
| **🩺 Sağlık Bilgilendirmesi** | 10 fiziksel/kronik sağlık kategorisi için bilgilendirici uyarılar (K: resmî şart, D: dikkat). |
| **📊 Profil ve Rapor** | Radar grafiği, şehir bazlı keşif ilerlemesi, simülasyon arşivi ve favoriler. |
| **🌙 Açık / Koyu Tema** | Mikro animasyonlar, klavye odak halkaları ve "hareketi azalt" tercihine saygı. |

### Etik ilkeler

- Ruhsal sağlık bilgisi **hiçbir zaman** eleme kriteri olarak kullanılmaz ve sorulmaz.
- Sağlık uyarıları bilgilendirme amaçlıdır, resmî bir eleme kararı değildir.
- Doğrulanmamış maaş veya istihdam yüzdesi gösterilmez; bunun yerine resmî kaynaklara yönlendirilir.
- Kullanıcı verisi yalnızca kendi tarayıcısında (`localStorage`) saklanır. Hiçbir sunucuya gönderilmez.

---

## 🚀 Çalıştırma

En kolay yol, `kariyer_atlasi.html` dosyasını çift tıklayıp tarayıcıda açmaktır.

Yerel bir sunucu ile çalıştırmak için:

```bash
# Python
python -m http.server 8080

# veya Node.js
npx serve .
```

Ardından tarayıcıda `http://localhost:8080` adresini aç. `index.html` seni uygulamaya otomatik olarak yönlendirir.

> İlk açılışta internet bağlantısı gerekir: Tailwind CSS ve Inter yazı tipi CDN üzerinden yüklenir.

### GitHub Pages ile yayınlama

1. Depoyu GitHub'a gönder.
2. **Settings → Pages → Build and deployment** bölümünde kaynak olarak `main` dalını ve `/ (root)` klasörünü seç.
3. Uygulama `https://<kullanıcı-adın>.github.io/<depo-adı>/` adresinde yayına girer.

---

## 🛠️ Teknoloji

- **HTML5 + Vanilla JavaScript (ES6+)**: Çerçeve veya derleme adımı yok.
- **Tailwind CSS (CDN)**: `darkMode: 'class'` ile açık/koyu tema.
- **Inline SVG**: İzometrik harita, radar grafikleri, uyum halkaları ve simülasyon görselleri elle çizilir; grafik kütüphanesi kullanılmaz.
- **localStorage**: Durum kalıcılığı (`kariyer_atlasi_state_v2` anahtarı).

## 📁 Proje Yapısı

```text
.
├── kariyer_atlasi.html          # Uygulamanın tamamı (HTML + CSS + JS)
├── index.html                   # GitHub Pages / sunucu için yönlendirme sayfası
├── KARIYER_ATLASI_HANDOFF.md    # Teknik mimari, veri sözlüğü ve fonksiyon haritası
├── AGENTS.md                    # Yapay zekâ kod ajanları için proje kuralları (genel standart)
├── CLAUDE.md                    # Aynı kurallar, Claude Code için
└── README.md
```

## 🧱 Mimari Özeti

Uygulamadaki içerik, motor kodundan ayrılmış sabit veri yapılarında tutulur:

| Veri yapısı | İçerik |
| --- | --- |
| `RAW_PROFESSIONS` | 150 mesleğin ham verisi |
| `CITIES` | 10 kariyer şehri |
| `MAIN_BRANCHES` | 13 ana dal ve alt grupları |
| `INTEREST_TAGS` | 24 ilgi etiketi ve Türkçe anahtar kelimeleri |
| `KESFET_PLUS` | 30 disiplinler arası alan |
| `ANALYSIS_QUESTIONS` | 16 soruluk kişisel analiz testi |
| `CUSTOM_SIMULATIONS` | Mesleğe özel görev simülasyonları |
| `HEALTH_CATEGORIES` / `HEALTH_RULES` | Sağlık kategorileri ve meslek kuralları |
| `FUTURE_SOURCES` | Resmî veri kaynakları |

Akış basittir: her kullanıcı etkileşimi `state` nesnesini günceller, ardından `saveState()` ve `renderApp()` çağrılır. `renderApp()` aktif ekranı yeniden çizer.

Ayrıntılı veri sözlüğü ve fonksiyon referansı için [`KARIYER_ATLASI_HANDOFF.md`](KARIYER_ATLASI_HANDOFF.md) dosyasına bak.

## 🤝 Katkı

- **Yeni meslek eklemek:** `RAW_PROFESSIONS` dizisine aynı formatta yeni bir satır ekle. Katalog, harita, arama, karşılaştırma ve simülasyon yeni mesleği otomatik olarak tanır.
- **Özel simülasyon eklemek:** `CUSTOM_SIMULATIONS` nesnesine meslek kimliğiyle (`profId`) yeni bir kayıt ekle.
- Harici API, backend veya ücretli servis eklenmez. Her şey tek HTML dosyasında kalır.
- Durumu değiştiren her işlemden sonra `saveState()` ve `renderApp()` çağrılmalıdır.

---

<sub>Kariyer Atlası bir hackathon projesidir. İçerikteki meslek bilgileri genel rehberlik amaçlıdır; güncel ve resmî bilgi için ilgili kurumların kaynaklarına başvurun.</sub>
