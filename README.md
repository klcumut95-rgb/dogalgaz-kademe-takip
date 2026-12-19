# Doğalgaz Kademe Takip · 81 il

BOTAŞ'ın 4 Nisan 2026'da başlattığı **kademeli doğalgaz tarifesi** için basit, tek dosyalık bir takip uygulaması.
Sayaçtaki endeksi her gün girersin; uygulama dönem başı endeksini düşer, tüketimini aylık Kademe-1 limitiyle karşılaştırır ve limite ne kadar kaldığını gösterir.

## Özellikler
- Günlük endeks girişi, kalan m³ ve günlük "hakkın"
- Son 7 güne göre ay sonu tahmini ve tahmini fatura (Kademe-1 / Kademe-2)
- **Fatura dönemi modu:** sayaç okumasını işaretlersin, dönemler okumadan okumaya otomatik ilerler
- İki aya yayılan dönemde her ay payının BOTAŞ yöntemiyle (günlük limit × gün) ayrı ayrı değerlendirilmesi
- Kümülatif tüketim grafiği
- 81 ilin BOTAŞ limitleri hazır gelir: ilini seç, kalanı takip et
- Veriler yalnızca tarayıcında (localStorage) tutulur; JSON yedekle / geri yükle
- İnternet, kurulum ya da sunucu gerektirmez

## Kullanım
Telefondan ya da bilgisayardan aç: https://klcumut95-rgb.github.io/dogalgaz-kademe-takip/

### Uygulama olarak yükle
- **Android / Chrome / Edge:** Sayfadaki **📲 Yükle** düğmesine bas (ya da tarayıcı menüsünden *Uygulamayı yükle*).
- **iPhone / iPad:** Safari'de **Paylaş → Ana Ekrana Ekle**.
- **Bilgisayar (Chrome / Edge):** Adres çubuğundaki yükle simgesine tıkla.

Yüklendikten sonra kendi simgesiyle açılır ve internet olmadan da çalışır.

Ya da `index.html` dosyasını indirip çift tıkla. Hep aynı tarayıcıyla aç ve ara sıra **Yedekle** düğmesiyle yedek al.

## Limitler (81 il)
81 ilin 12 aylık Kademe-1 limitleri uygulamanın içinde gelir. İlk açılışta ilini seçersin, sonra üstteki listeden istediğin zaman değiştirebilirsin.

Kaynak: BOTAŞ'ın resmi tabloları.
- Ocak–ekim: [4 Nisan 2026 tablosu](https://www.botas.gov.tr/uploads/dosyaYoneticisi/325499-kfu_limitler.pdf)
- Kasım–aralık: [30 Ekim 2026 güncellemesi](https://www.botas.gov.tr/uploads/dosyaYoneticisi/188939-aylik-tuketim-limitleri1.pdf)

BOTAŞ bazı ilçelere il merkezinden farklı limit uyguluyor. Böyle bir ilçedeysen ya da BOTAŞ limitleri güncellerse, değerleri Ayarlar'dan değiştirebilirsin. Varsayılan birim fiyatlar (17,88 / 26,73 TL/m³, vergiler dahil) İzmir için basında yer alan yaklaşık değerlerdir; dağıtım bedeli il ile değiştiği için faturandaki fiyatları yazman önerilir.

> Uyarı: Bu uygulama resmi değildir; hesaplar tahminidir. Kesin tutar için dağıtım şirketinin faturasına bakın.

## Lisans
MIT
