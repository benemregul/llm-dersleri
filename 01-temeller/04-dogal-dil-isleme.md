# 1.4 Doğal dil işleme (NLP)

**Doğal dil işleme** (*Natural Language Processing*, NLP), bilgisayarın insan dilini anlamaya ve üretmeye çalıştığı alandır. Çeviri, duygu analizi ve sohbet botu bu alandadır.

LLM’ler modern NLP’nin büyük modelleridir. Bu ders, onlardan önceki temel taşları anlatır. Eski yöntemler hâlâ veri temizliği ve arama işlerinde kullanılır.

## Öğrenme hedefleri

- Metni modele hazırlamanın temel adımlarını saymak
- Kelime torbası, TF-IDF ve n-gram farkını bilmek
- Kelime gömmenin “anlamı koordinata çevirmek” olduğunu görmek
- RNN, LSTM ve GRU’nun neden dizi için tasarlandığını anlamak

## Metin ön işleme

Ham metin dağınıktır. Sık adımlar:

- **Jetonlama** (*tokenization*): metni kelime, alt kelime veya cümleye bölmek.
- **Kök bulma** (*stemming*): kelimeyi kaba bir köke indirmek. “koşuyor” → “koş” gibi; bazen bozar.
- **Lemmatizasyon** (*lemmatization*): sözlük kökünü, bağlamı da düşünerek bulmak.
- **Durak kelime silme** (*stop word removal*): “ve, bir, bu” gibi sık ama zayıf kelimeleri atmak. Her işte doğru değildir.

Analoji: Yemek yapmadan önce sebzeyi yıkamak. Model, kirli metinden de öğrenir; gürültüyü de öğrenir.

## Özellik çıkarma

Klasik modeller yazıyı doğrudan yemez. Yazıyı sayıya çevirmek gerekir.

- **Kelime torbası** (*Bag-of-Words*, BoW): cümlede hangi kelime kaç kez geçti? Sıra kaybolur.
- **TF-IDF**: bir kelime bu belgede sık, tüm belgelerde seyrekse daha önemlidir.
- **n-gram**: tek kelime yerine “makine öğrenmesi” gibi yan yana parçalar.

## Kelime gömmeleri

**Kelime gömme** (*word embedding*), her kelimeyi bir sayı vektörüne çevirir. Anlamı yakın kelimeler, haritada birbirine yakın durur.

Sık adlar: **Word2Vec**, **GloVe**, **FastText**.

Analoji: Şehirleri enlem-boylam ile yazmak. “Ankara” ile “İstanbul” yakın, “Ankara” ile “muz” uzak durur. Gömme de kelimeler için böyle bir haritadır.

## Tekrarlayan sinir ağları

**RNN** (*Recurrent Neural Network*), sırayla gelen veriyi işler. Bir önceki adımın özetini bir sonrakine taşır.

Uzun cümlede eski bilgi kaybolabilir. **LSTM** ve **GRU**, bu uzun bağı daha iyi tutmak için kapılar kullanır.

Bugünkü LLM’ler çoğunlukla Transformer kullanır. Yine de RNN fikri, “sıra ve bellek” problemini anlamak için yararlıdır.

## Mini alıştırma

1. “Kediler minderde uyuyor” cümlesini kelimelere böl.
2. BoW neden kelime sırasını kaybeder?
3. LSTM’yi “not defteri tutan bir okur” diye anlat.

## Öz kontrol

- Jetonlama neden ilk adımdır?
- Gömme, TF-IDF’ten nasıl farklıdır?
- RNN neden düz bir MLP’den farklıdır?

## Kaynaklar

### [Lena Voita — Word Embeddings](https://lena-voita.github.io/nlp_course/word_embeddings.html)

- **Ne öğretir:** Kelime gömmeyi yeni başlayan dilinde, görsellerle.
- **Kime uygun:** Gömme fikrini ilk kez duyanlara.
- **Neden bakmalısın:** LLM’deki jeton vektörlerinin atası bu fikirdir.

### [Real Python — NLP with spaCy](https://realpython.com/natural-language-processing-spacy-python/)

- **Ne öğretir:** spaCy kütüphanesiyle Python’da NLP işleri.
- **Kime uygun:** Metni kodla parçalamak ve etiketlemek isteyenlere.
- **Neden bakmalısın:** Ön işleme adımlarını çalışan bir araçta görürsün.

### [Kaggle — NLP Guide](https://www.kaggle.com/learn-guide/natural-language-processing)

- **Ne öğretir:** Python’da uygulamalı NLP defterleri ve kısa kaynaklar.
- **Kime uygun:** Okumak kadar denemek isteyenlere.
- **Neden bakmalısın:** Küçük veri üzerinde el alışkanlığı kazandırır.

### [Jay Alammar — The Illustrated Word2Vec](https://jalammar.github.io/illustrated-word2vec/)

- **Ne öğretir:** Word2Vec mimarisini çizimlerle.
- **Kime uygun:** “Bu model kelimeyi nasıl öğreniyor?” diye soranlara.
- **Neden bakmalısın:** Gömme eğitiminin içini sade resimlerle açar.

### [Jake Tae — PyTorch RNN from Scratch](https://jaketae.github.io/study/pytorch-rnn/)

- **Ne öğretir:** RNN, LSTM ve GRU’yu PyTorch’ta sade kodla.
- **Kime uygun:** Küçük bir dizi modeli yazmak isteyenlere.
- **Neden bakmalısın:** Bellek fikrini kod satırında görmeni sağlar.

### [colah’s blog — Understanding LSTM Networks](https://colah.github.io/posts/2015-08-Understanding-LSTMs/)

- **Ne öğretir:** LSTM’nin kapılarını daha teorik ama çok bilinen bir yazıyla.
- **Kime uygun:** RNN kodundan sonra “neden işe yarıyor?” diye soranlara.
- **Neden bakmalısın:** Uzun bağımlılık problemini netleştirir.

Temeller bitti. Devam: [LLM Bilimcisi](../02-llm-bilimcisi/README.md)
