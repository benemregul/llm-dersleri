# 1.3 Sinir ağları

**Sinir ağı** (*neural network*), birbirine bağlı küçük hesap birimlerinden oluşan bir modeldir. Adı biyolojiden gelir, ama içeride olan şey sayı çarpımı ve basit bir eşik fonksiyonudur.

LLM’ler de çok büyük sinir ağlarıdır. Bu ders, o büyük yapının küçük halini anlatır.

## Öğrenme hedefleri

- Katman, ağırlık, sapma ve aktivasyonu ayırmak
- Geri yayılımın hatayı geriye doğru dağıttığını anlamak
- Aşırı öğrenmeyi tanımak ve birkaç önlemi saymak
- Çok katmanlı algılayıcının (MLP) ne olduğunu bilmek

## Temeller

Bir sinir ağında sık geçen parçalar:

- **Katman** (*layer*): aynı işi yapan birimlerin sırası. Girdi katmanı veriyi alır, gizli katmanlar dönüştürür, çıktı katmanı tahmin üretir.
- **Ağırlık** (*weight*): bir bağlantının gücü. Eğitim bunları değiştirir.
- **Sapma** (*bias*): birime eklenen sabit kaydırma. Eşiği ayarlamaya yarar.
- **Aktivasyon** (*activation function*): birimin çıktısını büken fonksiyon. **Sigmoid**, **tanh** ve **ReLU** sık geçer. ReLU, negatif sayıyı sıfırlar; basit olduğu için çok kullanılır.

Analoji: Bir jüri düşün. Her üye kanıta farklı ağırlık verir. Aktivasyon, “bu kadar puan yeter mi?” eşiğidir.

## Eğitim ve eniyileme

Eğitim şöyle döner:

1. Model bir tahmin yapar.
2. **Kayıp fonksiyonu** (*loss function*) tahminin ne kadar yanlış olduğunu ölçer. Sayı tahmini için **MSE** (ortalama kare hata), sınıf için **çapraz entropi** (*cross-entropy*) sık kullanılır.
3. **Geri yayılım** (*backpropagation*), bu hatayı katman katman geriye taşır.
4. **Eniyileyici** (*optimizer*) ağırlıkları günceller: **gradyan inişi**, **SGD**, **RMSprop**, **Adam**.

Analoji: Ok atıyorsun. Hedefi kaçırınca “biraz sola” diye düzeltirsin. Kayıp, ıskalama miktarıdır. Eniyileyici, düzeltme kuralıdır.

## Aşırı öğrenme

**Aşırı öğrenme** (*overfitting*): model eğitim örneklerini ezberler, yeni örnekte kötü kalır.

Önlemler (**düzenlileştirme**, *regularization*):

- **Dropout**: eğitimde bazı birimleri rastgele kapatmak. Model tek bir yola aşırı güvenmesin diye.
- **L1 / L2**: büyük ağırlıklara ceza vermek.
- **Erken durdurma** (*early stopping*): doğrulama hatası kötüleşince eğitimi kesmek.
- **Veri artırma** (*data augmentation*): örneği biraz değiştirerek çoğaltmak.

## MLP kurmak

**MLP** (*multilayer perceptron*), tam bağlı bir sinir ağıdır. Her birim, önceki katmanın tüm birimlerine bağlıdır.

Kaynak kurs, bunu **PyTorch** ile kurmayı önerir. PyTorch, sinir ağı yazmak için yaygın bir Python kütüphanesidir.

İlk hedefin büyük bir LLM yazmak değildir. Küçük bir MLP ile “girdi → katman → kayıp → güncelleme” döngüsünü görmektir.

## Mini alıştırma

1. ReLU’nun `max(0, x)` olduğunu kullanarak `x = -3` ve `x = 5` için çıktıyı yaz.
2. Eğitim hatası düşerken test hatası yükseliyorsa ne oluyordur?
3. Dropout’u “sınavda kopya kâğıdını gizlemek” yerine kendi analojinle anlat.

## Öz kontrol

- Ağırlık ile aktivasyon arasındaki fark nedir?
- Geri yayılım neyi geriye taşır?
- Neden yalnızca eğitim skoruna bakmak yetmez?

## Kaynaklar

### [3Blue1Brown — But what is a Neural Network?](https://www.youtube.com/watch?v=aircAruvnKk)

- **Ne öğretir:** Sinir ağının ne olduğunu sezgisel ve görsel anlatır.
- **Kime uygun:** Konuya ilk kez bakan herkese.
- **Neden bakmalısın:** Formülden önce resmi görürsen sonraki dersler daha kolay gelir.

### [freeCodeCamp — Deep Learning Crash Course](https://www.youtube.com/watch?v=VyWAvY2CF9c)

- **Ne öğretir:** Derin öğrenmenin önemli kavramlarını sıkı bir özette toplar.
- **Kime uygun:** Temeli hızlıca taramak isteyenlere.
- **Neden bakmalısın:** Dağınık konuları tek oturuşta bağlar.

### [Fast.ai — Practical Deep Learning](https://course.fast.ai/)

- **Ne öğretir:** Kod yazabilen kişilere uygulamalı derin öğrenme.
- **Kime uygun:** Önce çalışan model, sonra teori isteyenlere.
- **Neden bakmalısın:** Ücretsizdir ve “hemen dene” yaklaşımı vardır.

### [Patrick Loeber — PyTorch Tutorials](https://www.youtube.com/playlist?list=PLqnslRFeH2UrcDBWF5mfPGpqQDSta6VK4)

- **Ne öğretir:** PyTorch’u sıfırdan, küçük örneklerle.
- **Kime uygun:** İlk sinir ağı kodunu yazmak isteyenlere.
- **Neden bakmalısın:** MLP fikrini gerçek kodda görmeni sağlar.

Sonraki ders: [Doğal dil işleme](04-dogal-dil-isleme.md)
