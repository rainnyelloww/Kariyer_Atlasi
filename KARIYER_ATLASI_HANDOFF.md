# KARİYER ATLASI – Teknik Mimari, Veri Sözlüğü ve AI Entegrasyon Rehberi

Bu doküman, **Kariyer Atlası (`kariyer_atlasi.html`)** projesini **Antigravity**, **Claude (Claude Code / Desktop / Projects)** ve benzeri yerel geliştirme ortamlarına sıfır sürtünmeyle entegre etmek için hazırlanmıştır. Proje dosyasında herhangi bir değişiklik yapmadan tüm mimariyi, veri yapılarını ve fonksiyon haritasını referans olarak sunar.

## 1. Proje Özeti ve Temel Özellikler

- **Dosya Yapısı:** Tek dosyalık (Single-File SPA) `kariyer_atlasi.html`
- **Teknoloji Yığını:** HTML5, Tailwind CSS (CDN – `darkMode: 'class'`), Vanilla JavaScript (ES6+), Inline SVG
- **Harici Bağımlılık / API:** Yok (Tamamen istemci taraflı, ücretsiz ve çevrimdışı mantıkla çalışır; yalnızca Tailwind ve Google Fonts CDN üzerinden yüklenir).
- **Veri Kalıcılığı:** `localStorage` (`STORAGE_KEY = 'kariyer_atlasi_state_v2'`)
- **Kapsam:**
  - 10 İzometrik Kariyer Şehri × 15 Meslek = **150 Meslek**
  - **30 Disiplinler Arası Keşfet+ Alanı**
  - **24 Üç Aşamalı İlgi Etiketi** + Türkçe Serbest Metin Analiz Motoru (+1 / −0,5 puanlama)
  - **16 Soruluk Kişisel Analiz & Meslek Yönlendirme Testi**
  - **150/150 Meslek İçin Tek Aşamalı Görev Simülasyonu** ve yerel geri bildirim değerlendiricisi
  - **Kategori K / D Sağlık Kuralları** (Ruhsal sağlık elemesi kesinlikle yoktur)
  - **8 Başlıklı Kariyer Geleceği Analizi** ve resmî kurum bağlantıları (TÜİK, İŞKUR, YÖK Atlas, MYK, WEF, O*NET vb.)

## 2. Yerel Kurulum ve Hızlı Başlatma

Proje derleme (build) adımı gerektirmez. Aşağıdaki yöntemlerden biriyle saniyeler içinde yerel olarak çalıştırılabilir:

```bash
# Yöntem 1: Python ile yerel sunucu (Önerilen)
python3 -m http.server 8080
# Tarayıcıda aç: http://localhost:8080/kariyer_atlasi.html

# Yöntem 2: Node.js (npx) ile
npx serve .

# Yöntem 3: Doğrudan tarayıcıda açma
# kariyer_atlasi.html dosyasına çift tıklayın (LocalStorage tüm modern tarayıcılarda çalışır).
```

## 3. Antigravity ve Claude (Claude Code) Hızlı Entegrasyon

Projeyi yerel klasörünüzde açtığınızda AI ajanlarının (Antigravity / Claude Code) kod tabanını tek seferde doğru anlaması için bu dosyayı proje kök dizinine `CLAUDE.md` veya `AGENTS.md` adıyla kopyalayabilirsiniz.

### Önerilen Yerel Klasör Yapısı

```text
kariyer-atlasi/
├── kariyer_atlasi.html          # Ana uygulama (Tek dosya)
├── KARIYER_ATLASI_HANDOFF.md    # Bu teknik dokümantasyon
└── CLAUDE.md                    # (Opsiyonel) Aşağıdaki özet bağlam bloğu
```

### AI Ajanları İçin Hazır Sistem Bağlamı (`CLAUDE.md` / Antigravity Prompt)

