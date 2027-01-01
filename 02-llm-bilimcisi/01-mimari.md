# 2.1 LLM mimarisi

Modern bir LLM’nin içini satır satır bilmek şart değildir. Şu dört adımı bilmek yeter:

1. Metin sayıya çevrilir (**jetonlama**).
2. Bu sayılar katmanlardan geçer. Asıl işi **dikkat** (*attention*) yapar.
3. Model, sıradaki jeton için bir olasılık listesi üretir.
4. Bir **örnekleme** kuralı, listeden bir jeton seçer. Bu, yeni metin olur.

![Bir LLM cevabı nasıl üretir](../assets/transformer-akis.svg)

```mermaid
flowchart LR
  T[Metin] --> J[Jetonlar]
  J --> D[Dikkat katmanları]
  D --> O[Olasılık listesi]
  O --> S[Seçilen jeton]
  S --> T2[Yeni metin]
```

## Öğrenme hedefleri

- Kodlayıcı-kod çözücü yapı ile yalnızca kod çözücü yapıyı ayırmak
- Jetonlamanın model kalitesini neden etkilediğini görmek
- Öz dikkati “hangi kelime hangisine bakıyor?” diye anlatmak
- Açgözlü arama ile sıcaklık örneklemesini karşılaştırmak

## Mimariye genel bakış

İlk **Transformer** modelleri çoğu zaman iki parçalıydı:

- **Kodlayıcı** (*encoder*): girdiyi okur ve özetler.
- **Kod çözücü** (*decoder*): bu özete bakarak çıktı üretir. Çeviri için uygundur.

Bugünkü sohbet LLM’lerinin çoğu **yalnızca kod çözücü** (*decoder-only*) yapıdadır. GPT ailesi böyledir. Model, gördüğü jetonlardan sonra geleni tahmin eder. Buna **nedensel dil modeli** de denir: geleceği görmez, yalnızca geçmişe bakar.

## Jetonlama

Model harf yemez. Metin önce **jeton** (*token*) denen parçalara bölünür. Her jeton bir numaradır.

Jeton bazen bir kelime, bazen kelimenin bir parçasıdır. Türkçe gibi eklemeli dillerde bir kelime birkaç jetona bölünebilir. Bu, bağlam penceresini daha çabuk doldurur.

Jetonlama kalitesi şunları etkiler:

- aynı cümlenin kaç adıma sığdığı
- nadir kelimelerin nasıl temsil edildiği
- modelin çıktı kalitesi ve maliyeti

## Dikkat mekanizması

**Dikkat** (*attention*), bir jetonun diğer jetonlara ne kadar bakacağını hesaplar.

**Öz dikkat** (*self-attention*): cümle kendi içine bakar. “O kitabı rafa koydu, çünkü **o** ağırdı” cümlesinde “o” zamiri kitaba bağlanır. Dikkat, bu bağı kurmaya yarar.

Uzun metinde eski kelimeler unutulmasın diye dikkat, uzak jetonları da hesaba katar. Transformer’ı güçlü kılan şey budur.

## Örnekleme teknikleri

Model her adımda bir olasılık listesi verir. Metin, bu listeden seçim yapılarak uzar.

- **Açgözlü arama** (*greedy search*): her seferinde en olası jetonu seç. Kararlıdır, bazen sıkıcıdır.
- **Işın arama** (*beam search*): birkaç aday cümleyi birlikte yürütür. Çeviride sık kullanılır.
- **Sıcaklık** (*temperature*): listeyi sivriltir veya yayar. Düşük sıcaklık daha emin, yüksek sıcaklık daha çeşitli cevap verir.
- **Çekirdek örnekleme** (*nucleus / top-p sampling*): olasılığı yüksek küçük bir grup içinden seçer. Çok saçma kuyruğu keser.

## Mini alıştırma

1. “Yapay zekâ öğreniyorum” cümlesini sen nasıl jetonlara bölerdin?
2. Sıcaklığı çok yükseltirsen cevap nasıl değişir?
3. Öz dikkati, sınıfta not alırken kime baktığın üzerinden anlat.

## Öz kontrol

- Decoder-only model neden sohbet için uygundur?
- Jeton ile kelime aynı şey midir?
- Beam search ile greedy search farkı nedir?

## Kaynaklar

### [3Blue1Brown — Visual intro to Transformers](https://www.youtube.com/watch?v=wjZofJX0v4M)

- **Ne öğretir:** Transformer’ı görsel ve yavaş bir dille tanıtır.
- **Kime uygun:** Mimariye ilk kez bakanlara.
- **Neden bakmalısın:** Dikkat fikrini formülden önce resimde görürsün.

### [Brendan Bycroft — LLM Visualization](https://bbycroft.net/llm)

- **Ne öğretir:** Küçük bir LLM’nin içini 3 boyutlu ve etkileşimli gösterir.
- **Kime uygun:** Katmanları “içinde yürüyerek” görmek isteyenlere.
- **Neden bakmalısın:** Soyut kutu diyagramını somut hale getirir.

### [Andrej Karpathy — nanoGPT](https://www.youtube.com/watch?v=kCc8FmEb1nY)

- **Ne öğretir:** GPT’yi sıfırdan, yaklaşık 2 saatte yeniden kurmayı. Programcılar içindir.
- **Kime uygun:** Python bilen ve modeli kodda görmek isteyenlere.
- **Neden bakmalısın:** Mimariyi slayttan çıkarıp çalışan koda indirir.

### [Andrej Karpathy — tokenization](https://www.youtube.com/watch?v=zduSFxRajkE)

- **Ne öğretir:** Jetonlamanın neden zor ve önemli olduğunu.
- **Kime uygun:** “Model neden bazı kelimeleri garip böler?” diye soranlara.
- **Neden bakmalısın:** Jeton seçiminin maliyet ve kaliteye etkisini gösterir.

### [Lilian Weng — Attention? Attention!](https://lilianweng.github.io/posts/2018-06-24-attention/)

- **Ne öğretir:** Dikkatin neden ortaya çıktığını tarihsel bir bakışla.
- **Kime uygun:** Transformer öncesini de merak edenlere.
- **Neden bakmalısın:** Dikkatin hangi sorunu çözdüğünü netleştirir.

### [Maxime Labonne — Decoding Strategies in LLMs](https://mlabonne.github.io/blog/posts/2023-06-07-Decoding_strategies.html)

- **Ne öğretir:** Metin üretme stratejilerini kod ve görselle.
- **Kime uygun:** Sıcaklık, top-p ve ışın aramayı denemek isteyenlere.
- **Neden bakmalısın:** Aynı modelin farklı seçim kurallarıyla nasıl değiştiğini gösterir.

Aynı konunun defter bağlantısı için [defterler sayfasına](../04-defterler-ve-araclar/README.md) bak. Not: defter listesindeki makale adresi [2022 tarihli yoldur](https://mlabonne.github.io/blog/posts/2022-06-07-Decoding_strategies.html); kaynak kurs her iki yolu da kullanır.

Sonraki ders: [Ön eğitim](02-on-egitim.md)
