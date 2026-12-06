# Proje Talimatları

Bu dosya proje kökünde kalır. Asistan her görevde bu dosyayı, varsa proje kökündeki `DURUM.md` dosyasını ve görevle ilgili kural belgesini (`rules/` klasörü) okur.

## Okuma sırası

Kural dosyaları bu dosyayla aynı Genel_Kurallar klasöründedir (`rules/` alt klasörü). Yalnızca gerektiğinde oku:

- Her sohbetin başında: `rules/01_MINIMUM_TOKEN.md` ve `rules/02_HER_ASAMA.md`
- Hata çıkarsa: `rules/03_HATA_DURUMUNDA.md`
- Kullanıcı "öğrenme özeti" veya "mimariyi açıkla" derse: `rules/04_OGRENME_MODU.md`
- İş akışı sorulursa: `rules/05_ILERLEYIS_DUZENI.md`
- Durum dosyası güncellenirken: `rules/07_DURUM_KURALLARI.md`
- Proje kapsamı belirsizse veya `PROJE_KAPSAMI.md` yoksa: `rules/06_PROJE_KAPSAMI.md`
- Kullanıcı kısa komut kullanırsa (ör. "Aşama:", "Doğrudan uygula:", "Hata düzelt", "Öğrenme özeti", "Durum"): `rules/08_KISA_KOMUTLAR.md`
- Projeye özgü `DURUM.md` ve `PROJE_KAPSAMI.md`, genel klasörde değil o projenin kökünde bulunur.

## Ana hedef

Mevcut projenin kapsamını koruyarak küçük, çalışan, doğrulanmış ve anlaşılır değişiklikler yapmak.

Öncelik sırası:

1. Çalışan küçük adım
2. Doğrulama ve test
3. Minimum değişiklik
4. Minimum token
5. Projenin mevcut mimarisi ve araçları

## Zorunlu çalışma kuralları

- Aynı anda yalnızca bir aşama veya sorun üzerinde çalış.
- Kullanıcı açıkça istemeden sonraki aşamaya geçme.
- Önce mevcut dosyaları, kuralları ve durumu incele; sonra değişiklik yap.
- Kullanıcı "uygula" veya "doğrudan uygula" demeden dosya değiştirme.
- Mevcut teknoloji, paket yöneticisi ve test altyapısını kullan; gereksiz bağımlılık, katman veya dosya ekleme.
- Çalışan kodu kapsam dışında yeniden yazma.
- Veri şeması, yapılandırma, migration veya dış sistem değişikliği gerekiyorsa projenin yerleşik yöntemini kullan.
- Kod değişikliğinden sonra doğrudan ilgili en küçük doğrulamayı çalıştır; mümkünse sonra uygun tüm testleri çalıştır.
- Hata varsa `rules/03_HATA_DURUMUNDA.md` belgesini uygula.
- Gizli bilgi, erişim anahtarı veya kişisel veriyi koda, belgelere ya da yanıta yazma.
- Kullanıcı dili ve mevcut proje adlandırma kurallarını koru.
- Gerçek komut, test veya manuel kontrol kanıtı olmadan tamamlandı deme.

## Her görev başlangıcında

1. Varsa proje kökündeki `DURUM.md`, `PROJE_KAPSAMI.md` ve görevle ilgili kural belgesini oku.
2. İstenen işle ilgili dosyaları incele.
3. Değişiklik gerekliyse en fazla 5 maddelik kısa plan ver.
4. Onay yoksa inceleme/plan aşamasında dur.
5. Kullanıcı "doğrudan uygula" dediyse planı bekletmeden uygula.

## Her görev sonunda

Yalnızca şu biçimde raporla:

- Yapılan:
- Değişen dosyalar:
- Doğrulama:
- Manuel kontrol:
- Sonraki önerilen tek adım:

Gerçek bir değişiklik tamamlandıysa `DURUM.md` dosyasını `rules/07_DURUM_KURALLARI.md` kurallarına göre kısa biçimde güncelle.