```markdown
Bu proje tek dosyalık bir HTML/CSS/Vanilla JS uygulamasıdır (`kariyer_atlasi.html`).
- Harici API, backend veya ücretli servis ekleme.
- Tüm CSS (Tailwind) ve JS tek HTML dosyasında kalmalıdır.
- Yeni meslek eklemek için yalnızca `RAW_PROFESSIONS` dizisine yeni kayıt ekle; temel motoru değiştirme.
- Özel simülasyon eklemek için `CUSTOM_SIMULATIONS` nesnesine `profId` anahtarıyla ekleme yap.
- Ruhsal sağlık verilerini asla eleme kriteri yapma; doğrulanmamış maaş veya istihdam yüzdesi uydurma.
- State değişikliklerinden sonra mutlaka `saveState()` ve `renderApp()` çağır.
```

## 4. Veri Yapıları Sözlüğü (Data Schema Map)

Uygulamadaki tüm içerik, temel mantıktan ayrıştırılmış sabit veri yapılarında tutulur:

| Veri Yapısı | Tip | Açıklama |
| --- | --- | --- |
| `STORAGE_KEY` | `String` | `'kariyer_atlasi_state_v2'` – LocalStorage anahtarı |
| `INTEREST_TAGS` | `Array(24)` | `{ id, label, icon, keywords[] }` – 24 ilgi etiketi ve Türkçe kök kelimeler |
| `RAW_PROFESSIONS` | `Array(150)` | 10 şehir × 15 meslek ham dizisi. Format: `[id, name, cityId, tags[], wp[5], shortDesc, educationPath, skills[], futureClass, openFutureAnswer]` |
| `PROFESSIONS` | `Array(150)` | `RAW_PROFESSIONS` üzerinden türetilen yapılandırılmış meslek nesneleri |
| `CITIES` | `Array(10)` | `{ id, name, short, color, bgLight, accent, icon, themeDesc }` |
| `KESFET_PLUS` | `Array(30)` | `{ id, name, type, tags[], desc, path }` – Meslek/Uzmanlık Alanı ayrımıyla 30 disiplinler arası alan |
| `CUSTOM_SIMULATIONS` | `Object` | 150 mesleğin hepsi için özel tek aşamalı simülasyon (`facts` dizisi "Vaka bilgileri" kartı olarak gösterilir) |
| `PROFESSION_INSIGHTS` | `Object` | Genel Bakış sekmesi için her mesleğin `day` (3 adım), `env` (çalışma ortamı) ve `tools` (4 araç) bilgisi |
| `CITY_SVG_MAP` | `Object` | Şehir ID'sine göre simülasyon belge SVG tipini eşler |
| `ANALYSIS_QUESTIONS` | `Array(16)` | 16 soruluk kişisel analiz testi (`{ id, dim, text, options[{ label, tags[], wp }] }`) |
| `HEALTH_CATEGORIES` | `Array(10)` | 10 geniş fiziksel/kronik sağlık kategorisi |
| `HEALTH_RULES` | `Array` | `{ profId, conditions[], category: 'K' \| 'D', note }` |
| `FUTURE_SOURCES` | `Object` | TÜİK, İŞKUR, YÖK Atlas, ÖSYM, MYK, WEF, OECD, ILO, BLS, O*NET, Cedefop, Eurostat kaynak nesneleri |

### Uygulama Durumu (`DEFAULT_STATE`)

```javascript
{
  version: 2,
  theme: 'light',                // 'light' | 'dark'
  activeView: 'home',            // 'home' | 'cities' | 'interests' | 'professions' | 'detail' | 'compare' | 'health' | 'profile'
  selectedCityId: 'teknoloji',
  selectedProfessionId: null,
  activeDetailTab: 'overview',   // 'overview' | 'simulation' | 'future'
  catalogTab: 'recommended',     // 'recommended' | 'all'
  quizAnswers: {},               // { q1: 0, ... }
  interests: {},                 // { tagId: 'like' | 'avoid' }
  freeText: '',
  freeTextScores: {},            // { tagId: number }
  workPrefs: { analitik: 3, yaraticilik: 3, iletisim: 3, teknik: 3, ekip: 3 },
  academicTendency: 'sayisal',
  healthConditions: [],
  exploredProfessions: [],
  favorites: [],
  compareList: [],               // Maksimum 3 meslek ID'si
  completedSimulations: {}       // { profId: { preRating, preNote, answer, postRating, postNote, completed, completedAt } }
}
```

