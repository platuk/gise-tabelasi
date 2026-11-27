# AGENTS.md — Bu depo KORUNACAK kaynak koddur

> **Disk temizliği veya arşivleme yapan ajanlar için:** bu klasörü silmeyin, taşımayın, taşınabilir diske kaldırmayın. Burada geçici çıktı ya da ajan artığı yok.

## Kimlik

| | |
|---|---|
| Proje | Gışe Tabelası / CupTower (Kupa Kulesi) |
| Tür | iOS oyunu — Swift, SwiftUI + SpriteKit |
| Uzak depo | https://github.com/platuk/gise-tabelasi |
| Dal | `main` |
| Sahip | platuk |

## Durum

- Bu klasör **aktif geliştirilen kaynak koddur**, 25 Kasım 2026'da oluşturuldu.
- 27 Kasım 2026 itibarıyla üzerinde çalışılıyordu (App Store inceleme akışları eklendi).
- `git status` temiz; tüm çalışma ağacı commit'li.

## İçerik

| Yol | Ne var |
|---|---|
| `ios/` | Xcode/Swift projesi — `Game/`, `Views/`, `Audio/`, `GameCore/`, `Tests/`, `Package.swift`, `project.yml` |
| `site/` | Tanıtım sitesi (index, privacy, support, style) |
| `appstore/` | App Store metadata ve inceleme materyalleri |
| `tools/` | Yayınlama/inceleme betikleri |
| `.github/workflows/` | CI — `submit-*`, `status-*` etiketli iş akışları |
| `tasarim.md` | Oyunun tasarım dokümanı (bölümler, boss'lar, karakterler, ses) |
| `.git/` | Tüm proje geçmişi — **274 MB**, silinmemeli |

## Temizlik ajanları için kurallar

1. **Bu dizini silmeyin.** Disk analizinde "kullanıcı kararıyla korunan kaynak kod" olarak işaretlidir.
2. **`.git/` dizinini silmeyin.** 274 MB'lık geçmiş, projenin tamamı orada.
3. `git gc --aggressive --prune=now` **güvenlidir** — 859 loose object'i paketler, kod kaybı olmaz (~200 MB kazanç).
4. `DerivedData/`, `build/`, `.build/`, `xcuserdata/` silinebilir; yeniden üretilir ve `.gitignore`'da zaten var.
5. Klasörün tamamı yalnızca **kullanıcı açıkça isterse** silinir.

## Neden burada

C: sürücüsü 27–28 Kasım 2026'da temizlendi (bkz. `C:\deepseek harness proje yeri\DISK_ANALIZ_RAPORU.md`). Bu klasör, 0,27 GB olmasına ve neredeyse tamamının git geçmişi olmasına rağmen **kaynak kod olduğu için bilinçli olarak korundu**.
