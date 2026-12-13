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