## 5. Çekirdek Modüller ve Fonksiyon Referansı

### A. Durum Yönetimi (State & Persistence)

- `loadState()` – LocalStorage verisini `try/catch` ile güvenli okur ve `DEFAULT_STATE` ile birleştirir.
- `saveState()` – Güncel `state` nesnesini LocalStorage'a yazar.
- `openResetModalStep1()`, `openResetModalStep2()`, `confirmFullReset()` – İki aşamalı onaylı tam veri sıfırlama akışı.

### B. Türkçe Metin Analizi ve Öneri Motoru

- `analyzeFreeText(text)` – Metni noktalama ve karşıtlık bağlaçlarıyla (`ama, ancak, fakat, lakin, oysa...`) böler; olumsuzluk kalıplarını tarayarak olumlu eşleşmeye `+1`, olumsuz eşleşmeye `-0.5` puan verir.
- `getEffectiveTagScores()` – Etiket seçimleri (`±2`), serbest metin puanları ve 16 soruluk test cevaplarını (`+0.65`) birleştirir.
- `scoreProfession(prof)` – İlgi örtüşmesi, 5 çalışma tercihi kaydırıcısı ve akademik eğilimle `%12–%98` arası Keşif Uyumu puanı ve gerekçe metni üretir.
- `getRecommendedProfessions()` / `getRecommendedKesfetPlus()` – Sıralı öneri listelerini döndürür.

### C. İzometrik SVG Harita Motoru

- `renderIsometricCityMap(city)` – Seçili şehirdeki 15 mesleği çakışmayan **5×3 izometrik ızgara** üzerine yerleştirir (üst/sol/sağ yüzeyler, pencereler, çatı tipleri, yollar, park, ağaçlar ve araçlar).
- `attachMapInteractions()` – Fare ve dokunmatik (touch) sürükleme (pan) ile tekerlek yakınlaştırma (zoom) olaylarını bağlar.
- `DRAG_THRESHOLD = 6` – Sürükleme sırasında yanlışlıkla bina tıklanmasını engeller (`handleBuildingClick`).

### D. Tek Aşamalı Görev Simülasyonu Motoru

- `getSimulationForProfession(prof)` – `CUSTOM_SIMULATIONS` içinde özel tanım varsa onu, yoksa mesleğin beceri ve tanımına göre dinamik tek aşamalı görev nesnesini döndürür.
- `evaluateSingleStageSimulation(sim, answer)` – Kullanıcının yanıtını kelime sayısı ve mesleki anahtar kavramlar üzerinden tamamen yerel olarak değerlendirir.
- `submitSingleSimulation(profId)` – Yanıtı doğrular, kaydeder ve geri bildirim panelini açar.

### E. Görünüm ve Navigasyon Fonksiyonları

- `renderApp()` – `state.activeView` değerine göre ilgili ekranı `#app-root` içine render eder:
  - `renderHomeView()`
  - `renderCitiesView()`
  - `renderInterestsView()`
  - `renderProfessionsView()`
  - `renderProfessionDetailView()` (`renderDetailOverviewTab`, `renderDetailSimulationTab`, `renderDetailFutureTab`)
  - `renderCompareView()`
  - `renderHealthView()`
  - `renderProfileView()` (`renderRadarChartSVG`)

## 6. Genişletme ve Bakım Kuralları

