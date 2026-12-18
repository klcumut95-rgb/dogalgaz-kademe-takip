# Doğalgaz Kademe Takip · İzmir

BOTAŞ'ın 4 Nisan 2026'da başlattığı **kademeli doğalgaz tarifesi** için basit, tek dosyalık bir takip uygulaması.
Sayaçtaki endeksi her gün girersin; uygulama dönem başı endeksini düşer, tüketimini aylık Kademe-1 limitiyle karşılaştırır ve limite ne kadar kaldığını gösterir.

## Özellikler
- Günlük endeks girişi, kalan m³ ve günlük "hakkın"
- Son 7 güne göre ay sonu tahmini ve tahmini fatura (Kademe-1 / Kademe-2)
- **Fatura dönemi modu:** sayaç okumasını işaretlersin, dönemler okumadan okumaya otomatik ilerler
- İki aya yayılan dönemde her ay payının BOTAŞ yöntemiyle (günlük limit × gün) ayrı ayrı değerlendirilmesi
- Kümülatif tüketim grafiği
- İzmir 2026 aylık limitleri hazır gelir; limitler ve birim fiyatlar ayarlardan değiştirilebilir (başka iller için de kullanılabilir)
- Veriler yalnızca tarayıcında (localStorage) tutulur; JSON yedekle / geri yükle
- İnternet, kurulum ya da sunucu gerektirmez

## Kullanım
`index.html` dosyasını indirip çift tıkla. Hep aynı tarayıcıyla aç ve ara sıra **Yedekle** düğmesiyle yedek al.

## Varsayılan İzmir limitleri (Sm³, BOTAŞ 2026)
| Oca | Şub | Mar | Nis | May | Haz | Tem | Ağu | Eyl | Eki | Kas | Ara |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 276,68 | 308,75 | 257,97 | 157,90 | 66,10 | 26,81 | 19,09 | 17,71 | 18,92 | 25,11 | 67,97 | 196,23 |

Kasım ve aralık değerleri BOTAŞ'ın 30 Ekim 2026 güncellemesinden alınmıştır. Varsayılan birim fiyatlar (17,88 / 26,73 TL/m³, vergiler dahil) basında yer alan yaklaşık değerlerdir.

> Uyarı: Bu uygulama resmi değildir; hesaplar tahminidir. Kesin tutar için dağıtım şirketinin faturasına bakın.

## Lisans
MIT
