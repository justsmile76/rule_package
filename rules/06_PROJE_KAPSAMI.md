# Proje Kapsamı Kuralları

Bu belge tüm projeler için ortaktır ve değişmez. Projeye özgü kapsam bilgisi bu belgeye yazılmaz; her projenin kökündeki `PROJE_KAPSAMI.md` dosyasına yazılır.

## Kullanım kuralları

- Görev başlangıcında proje kökünde `PROJE_KAPSAMI.md` varsa oku ve kapsamına uy.
- Dosya yoksa ve görev kapsam bilgisi gerektiriyorsa kullanıcıdan aşağıdaki şablonu doldurmasını iste; kapsamı kendin varsayma.
- Kapsam dışı işi yapma; istenen iş kapsamla çelişiyorsa dur ve tek soruyla sor.
- Dosyayı yalnızca kullanıcı onayıyla güncelle (hedef veya sınır değiştiğinde).
- Dosyaya yalnızca o projeye ait kararları yaz; genel kuralları tekrarlama.
- Gizli bilgi, erişim anahtarı veya kişisel veri yazma.

## Şablon (`PROJE_KAPSAMI.md`)

```markdown
# Proje Kapsamı

## Teknoloji ve çalışma ortamı
- Dil/çatı:
- Paket yöneticisi:
- Veri deposu veya dış servisler:
- Çalıştırma komutu:
- Test/doğrulama komutları:

## Hedef
- Mevcut hedef:
- Bu aşamanın hedefi:

## Mimari sınırlar
- Korunacak mevcut yapı:
- Eklenmemesi gereken teknoloji veya katman:
- Adlandırma, arayüz dili ve güvenlik kuralları:

## Kapsam dışı
- Bu aşamada yapılmayacak işler:
```
