# Yapım günlüğü

Bu sayfa KeepPrice'ın nasıl ve ne kadar emekle yapıldığını sayılarla gösterir; ürünün kaynak kodu gizlidir ve burada yoktur.

## Sayılarla

| | |
|---|---|
| Commit sayısı | 344 (tek geliştirici) |
| İlk commit | 04.11.2026 |
| Son commit | 30.11.2026 |
| Çalışılan gün | 15 |
| Otomatik test | 1.740 |
| Test dosyaları | 121 özellik testi, 8 birim testi, 1 mimari test |
| Veritabanı migration'ı | 57 |
| PHP kodu | yaklaşık 48.600 satır (testler dahil, üçüncü taraf kod hariç) |

Test sayısı 30.11.2026'da test aracının liste komutuyla sayıldı; o gün yeniden çalıştırılmadı.

## Günlere göre commit

![Yapım ısı haritası: 04.11.2026 ile 30.11.2026 arasında 15 çalışma gününde 344 commit; en yoğun gün 13.11 ile 156 commit.](docs/build-heatmap.svg)

| Tarih | Commit |
|---|---:|
| 04.11 | 13 |
| 05.11 | 36 |
| 06.11 | 29 |
| 07.11 | 3 |
| 08.11 | 29 |
| 09.11 | 7 |
| 12.11 | 25 |
| 13.11 | 156 |
| 14.11 | 32 |
| 16.11 | 4 |
| 20.11 | 2 |
| 21.11 | 1 |
| 24.11 | 4 |
| 29.11 | 2 |
| 30.11 | 1 |

## Kilometre taşları

- **04.11:** Ürünün kapsamı araştırma, tasarım belgeleri ve ekran taslaklarıyla netleşti; fiyat güvenliği ilk günden ana ilke oldu.
- **05.11 - 06.11:** Mağaza bağlama, envanter, maliyet, fiyat kuralları, sipariş takibi ve kâr raporu çalışan ilk eksiksiz prototipte toplandı.
- **06.11 - 07.11:** Envanter ve sipariş ekranları satıcıların alışkın olduğu düzene getirildi; siparişler telefonda kart olarak da görülür oldu.
- **08.11:** Birden çok firma aynı ürünü ayrı verilerle kullanabilir hale geldi; herkese açık site, kayıt, paketler ve satıcının kendi hesabını yetkilendirmesi eklendi. Panel telefona yüklenebilir oldu.
- **09.11:** ASIN listeleri, ürün bulma filtreleri, kategori analizi, tarayıcı eklentisi ve basit mod çıktı. Kısa anlatım videoları hazırlandı.
- **12.11 - 13.11:** Bağımsız incelemelerden çıkan bulgular düzeltildi: acil durdurma, kuyruk sağlığı, yedekleme ve giriş güvenliği sağlamlaştı, otomatik kontroller (CI) kuruldu.
- **13.11 - 14.11:** Listelerdeki ürünler Amazon'dan kategori ve marka bilgisiyle zenginleşti. Kişisel veri mevzuatı için veri dışa aktarma, silme talebi ve saklama temizliği geldi. Kullanıcıya haftalık değer özeti gönderilmeye başlandı.
- **16.11 - 24.11:** İçe aktarma geri bildirimleri, yeni özellikler videosu, sayı biçimleri ve test altyapısı cilalandı.
- **29.11:** İlk canlıya alma için adım adım hazırlık ve karar notları tamamlandı.

## Nasıl yapıldı

KeepPrice'ı tek kişi, yönlendirmesi altında çalışan bir yapay zeka kodlama ajanıyla (Claude Code) geliştirdi. Ajan kodu yazar; ne yapılacağına, neyin kabul edileceğine ve neyin geri alınacağına geliştirici karar verir.

13.11'deki 156 commit ajan destekli çalışma oturumlarından geldi. Commit'ler küçüktür: o gün ortanca commit 2 dosyaya, en büyüğü 16 dosyaya dokundu.

Kaliteyi commit sayısı değil, test paketi ve güvenlik kuralları taşır. Fiyat asla maliyetin altına düşmez; şüphe varsa satış durur. Bu kurallar testlerle denetlenir.

Commit sayısı etkinliği ölçer, değeri ölçmez. Bu sayfa emeği göstermek içindir, ürünün ne kadar iyi olduğunu kanıtlamak için değil.

## Bu sayfada ne yok

- Kaynak kod yok.
- Dosya, sınıf, tablo ya da komut adı yok.
- Müşteri verisi yok. README'deki tüm ekranlar demo veriyle hazırlandı.
