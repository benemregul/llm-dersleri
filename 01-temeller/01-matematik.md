# 1.1 Makine öğrenmesi için matematik

Makine öğrenmesi (*machine learning*), bilgisayarın örneklerden kural çıkarmasıdır. Bu kurallar sayı ile yazılır. Bu yüzden üç matematik dili gerekir: doğrusal cebir, kalkülüs, olasılık.

Hepsini üniversite düzeyinde bitirmek zorunda değilsin. LLM yolunda şu sezgi yeter: sayıları paketlemek, hatayı azaltmak, belirsizliği ölçmek.

## Öğrenme hedefleri

- Vektör ve matrisi günlük bir tablo gibi düşünebilmek
- Türevin “biraz değiştirince sonuç ne kadar değişir?” sorusu olduğunu görmek
- Olasılığın “emin değilim” durumunu sayıya döktüğünü anlamak

## Doğrusal cebir

**Doğrusal cebir** (*linear algebra*), sayı listeleri ve tablolarıyla işlem yapma dilidir.

- **Vektör** (*vector*): sıralı sayı listesi. Bir kelimenin anlamı, örneğin 768 sayıdan oluşan bir vektör olabilir. Bunu bir haritadaki koordinat gibi düşün.
- **Matris** (*matrix*): sayı tablosu. Bir katmanın ağırlıkları çoğu zaman matristir. Girdi vektörünü yeni bir vektöre çevirir.
- **Determinant, özdeğer, özvektör**: bir dönüşümün alanı nasıl büyüttüğünü ve hangi yönlerin bozulmadan kaldığını anlatır. PCA gibi boyut küçültmede karşına çıkar.
- **Vektör uzayı ve doğrusal dönüşüm**: noktaları döndürmek, uzatmak, yansıtmak. Sinir ağı katmanı da girdiyi dönüştürür.

Analoji: Bir tarifi ölçeklemek gibi. 2 kişilik tarifi 4 kişiye çıkarmak, sayıları aynı oranla çarpmaktır. Matris çarpımı da girdiyi yeni bir tarife çevirir.

## Kalkülüs

**Kalkülüs** (*calculus*), değişimi inceler.

- **Türev** (*derivative*): bir değeri azıcık değiştirince sonuç ne kadar değişir?
- **Gradyan** (*gradient*): birçok ayar aynı anda varken, hatayı en hızlı artıran yön. Eğitim, çoğu zaman bu yönün tersine küçük adım atar. Buna **gradyan inişi** (*gradient descent*) denir.
- **Limit, integral, seri**: sürekli değişimi ve birikimi anlatır. Derin öğrenmede gradyan kadar sık formül yazmazsın, ama “küçük değişim” fikri her yerdedir.
- **Çok değişkenli kalkülüs**: modelin milyonlarca ayarı vardır. Her ayar için ayrı türev düşünülür.

Analoji: Sisli bir tepedesin ve aşağı inmek istiyorsun. Ayağının altındaki eğime bakarsın. Eğim türevdir. Aşağı doğru küçük adım, öğrenmedir.

## Olasılık ve istatistik

Modeller kesin konuşmaz. “Bu kelime %70 ihtimalle ‘kedi’ olabilir” der.

- **Olasılık, rastgele değişken, dağılım**: belirsizliği tarif eder.
- **Beklenti, varyans, kovaryans, korelasyon**: ortalama, yayılım ve iki şeyin birlikte değişmesi.
- **Hipotez testi ve güven aralığı**: bir farkın şans mı, gerçek mi olduğunu sormaya yarar.
- **En çok olabilirlik** (*maximum likelihood*): gördüğün verilere en çok uyan ayarı seçmek.
- **Bayes çıkarımı**: yeni kanıt gelince inancını güncellemek.

Analoji: Hava durumu. “Yarın yağmur yağacak” yerine “%70 yağmur” demek, modelin çıktısına benzer.

## Mini alıştırma

1. Üç arkadaşının boyunu bir vektör olarak yaz.
2. Bir zarın 6 gelme olasılığını söyle. Bu kesin bilgi midir?
3. “Hata yüksekse ayarı biraz değiştir” cümlesini gradyan fikriyle kendi cümlenle anlat.

## Öz kontrol

- Vektör neden LLM’de bu kadar sık geçer?
- Gradyan inişi neden “ters yöne adım” atar?
- Model neden bazen tek bir kelime değil, bir olasılık listesi üretir?

## Kaynaklar

### [3Blue1Brown — The Essence of Linear Algebra](https://www.youtube.com/watch?v=fNk_zzaMoSs&list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)

- **Ne öğretir:** Vektör, matris ve dönüşümü ok, düzlem ve hareket olarak gösterir.
- **Kime uygun:** Formülden önce resim görmek isteyen yeni başlayanlara.
- **Neden bakmalısın:** LLM’deki gömme ve katman fikri, bu görsel sezgiyle daha kolay oturur.

### [StatQuest — Statistics Fundamentals](https://www.youtube.com/watch?v=qBigTkBLU6g&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9)

- **Ne öğretir:** Ortalama, varyans, dağılım gibi istatistik kavramlarını yavaş ve net anlatır.
- **Kime uygun:** İstatistiği ezber değil hikâye gibi öğrenmek isteyenlere.
- **Neden bakmalısın:** Model değerlendirme ve belirsizlik konuşurken bu dil gerekir.

### [Seeing Theory](https://seeing-theory.brown.edu/)

- **Ne öğretir:** Brown Üniversitesi’nin etkileşimli olasılık ve istatistik görselleri.
- **Kime uygun:** Kaydırarak, tıklayarak denemek isteyenlere.
- **Neden bakmalısın:** Dağılımı formül olarak değil, şekil olarak görmeni sağlar.

### [Immersive Linear Algebra](https://immersivemath.com/ila/learnmore.html)

- **Ne öğretir:** Doğrusal cebri etkileşimli şekillerle anlatan bir kitap/site.
- **Kime uygun:** Khan Academy’den sonra biraz daha derin görsel isteyenlere.
- **Neden bakmalısın:** Matris dönüşümünü “tablo çarpımı” olmaktan çıkarıp hareket haline getirir.

### [Khan Academy — Linear Algebra](https://www.khanacademy.org/math/linear-algebra)

- **Ne öğretir:** Vektör ve matrisin temel işlemlerini adım adım.
- **Kime uygun:** Sıfırdan başlayanlara.
- **Neden bakmalısın:** Kısa videolar ve alıştırmalarla eksiğini kapatırsın.

### [Khan Academy — Calculus](https://www.khanacademy.org/math/calculus-1)

- **Ne öğretir:** Limit, türev ve temel kalkülüs.
- **Kime uygun:** Türev fikri zayıf olanlara.
- **Neden bakmalısın:** Gradyan inişini anlamadan önce türevin ne olduğunu görmek gerekir.

### [Khan Academy — Probability and Statistics](https://www.khanacademy.org/math/statistics-probability)

- **Ne öğretir:** Olasılık ve istatistiği sade örneklerle.
- **Kime uygun:** Yeni başlayanlara.
- **Neden bakmalısın:** Modelin “olasılık dağıtır” davranışını anlamanın temelidir.

Sonraki ders: [Python](02-python.md)
