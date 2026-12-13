<!-- Bu dosya araçtan bağımsız ajan talimatıdır (AGENTS.md standardı). Claude Code aynı içeriği CLAUDE.md'den okur; iki dosyayı birlikte güncel tut. -->

# Kariyer Atlası – Proje Kuralları

Bu proje tek dosyalık bir HTML/CSS/Vanilla JS uygulamasıdır (`kariyer_atlasi.html`).

- Harici API, backend veya ücretli servis ekleme.
- Tüm CSS (Tailwind) ve JS tek HTML dosyasında kalmalıdır.
- Yeni meslek eklemek için yalnızca `RAW_PROFESSIONS` dizisine yeni kayıt ekle; temel motoru değiştirme.
- Özel simülasyon eklemek için `CUSTOM_SIMULATIONS` nesnesine `profId` anahtarıyla ekleme yap.
- Ruhsal sağlık verilerini asla eleme kriteri yapma; doğrulanmamış maaş veya istihdam yüzdesi uydurma.
- State değişikliklerinden sonra mutlaka `saveState()` ve `renderApp()` çağır.

Detaylı mimari, veri sözlüğü ve fonksiyon haritası için `KARIYER_ATLASI_HANDOFF.md` dosyasına bak.

## Arayüz kuralları
- Birincil buton rengi tektir: `bg-indigo-600 hover:bg-indigo-700`. Yeni gradyan, turuncu veya siyah buton ekleme.
- Simge gerekiyorsa emoji yerine `icon('<ad>')` yardımcısını kullan (`UI_ICONS` içinde tanımlı). Başlık ve buton başındaki emojiler `tidyDecorativeEmoji` tarafından zaten kaldırılır.
- Animasyonlar kısa ve ince olmalı; `prefers-reduced-motion` desteği korunmalı.
- Son oturumda yapılanlar ve bilinen eksikler için `KARIYER_ATLASI_HANDOFF.md` dosyasının 7. bölümüne bak.

## Hızlı başlangıç
- Çalıştırma: `python -m http.server 8080` → `http://localhost:8080` (ya da `kariyer_atlasi.html` dosyasını doğrudan aç).
- Derleme, paket kurulumu veya test komutu yoktur.
- Değişiklik sonrası: tarayıcıda 8 ekranı (Ana Sayfa, Şehirler, İlgi Alanları, Öneriler, Detay, Karşılaştır, Sağlık, Rapor) açık ve koyu temada kontrol et; konsolda hata olmamalı.
- Proje dili Türkçedir; arayüz metinleri ve yorumlar Türkçe yazılır.
