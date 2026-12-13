# 🧭 Kariyer Atlası

**Meslekleri test ederek değil, deneyimleyerek keşfet.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-CDN-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Zero Dependencies](https://img.shields.io/badge/Bağımlılık-Yok-22C55E?style=flat-square)
![Professions](https://img.shields.io/badge/Meslek-150-4F46E5?style=flat-square)

Kariyer Atlası, lise ve üniversite öğrencilerinin meslekleri yakından tanıması için hazırlanmış etkileşimli bir web uygulamasıdır. Kullanıcı 10 kariyer şehrini izometrik bir haritada gezer, 150 mesleği inceler, ilgi alanlarına göre öneriler alır, meslekleri grafiklerle karşılaştırır ve her meslek için kısa bir görev simülasyonu çözer.

Uygulama **tek bir HTML dosyasından** oluşur. Paket kurulumu, derleme, backend sunucusu veya API anahtarı gerektirmez.

> Kariyer Atlası bir keşif rehberidir. Bilimsel bir psikometrik test, yeterlilik ölçümü veya iş garantisi değildir.

---

## 📑 İçindekiler

- [Özellikler](#-özellikler)
- [Etik İlkeler](#etik-ilkeler)
- [Teknoloji Yığını](#️-teknoloji-yığını)
- [Proje Yapısı](#-proje-yapısı)
- [Mimari Özeti](#-mimari-özeti)
- [Kurulum ve Çalıştırma](#-kurulum-ve-çalıştırma)
- [GitHub Pages ile Yayınlama](#-github-pages-ile-yayınlama)
- [Katkı Sağlama](#-katkı-sağlama)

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
| **🩺 Sağlık Bilgilendirmesi** | 10 fiziksel/kronik sağlık kategorisi için bilgilendirici uyarılar (`K`: resmî şart, `D`: dikkat). |
| **📊 Profil ve Rapor** | Radar grafiği, şehir bazlı keşif ilerlemesi, simülasyon arşivi ve favoriler. |
| **🌙 Açık / Koyu Tema** | Mikro animasyonlar, klavye odak halkaları ve `prefers-reduced-motion` tercihine saygı. |

### Etik İlkeler

- Ruhsal sağlık bilgisi **hiçbir zaman** eleme kriteri olarak kullanılmaz ve sorulmaz.
- Sağlık uyarıları bilgilendirme amaçlıdır, resmî bir eleme kararı değildir.
- Doğrulanmamış maaş veya istihdam yüzdesi gösterilmez; bunun yerine resmî kaynaklara yönlendirilir.
- Kullanıcı verisi yalnızca kendi tarayıcısında (`localStorage`) saklanır; hiçbir sunucuya gönderilmez.

---

## 🛠️ Teknoloji Yığını

- **HTML5 + Vanilla JavaScript (ES6+):** Çerçeve, derleyici veya paket yöneticisi gerekmez.
- **Tailwind CSS (CDN):** `darkMode: 'class'` desteği ile açık ve koyu tema.
- **Inline SVG:** İzometrik harita, radar grafikleri, uyum halkaları ve simülasyon görselleri harici grafik kütüphanesi olmadan doğrudan çizilir.
- **localStorage:** Durum kalıcılığı (`kariyer_atlasi_state_v2` anahtarı).

---

## 📁 Proje Yapısı

```text
Kariyer_Atlasi/
├── kariyer_atlasi.html          # Uygulamanın tamamı (HTML + CSS + JS)
├── index.html                   # Sunucu ve GitHub Pages için otomatik yönlendirme sayfası
├── KARIYER_ATLASI_HANDOFF.md    # Teknik mimari, veri sözlüğü ve fonksiyon haritası
├── AGENTS.md                    # Yapay zekâ kod ajanları için proje kuralları (genel standart)
├── CLAUDE.md                    # Aynı proje kuralları (Claude Code için)
├── GEMINI.md                    # Gemini CLI için kısa talimat (AGENTS.md'ye yönlendirir)
├── .gitignore                   # Git yoksayma kuralları
├── .gitattributes               # Satır sonu (LF) ve ikili dosya ayarları
└── README.md                    # Proje tanıtım ve kurulum rehberi
```

---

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

Ayrıntılı veri sözlüğü ve fonksiyon referansı için [`KARIYER_ATLASI_HANDOFF.md`](KARIYER_ATLASI_HANDOFF.md) dosyasına göz atabilirsiniz.

---

## 🚀 Kurulum ve Çalıştırma

### Ön Gereksinimler

- Güncel bir web tarayıcısı (Chrome, Safari, Firefox, Edge vb.)
- İlk açılışta internet bağlantısı *(Tailwind CSS ve Inter yazı tipi CDN üzerinden yüklenir)*
- *(İsteğe bağlı)* Projeyi terminalden klonlamak için [Git](https://git-scm.com/), yerel sunucuyla açmak için Python 3 veya Node.js

> **Not:** `npm install`, `pip install`, derleme (build) veya `.env` yapılandırması gerekmez.

---

### Adım 1: Projeyi Bilgisayarınıza İndirin

#### Seçenek A — Git ile Klonlama (Önerilen)

```bash
git clone https://github.com/rainnyelloww/Kariyer_Atlasi.git
cd Kariyer_Atlasi
```

#### Seçenek B — ZIP Olarak İndirme (Git Gerektirmez)

1. Bu GitHub sayfasının sağ üstündeki **Code** butonuna tıklayın.
2. **Download ZIP** seçeneğiyle arşivi indirin.
3. ZIP dosyasını bilgisayarınızda istediğiniz bir klasöre çıkarın.

---

### Adım 2: Uygulamayı Çalıştırın

#### Seçenek 1 — Doğrudan Tarayıcıda Açma (En Hızlı)

Proje klasöründeki **`kariyer_atlasi.html`** dosyasına çift tıklayarak doğrudan varsayılan tarayıcınızda açabilirsiniz.

#### Seçenek 2 — Yerel HTTP Sunucusu ile Çalıştırma (Önerilen)

Proje klasörü içinde aşağıdaki komutlardan herhangi birini çalıştırın:

```bash
# Python 3 ile (macOS / Linux / Windows)
python3 -m http.server 8080
```

```bash
# Windows'ta `python` komutu kullanılıyorsa
python -m http.server 8080
```

```bash
# veya Node.js ile
npx serve . -l 8080
```

Ardından tarayıcınızda şu adresi açın:

```text
http://localhost:8080
```

`index.html` sizi otomatik olarak `kariyer_atlasi.html` uygulamasına yönlendirecektir.

#### Seçenek 3 — VS Code Live Server ile Çalıştırma

1. Proje klasörünü **VS Code** ile açın.
2. **Live Server** eklentisini kurun.
3. `index.html` veya `kariyer_atlasi.html` dosyasına sağ tıklayıp **Open with Live Server** seçeneğini seçin.

---

### Adım 3: Kurulum Doğrulama Kontrol Listesi

Uygulamayı açtıktan sonra aşağıdakileri hızlıca doğrulayabilirsiniz:

- [ ] **Ana Sayfa**, **Kariyer Şehirleri**, **İlgi Alanlarım**, **Öneriler**, **Detay**, **Karşılaştır**, **Sağlık** ve **Rapor** ekranları sorunsuz açılıyor.
- [ ] Sağ üstteki **Tema değiştir** düğmesi ile açık / koyu tema geçişi çalışıyor.
- [ ] Tarayıcı geliştirici konsolunda (F12 → Console) hata görünmüyor.

---

## 🌐 GitHub Pages ile Yayınlama

Uygulamayı doğrudan internet üzerinden ücretsiz yayınlamak için:

1. Bu depoda **Settings → Pages** menüsüne gidin.
2. **Build and deployment → Source** altında **Deploy from a branch** seçeneğini seçin.
3. Branch olarak **`main`** ve klasör olarak **`/ (root)`** seçip **Save** butonuna tıklayın.
4. Birkaç dakika içinde uygulama şu adreste yayına girecektir:
   `https://rainnyelloww.github.io/Kariyer_Atlasi/`

---

## 🤝 Katkı Sağlama

Projeye katkıda bulunurken şu kurallara dikkat edin:

> **⚠️ Önce pull:** Bu depoda birden fazla kişi çalışıyor. Her çalışmaya başlamadan önce ve commit atmadan hemen önce `git pull --rebase origin main` çalıştırın. `git push --force` kullanmayın; push reddedilirse önce tekrar pull yapın.

- **Yeni meslek eklemek:** `kariyer_atlasi.html` içindeki `RAW_PROFESSIONS` dizisine aynı formatta yeni bir kayıt ekleyin. Katalog, harita, arama, karşılaştırma ve simülasyon yeni mesleği otomatik olarak tanır.
- **Özel simülasyon eklemek:** `CUSTOM_SIMULATIONS` nesnesine meslek kimliğiyle (`profId`) yeni bir kayıt ekleyin.
- **Tek dosya kuralı:** Harici API, backend veya ücretli servis eklenmez; tüm HTML, CSS ve JS `kariyer_atlasi.html` dosyasında kalır.
- **Durum yönetimi:** `state` nesnesini değiştiren her işlemden sonra mutlaka `saveState()` ve `renderApp()` çağrılmalıdır.
- **Değişiklik sonrası kontrol:** Tüm 8 ekranı hem açık hem koyu temada kontrol edin.

---

<sub>Kariyer Atlası bir hackathon projesidir. İçerikteki meslek bilgileri genel rehberlik amaçlıdır; güncel ve resmî bilgi için ilgili kurumların kaynaklarına başvurun.</sub>
