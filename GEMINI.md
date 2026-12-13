# Kariyer Atlası – Gemini için talimatlar

Bu dosya Gemini CLI tarafından otomatik okunur. Projenin tüm kuralları `AGENTS.md` dosyasındadır; **çalışmaya başlamadan önce `AGENTS.md` dosyasını oku ve uygula.**

## Git iş akışı (zorunlu, birden fazla kişi çalışıyor)
Bu depoda birden fazla kişi ve yapay zekâ aracı çalışıyor. Güncel olmayan bir kopya üzerinde çalışmak başkasının emeğini silebilir.

1. **İşe başlamadan önce** mutlaka `git pull --rebase origin main` çalıştır. Komut hata verirse dosyalara dokunmadan önce kullanıcıya bildir.
2. **Commit ve push etmeden hemen önce** tekrar `git pull --rebase origin main` çalıştır.
3. **Çakışma (conflict) çıkarsa** iki tarafın değişikliklerini de koru. Hangisinin doğru olduğundan emin değilsen kullanıcıya sor; başkasının değişikliğini silerek çakışmayı “çözme”.
4. **`git push --force`, `--force-with-lease`, `git reset --hard` ve geçmişi yeniden yazan komutları asla kullanma.** Push reddedilirse (`rejected`, `non-fast-forward`) adım 2'yi uygula ve yeniden dene.
5. Uzak depoda olmayan büyük değişiklikleri uzun süre bekletme; küçük ve sık commit at, hemen push et.

## Kısa proje özeti
- Uygulamanın tamamı tek dosyada: `kariyer_atlasi.html` (HTML + Tailwind CDN + Vanilla JS). Harici API, backend veya derleme adımı ekleme.
- Ayrıntılı mimari: `KARIYER_ATLASI_HANDOFF.md`.
- Proje dili Türkçedir.
