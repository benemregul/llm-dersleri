# 3.2 Vektör deposu kurmak

**RAG** (*Retrieval Augmented Generation*), modele cevap anında ilgili belge vermektir. Bunun ilk adımı **vektör deposu** kurmaktır.

İş şöyle akar: belgeler yüklenir, parçalanır, parçalar **gömme** (*embedding*) denen sayı vektörlerine çevrilir ve saklanır. Soru gelince en benzer parçalar geri çağrılır.

![RAG boru hattı](../assets/rag-boru-hatti.svg)

## Öğrenme hedefleri

- Belge yükleyicinin ne işe yaradığını bilmek
- Sabit karakter kesmek yerine neden başlığa göre bölmenin daha iyi olabileceğini görmek
- Gömme modelinin göreve göre seçilmesi gerektiğini anlamak
- Vektör veritabanının klasik tablodan farkını söylemek

## Belgeleri almak

**Belge yükleyici** (*document loader*), PDF, JSON, HTML, Markdown gibi biçimleri okuyan hazır sarmalayıcıdır. Bazıları GitHub, Reddit veya Drive gibi kaynaklardan da veri çeker.

İlk kural: kaynağı ve tarihi sakla. Sonra “bu cevap nereden geldi?” diye sorabilirsin.

## Belgeleri bölmek

**Metin bölücü** (*text splitter*), uzun belgeyi daha kısa parçalara ayırır.

Her *n* karakterde bir kesmek kolaydır, ama cümleyi ortadan bölebilir. Çoğu zaman başlığa göre veya özyinelemeli bölmek daha iyidir. Parçaya kaynak adı gibi **üst veri** (*metadata*) eklemek, sonra süzmeye yarar.

Analoji: Kalın bir kitabı tek lokmada yutmak yerine, anlamlı paragraflara ayırmak.

## Gömme modelleri

Gömme modeli, metni vektöre çevirir. Anlamı yakın metinler, uzayda birbirine yakın durur.

Göreve uygun model seçmek, anlamsal arama ve RAG kalitesini belirgin artırır. Genel bir model her dilde ve her alanda aynı iyi değildir. Türkçe belgeler için çok dilli veya Türkçe destekli bir gömme denemek gerekir.

## Vektör veritabanları

Vektör veritabanı, gömme vektörlerini saklar ve “bu soruya en benzer kayıtlar hangileri?” diye hızlı arar.

Kaynak kursta geçen adlar: [Chroma](https://www.trychroma.com/), [Pinecone](https://www.pinecone.io/), [Milvus](https://milvus.io/), [FAISS](https://faiss.ai/), [Annoy](https://github.com/spotify/annoy).

Klasik veritabanı “bu kimlik numarası” diye arar. Vektör deposu “bu anlama yakın” diye arar.

## Mini alıştırma

1. 10 sayfalık bir PDF’yi nasıl parçalardın?
2. Parçaya hangi üst veriyi eklerdin?
3. Anahtar kelime araması ile vektör araması arasındaki fark nedir?

## Öz kontrol

- Embedding neyi saklar?
- Chunk çok büyük olursa ne olur?
- Metadata neden işe yarar?

## Kaynaklar

### [Chroma](https://www.trychroma.com/)

- **Ne öğretir:** Geliştirici dostu bir vektör veritabanı.
- **Kime uygun:** İlk RAG denemesini yerelde yapmak isteyenlere.
- **Neden bakmalısın:** Kurulumu görece hafiftir.

### [Pinecone](https://www.pinecone.io/)

- **Ne öğretir:** Yönetilen vektör veritabanı hizmeti.
- **Kime uygun:** Sunucu işletmek istemeyen ekiplere.
- **Neden bakmalısın:** Ölçek ve işletme yükünü hizmete bırakır.

### [Milvus](https://milvus.io/)

- **Ne öğretir:** Açık kaynak, ölçeklenebilir vektör veritabanı.
- **Kime uygun:** Kendi altyapısında büyük arama kurmak isteyenlere.
- **Neden bakmalısın:** Yerel denemeden daha büyük kuruluma geçiş örneğidir.

### [FAISS](https://faiss.ai/)

- **Ne öğretir:** Benzerlik araması için verimli kütüphane.
- **Kime uygun:** Vektör aramanın motorunu anlamak isteyenlere.
- **Neden bakmalısın:** Birçok sistemin altında bu tür bir arama yatar.

### [Annoy](https://github.com/spotify/annoy)

- **Ne öğretir:** Yaklaşık en yakın komşu araması.
- **Kime uygun:** Daha küçük ve sade bir arama kütüphanesi arayanlara.
- **Neden bakmalısın:** “Yaklaşık ama hızlı” fikrini gösterir.

### [LangChain text splitters](https://python.langchain.com/docs/how_to/#text-splitters)

- **Ne öğretir:** LangChain içindeki bölücü türleri.
- **Kime uygun:** Parçalama kodunu hazır kullanmak isteyenlere.
- **Neden bakmalısın:** Başlık, karakter ve özyinelemeli bölmeyi karşılaştırır.

### [Sentence Transformers](https://www.sbert.net/)

- **Ne öğretir:** Gömme modelleri için yaygın kütüphane.
- **Kime uygun:** Kendi metnini vektöre çevirmek isteyenlere.
- **Neden bakmalısın:** RAG’in “anlamı sayıya çevir” adımının pratik kapısıdır.

### [MTEB Leaderboard](https://huggingface.co/spaces/mteb/leaderboard)

- **Ne öğretir:** Gömme modellerini görevlere göre karşılaştırma.
- **Kime uygun:** Hangi gömme modelini seçeceğini araştıranlara.
- **Neden bakmalısın:** “En ünlü model” yerine göreve bakmanı sağlar.

### [The Top 7 Vector Databases](https://www.datacamp.com/blog/the-top-5-vector-databases)

- **Ne öğretir:** Popüler vektör veritabanlarının karşılaştırması. Başlıkta 7 geçer, adres eski “top 5” yolunu korur.
- **Kime uygun:** Araç seçmeden önce harita isteyenlere.
- **Neden bakmalısın:** İsimleri yan yana görünce seçim kolaylaşır.

Sonraki ders: [RAG](03-rag.md)
