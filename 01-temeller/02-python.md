# 1.2 Makine öğrenmesi için Python

Python, okunması kolay bir programlama dilidir. Makine öğrenmesinde yaygındır çünkü hazır veri ve model kütüphaneleri çoktur.

Bu derste amaç “Python uzmanı olmak” değildir. Amaç, bir veri dosyasını açıp bakabilmek ve basit bir modelin ne yaptığını kodda izleyebilmektir.

## Öğrenme hedefleri

- Temel Python sözdizimini tanımak
- NumPy, Pandas, Matplotlib’in ne işe yaradığını ayırmak
- Veriyi eğitime hazırlamanın neden şart olduğunu görmek
- Scikit-learn ile birkaç klasik algoritmanın adını bilmek

## Python temelleri

Bilmen gereken çekirdek:

- değişken, liste, sözlük
- koşul ve döngü
- fonksiyon
- hata yakalama
- sınıf ve nesne (*object-oriented programming*): ilgili veri ve işi bir arada tutmak

Analoji: Python, mutfak tarifi gibidir. Adımlar net yazılırsa başkası da aynı yemeği yapabilir.

## Veri bilimi kütüphaneleri

- **NumPy**: hızlı sayı dizileri. Vektör ve matris işlemleri burada yapılır.
- **Pandas**: tablo. Excel gibi düşün; satır ve sütun vardır.
- **Matplotlib** ve **Seaborn**: grafik. Veriye bakmadan model kurmak, karanlıkta yürümektir.

## Veri ön işleme

Model, kirli veriden de bir şey öğrenir; çoğu zaman yanlış şey öğrenir.

- **Ölçekleme ve normalizasyon**: sayıları benzer aralığa çekmek. Boy (170) ile yaş (0.3 gibi bir oran) aynı modele girince büyük sayı diğerini ezer.
- **Eksik veri**: boş hücreyi silmek veya doldurmak.
- **Aykırı değer**: diğerlerinden çok sapan nokta. Bazen hata, bazen önemli olaydır.
- **Kategorik kodlama**: “kırmızı / mavi” gibi yazıyı sayıya çevirmek.
- **Bölme**: veriyi **eğitim**, **doğrulama** ve **test** diye ayırmak. Model sınav sorusunu önceden görmemelidir.

## Makine öğrenmesi kütüphaneleri

**Scikit-learn**, klasik algoritmalar için hazır bir kutudur.

Sık geçen adlar:

- **Doğrusal regresyon**: sayı tahmin etmek (ev fiyatı gibi).
- **Lojistik regresyon**: evet/hayır gibi sınıf tahmini.
- **Karar ağacı** ve **rastgele orman**: soru-cevap dallarıyla karar.
- **k-en yakın komşu (K-NN)**: yeni örneği, en benzediği eski örneklere bakarak etiketlemek.
- **K-means**: etiketsiz veriyi gruplara ayırmak.
- **PCA** ve **t-SNE**: çok boyutlu veriyi 2 boyuta indirip çizmek.

LLM’ler bu klasik modellerin yerine geçmez; çoğu zaman onların üstüne kurulur. Önce küçük bir tablo modelini anlamak, büyük modeli anlamayı kolaylaştırır.

## Mini alıştırma

1. Bir CSV dosyasını Pandas ile açmayı hayal et. İlk bakacağın üç şey ne olur?
2. Eğitim ve test kümesini neden karıştırmamalısın?
3. PCA’yı “kalabalık bir odayı yukarıdan fotoğraflamak” diye anlat.

## Öz kontrol

- NumPy ile Pandas arasındaki fark nedir?
- Normalizasyon neden gerekir?
- Gözetimli ve gözetimsiz öğrenme ne demektir?

## Kaynaklar

### [Real Python](https://realpython.com/)

- **Ne öğretir:** Python için başlangıçtan ileri düzeye makale ve dersler.
- **Kime uygun:** Bir konuyu kısa yazıyla öğrenmek isteyenlere.
- **Neden bakmalısın:** Takıldığın sözdizimi veya kütüphane için güvenilir bir başvuru yeridir.

### [freeCodeCamp — Learn Python](https://www.youtube.com/watch?v=rfscVS0vtbw)

- **Ne öğretir:** Python’un çekirdek konularını tek uzun videoda tanıtır.
- **Kime uygun:** Hiç kod yazmamış veya uzun süre ara vermiş olanlara.
- **Neden bakmalısın:** Dağınık kısa videolar yerine tek bir omurga verir.

### [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/)

- **Ne öğretir:** NumPy, Pandas, Matplotlib ve temel veri işini ücretsiz kitap olarak.
- **Kime uygun:** Okuyarak ve kodu kopyalayıp deneyerek öğrenenlere.
- **Neden bakmalısın:** Veri işinin standart araçlarını tek yerde toplar.

### [freeCodeCamp — Machine Learning for Everybody](https://youtu.be/i_LwzRVP7bg)

- **Ne öğretir:** Klasik makine öğrenmesi algoritmalarını uygulamalı tanıtır.
- **Kime uygun:** Teoriden önce “çalışan örnek” görmek isteyen yeni başlayanlara.
- **Neden bakmalısın:** Scikit-learn dünyasına yumuşak bir giriş sağlar.

### [Udacity — Intro to Machine Learning](https://www.udacity.com/course/intro-to-machine-learning--ud120)

- **Ne öğretir:** PCA dahil birkaç temel makine öğrenmesi kavramını ücretsiz kursta işler.
- **Kime uygun:** Video + kısa alıştırma isteyenlere.
- **Neden bakmalısın:** Boyut küçültme ve klasik modelleri düzenli bir sırayla verir.

Sonraki ders: [Sinir ağları](03-sinir-aglari.md)
