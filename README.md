# E-Ticaret Satış Verilerinin Analizi

## Projeye Genel Bakış

Bu proje, çevrimiçi perakende satış verilerini analiz ederek satış trendlerini, ürün performansını, müşteri satın alma davranışlarını ve ülkelere göre gelir dağılımını incelemeyi amaçlamaktadır.

Analiz, Python programlama dili ve veri analizi kütüphaneleri kullanılarak gerçekleştirilmiştir.

## Kullanılan Teknolojiler

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Veri Seti

- **Kaynak:** [UCI Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail)
- **Oluşturan:** Daqing Chen (2015)
- **DOI:** https://doi.org/10.24432/C5BW33
- **Lisans:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Gerçekleştirilen Analizler

- Veri keşfi ve temizleme
- Eksik değer analizi
- İptal edilen siparişlerin incelenmesi
- Aylık satış geliri analizi
- Gelire göre en yüksek performans gösteren 10 ürün
- Ülkelere göre satış geliri analizi
- Müşteri bazında gelir analizi
- Ortalama Sipariş Değeri (AOV)
- Tekrar satın alma analizi
- Sipariş tutarlarının dağılımı

## Temel Bulgular

- **Toplam satış geliri:** 10.666.684,54 £
- **Toplam sipariş sayısı:** 19.960
- **Tespit edilen müşteri sayısı:** 4.338
- **Tekrar satın alma oranı:** %65,58
- **En yüksek satış geliri elde edilen ay:** Kasım 2011
- **En yüksek satış gelirine sahip ülke:** Birleşik Krallık
- **Ortalama sipariş değeri:** 534,40 £

## Gösterilen Araçlar ve Beceriler

- Veri temizleme ve ön işleme
- Pandas ile veri manipülasyonu
- Gruplandırma ve toplulaştırma işlemleri
- Keşifsel Veri Analizi (EDA)
- İstatistiksel özetleme
- Veri görselleştirme
- İş odaklı veri yorumlama

## Nasıl Çalıştırılır

1. Veri setini [UCI deposundan](https://archive.ics.uci.edu/dataset/352/online+retail) indirin.
2. `Online Retail.xlsx` dosyasını proje klasörüne yerleştirin.
3. `e-ticaret_analizi.ipynb` dosyasını Jupyter Notebook kullanarak açın.
4. Not defteri hücrelerini sırasıyla çalıştırın.

## Analizin Sınırlılıkları

- Veri seti Aralık 2010 ile 9 Aralık 2011 arasındaki kayıtları içermektedir. Bu nedenle Aralık 2011 tam bir ayı temsil etmemektedir.
- CustomerID bilgisi eksik olan kayıtlar genel satış analizinde korunmuş, müşteri analizlerinde hariç tutulmuştur.
- Ürün maliyetleri bulunmadığı için hesaplanan değerler kârı değil, satış gelirini ifade etmektedir.
- Tekrar satın alma oranı, yalnızca veri setinde gözlemlenen dönemdeki müşteri davranışını göstermektedir.

## Yazar

Bağımsız eğitim portföy projesi.