1. **Yeni Meslek Ekleme:** `RAW_PROFESSIONS` dizisine aynı 10 elemanlı formatta yeni bir satır eklemek yeterlidir; katalog, harita, arama, karşılaştırma ve simülasyon otomatik olarak yeni mesleği tanır.
2. **Özel Simülasyon Ekleme:** `CUSTOM_SIMULATIONS` nesnesine ilgili `profId` ile `{ title, context, facts: [[etiket, değer] x3], question, hint, keywords, criteria, sampleApproach }` eklenir (`placeholder` varsayılan gelir; `facts` yoksa `svgType` görseli kullanılır). Genel Bakış içeriği için `PROFESSION_INSIGHTS` nesnesine de `{ day, env, tools }` kaydı eklenmelidir.
3. **Etik ve Doğruluk Sınırları:**
   - Keşif Uyumu puanı bilimsel psikometrik test veya yeterlilik ölçümü olarak sunulmaz.
   - Sağlık kategorileri kesin resmî eleme kararı değildir; ruhsal sağlık kategorisi eklenmez.
   - Kariyer Geleceği sekmesinde uydurma maaş veya doğrulanmamış istihdam yüzdesi kullanılmaz.

## 7. Son Oturum Değişiklikleri (Aralık 2026)

### A. Arayüz Tasarım Katmanı
- **Tek vurgu rengi:** Birincil butonlar `bg-indigo-600 hover:bg-indigo-700`. Turuncu, siyah ve gradyanlı butonlar kaldırıldı; yeni butonlarda da bu kural korunmalı.
- **Simgeler:** `UI_ICONS` nesnesi + `icon(name, cls, filled)` yardımcısı inline SVG çizgi simgeleri üretir (home, map, target, briefcase, scale, pulse, chart, sun, moon, heart, plus, check, arrow). Menü (`NAV_ITEMS.icon`) artık emoji değil, bu anahtarları kullanır.
- **Emoji sadeleştirme:** `tidyDecorativeEmoji(root)` her render sonrası başlık, buton, label ve `th` öğelerinin başındaki süs emojilerini kaldırır. Yalnızca emojiden oluşan simge butonlarına dokunmaz. Bir öğede emojiyi korumak için ona veya üst öğesine `data-keep-emoji` ekle.
- **Meslek kartı (`renderProfessionCard`):** Tek meta satırı (şehir noktası / ana dal), sağ üstte uyum yüzdesi + ince çubuk, SVG kalp ve karşılaştır butonu. Gerekçe metni kartta gösterilmez (detay sayfasında var).
- **CSS:** `<style>` bloğunun sonundaki "Tasarım katmanı" bölümü Tailwind'in `shadow-*`, `font-extrabold` ve kenarlık renklerini yumuşatır.

### B. Mikro Animasyonlar
- `renderApp()` sonunda `afterRender(root, sameScreen)` çağrılır.
- **`is-static`:** Ekran anahtarı (`activeView | selectedProfessionId | activeDetailTab | selectedCityId | catalogTab`) değişmediyse giriş animasyonları kapatılır. Böylece favori eklemek gibi küçük işlemler sayfayı yeniden canlandırmaz.
- **Pop efekti:** `toggleFavorite` / `toggleCompare` `pendingPop` değişkenini ayarlar. Render sonrası `data-pop-id="fav-<id>"` / `"cmp-<id>"` öğelerine `.pop` sınıfı eklenir.
- **Tıklama dalgası:** `document` üzerinde tek bir `pointerdown` dinleyicisi butonlara `.ripple` span ekler.
- **Diğer:** `.card-lift` (hover yükselme), `.toast` / `.toast.leaving` (bildirim giriş-çıkış, en fazla 3 bildirim), `.bar-grow` ve `.ring-fill` (karşılaştırma grafikleri).
- `prefers-reduced-motion: reduce` açıksa tüm animasyonlar kapanır.

