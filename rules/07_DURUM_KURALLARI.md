# Durum Dosyası Kuralları

Bu belge tüm projeler için ortaktır ve değişmez. Projeye özgü durum bilgisi bu belgeye yazılmaz; her projenin kendi kökündeki `DURUM.md` dosyasına yazılır.

## Dosya yeri ve oluşturma

- Durum dosyası: proje kökünde `DURUM.md`.
- Dosya yoksa ilk gerçek değişiklikten sonra aşağıdaki şablonla oluştur.
- Başka bir projenin durum bilgisini kopyalama veya taşıma.

## Ne zaman güncellenir

- Yalnızca gerçek bir değişiklik tamamlandığında.
- Yalnızca inceleme, plan veya soru-cevap yapıldıysa güncelleme.
- Doğrulanmayan işi "tamamlandı" yazma; "manuel doğrulama bekliyor" olarak işaretle.

## Şablon

```markdown
# Proje Durumu

## Mevcut aşama
- (Şu an üzerinde çalışılan tek iş, 1-2 satır)

## Tamamlananlar
- (Doğrulanmış işler, her biri tek satır)

## Son doğrulama
- (Çalıştırılan komut ve sonucu, tek satır)

## Bilinen sorunlar
- (Açık hata veya manuel doğrulama bekleyenler)

## Sonraki onaylı aşama
- (Kullanıcının onayladığı tek adım)

## Son güncelleme
- (Tarih ve tek cümlelik özet)
```

## Yazım kuralları

- Her madde tek satır olsun; uzun açıklama yazma.
- Tarihçe günlüğü tutma; yalnızca güncel durumu yaz.
- Aynı bilgiyi birden fazla bölüme tekrarlama.
- Gizli bilgi, erişim anahtarı veya kişisel veri yazma.
- Kullanıcı dilini ve proje adlandırmasını koru.

## Bakım kuralları

- **Tamamlananlar** 10 maddeyi geçerse en eski ve artık önemi kalmayan maddeleri birleştir veya sil.
- Çözülen sorunu **Bilinen sorunlar** bölümünden kaldır; gerekiyorsa **Tamamlananlar**'a tek satır ekle.
- Manuel doğrulama kullanıcı tarafından onaylanınca ilgili maddeyi **Bilinen sorunlar**'dan kaldır.
- **Mevcut aşama** ve **Sonraki onaylı aşama** her zaman tek iş içersin.
- Dosya toplamda yaklaşık 60 satırı geçmesin.

## Raporlama ile ilişkisi

Her görev sonunda raporlanan "Yapılan", "Doğrulama" ve "Manuel kontrol" bilgileri `DURUM.md` ile çelişmemelidir. Kullanıcı istemeden sonraki aşamaya geçilmez.
