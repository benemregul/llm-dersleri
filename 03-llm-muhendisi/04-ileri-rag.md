# 3.4 İleri RAG

Gerçek uygulamalar bazen düz “parça getir, cevapla” hattından fazlasını ister. Veri SQL tablosunda olabilir. Modelin bir araç seçmesi gerekebilir. Gelen belgeler de son kez elden geçirilmelidir.

Bu ders, temel RAG’in üstüne dört fikir ekler.

## Öğrenme hedefleri

- Sorgu kurmanın neden gerektiğini anlamak
- Araç kullanan ajan ile düz RAG’i ayırmak
- Yeniden sıralamanın ne kazandırdığını görmek
- DSPy’nin istemi elle kurcalamak yerine ölçerek iyileştirdiğini bilmek

## Sorgu kurma

**Sorgu kurma** (*query construction*): kullanıcının cümlesini, verinin diline çevirmek.

- tablo için **SQL**
- çizge için **Cypher**
- belge deposu için üst veri süzgeci

Analoji: Kütüphaneciye “şu konuda bir şey var mı?” demek yerine, doğru raf kodunu yazmak.

## Araçlar

**Ajan**, cevabı bulmak için uygun aracı seçer. Araç basit olabilir: arama, Wikipedia. Daha ağır da olabilir: Python yorumlayıcı, iş takip sistemi.

Düz RAG belge getirir. Araçlı sistem, gerekirse hesap yapar veya canlı veri okur.

## Son işleme

Getirilen belgeler modele verilmeden önce işlenebilir:

- **yeniden sıralama** (*re-ranking*): ilk aramayı daha dikkatli bir modelle düzeltmek
- **[RAG-fusion](https://github.com/Raudaschl/rag-fusion)**: birden fazla sorgu üretip sonuçları birleştirmek
- **sınıflama**: ilgisiz parçayı elemek

Amaç, bağlama daha ilgili ve daha çeşitli parça koymaktır.

## LLM’leri programlamak

[DSPy](https://github.com/stanfordnlp/dspy), istemi ve bazı ayarları otomatik ölçüme göre iyileştirir. Sen görevi ve başarı ölçütünü yazarsın. Çerçeve, daha iyi istem veya örnek arar.

Bu, “istemi gece yarısı elle değiştirmek” yerine küçük bir deney döngüsü kurmaktır.

## Mini alıştırma

1. “Geçen ay en çok satan ürün hangisi?” sorusu neden SQL isteyebilir?
2. Re-ranking neden ilk aramadan sonra gelir?
3. DSPy için bir başarı ölçütü yaz: örneğin “cevap belgede geçiyor mu?”

## Öz kontrol

- Query construction neyi çevirir?
- Tool kullanmak RAG’i nasıl genişletir?
- RAG-fusion neden birden fazla sorgu üretir?

## Kaynaklar

### [RAG-fusion](https://github.com/Raudaschl/rag-fusion)

- **Ne öğretir:** Birden fazla sorgu ile getirip sonuçları birleştirme.
- **Kime uygun:** Tek sorguyla kaçan belgeleri yakalamak isteyenlere.
- **Neden bakmalısın:** Kullanıcının ilk cümlesi her zaman en iyi arama değildir.

### [DSPy](https://github.com/stanfordnlp/dspy)

- **Ne öğretir:** LLM hattını program gibi yazıp ölçerek iyileştirme.
- **Kime uygun:** İstem mühendisliğini daha sistemli yapmak isteyenlere.
- **Neden bakmalısın:** “Biraz daha kibar yaz” yerine ölçülebilir bir döngü kurar.

### [LangChain — Query Construction](https://blog.langchain.dev/query-construction/)

- **Ne öğretir:** Farklı sorgu kurma türleri.
- **Kime uygun:** Yapılandırılmış veriye bağlanacak uygulamalar için.
- **Neden bakmalısın:** Her sorunun vektör araması olmadığını gösterir.

### [LangChain — SQL](https://python.langchain.com/docs/tutorials/sql_qa/)

- **Ne öğretir:** LLM ile SQL veritabanına soru sorma; gerekirse SQL ajanı.
- **Kime uygun:** Tablo verisi olan ekiplere.
- **Neden bakmalısın:** Metin belgesi dışındaki RAG’i somutlar.

### [Pinecone — LLM agents](https://www.pinecone.io/learn/series/langchain/langchain-agents/)

- **Ne öğretir:** Ajan ve araç türlerine giriş.
- **Kime uygun:** RAG’den ajanlara geçenlere.
- **Neden bakmalısın:** Aracın ne olduğunu ürün dilinde anlatır.

### [LLM Powered Autonomous Agents — Lilian Weng](https://lilianweng.github.io/posts/2023-06-23-agent/)

- **Ne öğretir:** LLM ajanlarını daha teorik bir bakışla.
- **Kime uygun:** Araç çağrısının arkasındaki planlama fikrini merak edenlere.
- **Neden bakmalısın:** Ajanı yalnızca “fonksiyon çağıran bot” olmaktan çıkarır.

### [LangChain — OpenAI RAG](https://blog.langchain.dev/applying-openai-rag/)

- **Ne öğretir:** OpenAI tarafında kullanılan RAG stratejileri ve son işleme.
- **Kime uygun:** Üretim RAG’inde son adımı merak edenlere.
- **Neden bakmalısın:** Getirmenin bitiş çizgisi olmadığını gösterir.

### [DSPy in 8 Steps](https://dspy-docs.vercel.app/docs/building-blocks/solving_your_task)

- **Ne öğretir:** DSPy ile bir işi çözmenin sekiz adımı: imza, modül, ölçüt, eniyileyici.
- **Kime uygun:** DSPy’ye kısa bir kapı arayanlara.
- **Neden bakmalısın:** Çerçevenin parçalarını sıraya koyar.
- **Not:** Bu adres yeni belgelerde 404’e düşüyor. Güncel giriş için [DSPy öğrenme sayfasına](https://dspy.ai/learn/) bak. Orijinal bağlantı korunmuştur.

Sonraki ders: [Ajanlar](05-ajanlar.md)