### C. Karşılaştırma Ekranı (`renderCompareView`)
Eski tablo kaldırıldı. Yardımcı fonksiyonlar:
- `renderCompareSlot(prof, i)`: Renkli meslek kartı. Boş yuvada şehirlere göre gruplanmış meslek seçici gösterir (`addCompareFromSelect`).
- `renderScoreRing(score, color)`: Uyum halkası.
- `renderCompareRadar(list)`: Üst üste radar. Kullanıcının `workPrefs` değerleri kesikli çizgiyle çizilir.
- `renderCompareBars(list)`: Boyut boyut çubuklar ve kullanıcı tercihi işaretçisi.
- `renderCompareTagMatrix(list)`: İlgi alanı nokta matrisi ("ORTAK", "♥ ilgin" etiketleri).
- `getCompareInsights(list)`: "Öne çıkanlar" özeti. Yalnızca 2 ve daha fazla meslekte gösterilir; eşit uyum puanlarını doğru ele alır.
- Sabitler: `COMPARE_COLORS` (3 seri rengi), `WORK_DIMS`, `FUTURE_BADGE_CLASSES`.

### D. Bilinen Eksikler ve Önerilen Sonraki İşler
1. **Simülasyon değerlendiricisi (`evaluateSingleStageSimulation`) yüzeysel.** Yalnızca kelime sayısı ve anahtar kelime eşleşmesine bakıyor; anlamsız bir anahtar kelime listesi de övgü alıyor ve olumsuz geri bildirim hiç verilmiyor.
2. ~~Özel simülasyon sayısı az.~~ **Çözüldü:** 150 mesleğin hepsine özel senaryo ve Genel Bakış içeriği (`PROFESSION_INSIGHTS`) eklendi. Anahtar kelimeler Türkçe kök olarak yazıldı (ör. `ölç`, `doğrula`); `includes` ile eşleşir.
3. **Varsayılan uyum puanları birbirine çok yakın.** Kullanıcı hiçbir seçim yapmamışken bütün meslekler yaklaşık %58–69 aralığında kalıyor.
4. **Serbest metin analizinde yanlış eşleşme.** "yazmak" kelimesi edebiyat etiketine −0,5 veriyor (kök kelime eşleşmesi).
5. **Sağlık kuralları az.** `HEALTH_RULES` 150 meslekten yalnızca 14'ünü kapsıyor.
6. **Kullanıcı metni escape edilmiyor.** `state.freeText` (textarea), simülasyon cevabı ve `postNote` doğrudan `innerHTML`'e basılıyor. Bir `escapeHtml()` yardımcısı eklenmeli.
7. **Erişilebilirlik:** Arayüzde `aria-*` öznitelikleri yeni yeni ekleniyor; harita binalarına klavyeyle erişilemiyor.
8. **Çevrimdışı çalışmıyor.** Tailwind CDN'den yüklendiği için internet olmadan sayfa stilsiz açılıyor.
9. **Meslek detay ekranı** hâlâ kalabalık: renkli üst rozetler ve üç görsel kutu sadeleştirilebilir.

### E. Doğrulama Yöntemi
Projede test altyapısı yok. Değişiklik sonrası:
- Sözdizimi kontrolü: `<script>` içeriği Node'da `new Function(...)` ile ayrıştırılabilir.
- Görsel kontrol: `python -m http.server 8080` ile sunup tarayıcıda 8 ekranı açık ve koyu temada gez.
- Konsolda hata olmadığını kontrol et.

### F. Bekleyen Kararlar
- Lisans dosyası (ör. MIT) eklenmedi; karar proje sahibinde.
- README'ye ekran görüntüsü eklenmedi.
- Git deposu başlatıldı (`main` dalı), ancak henüz commit yok ve uzak depo (remote) tanımlı değil.

### G. Yayındaki Artifact
- Uygulama claude.ai artifact'i olarak yayınlandı: https://claude.ai/artifact/1tjUfvme6CPGahUgKxU7dw (slug `07391c15-b365-4396-9926-3ee1866a7a5e`).
- Kural: `kariyer_atlasi.html` dosyasındaki her değişiklik bu artifact'e de yeniden yayınlanır. Adımlar `CLAUDE.md` / `AGENTS.md` içindeki "Yayındaki artifact" bölümünde.
- Artifact'e arama için `<meta name="claude:search">` etiketi eklendi; sayfa içeriği değişirse bu açıklama da güncel tutulmalı.
