# Asistan Kural Paketi

Tüm projelerde ortak kullanılan çalışma kuralları.

## Yapı

```
AGENTS.md          Ana talimat; asistan her görevde ilk bunu okur
CLAUDE.md          Claude Code için; AGENTS.md'yi içe aktarır
GEMINI.md          Gemini CLI için; AGENTS.md'yi içe aktarır
rules/          Ortak kural belgeleri (01–08)
```

## Kullanım

1. `AGENTS.md` ve `rules/` klasörünü yeni projenin köküne kopyala.
2. Projeye özgü iki dosyayı proje kökünde oluştur:
   - `PROJE_KAPSAMI.md` — şablon: `rules/06_PROJE_KAPSAMI.md`
   - `DURUM.md` — şablon: `rules/07_DURUM_KURALLARI.md`
3. Kısa komutlarla ilerle: `İlk inceleme`, `Aşama: …`, `Doğrudan uygula: …`, `Hata düzelt`, `Öğrenme özeti`, `Durum`.

Kural belgeleri değişmez ve projeye özgü bilgi içermez.
