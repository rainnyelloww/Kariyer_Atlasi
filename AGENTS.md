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

## Git iş akışı (zorunlu, birden fazla kişi çalışıyor)
Bu depoda birden fazla kişi ve yapay zekâ aracı çalışıyor. Güncel olmayan bir kopya üzerinde çalışmak başkasının emeğini silebilir.

1. **İşe başlamadan önce** mutlaka `git pull --rebase origin main` çalıştır. Komut hata verirse dosyalara dokunmadan önce kullanıcıya bildir.
2. **Commit ve push etmeden hemen önce** tekrar `git pull --rebase origin main` çalıştır.
3. **Çakışma (conflict) çıkarsa** iki tarafın değişikliklerini de koru. Hangisinin doğru olduğundan emin değilsen kullanıcıya sor; başkasının değişikliğini silerek çakışmayı “çözme”.
4. **`git push --force`, `--force-with-lease`, `git reset --hard` ve geçmişi yeniden yazan komutları asla kullanma.** Push reddedilirse (`rejected`, `non-fast-forward`) adım 2'yi uygula ve yeniden dene.
5. Uzak depoda olmayan büyük değişiklikleri uzun süre bekletme; küçük ve sık commit at, hemen push et.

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

## Yayındaki artifact (her değişiklikten sonra zorunlu)
Uygulama claude.ai üzerinde bir artifact olarak yayında. `kariyer_atlasi.html` dosyasında yapılan **her değişiklik**, iş bitip doğrulandıktan sonra bu artifact'e de yayınlanmalıdır. Yalnızca yerel dosyayı güncelleyip bırakma.

- Artifact slug: `07391c15-b365-4396-9926-3ee1866a7a5e`
- Link: https://claude.ai/artifact/1tjUfvme6CPGahUgKxU7dw
- Nasıl: önce `get_artifact` ile güncel `version` ve `read` değerini al; sonra `publish_files` ile `kariyer_atlasi.html` dosyasını `as: "index.html"` olarak, `slug` ve `base_version` vererek yayınla. `read` değeri `users`, `org` veya `public` ise `shared_live` olarak aynısını geç (`public` ise `artifact_title` da gerekir).
- Başlığı ve ikonu değiştirme; yayından sonra kullanıcıya linki ve neyin değiştiğini tek cümleyle bildir.
- Paylaşılan sürüm eski bir sürüme sabitlenmişse kullanıcıya, claude.ai'daki Paylaş menüsünden paylaşılan sürümü ileri alması gerektiğini söyle.
- Artifact proje sahibinin claude.ai hesabına aittir. Başka bir hesapla çalışılıyorsa yayın reddedilir; bu durumda kullanıcıya bildir, yeni artifact açmadan önce sor.
