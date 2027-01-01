# 3.3 Getirme destekli üretim (RAG)

**RAG**, modelin cevabına, bir depodan çekilen ilgili belgeleri ekler. Amaç, ezbere dayalı uydurmayı azaltmak ve cevabı senin verine bağlamaktır.

RAG, modeli yeniden eğitmeden bilgi eklemenin yaygın yoludur. Analoji: kapalı kitap sınavı yerine açık kitap sınavı.

```mermaid
flowchart LR
  S[Soru] --> A[Arama]
  A --> P[İlgili parçalar]
  P --> M[LLM]
  S --> M
  M --> C[Cevap]
```

## Öğrenme hedefleri

- Orkestratörün neyi bağladığını bilmek
- Getiricinin yalnızca “en yakın vektör” olmadığını görmek
- Sohbet belleğinin bağlam penceresini nasıl doldurduğunu anlamak
- RAG’i hem arama hem cevap olarak ölçmek

## Orkestratörler

**Orkestratör**, LLM’yi araçlara ve verilere bağlayan çerçevedir. Sık adlar: [LangChain](https://python.langchain.com/docs/get_started/introduction), [LlamaIndex](https://docs.llamaindex.ai/en/stable/).

**Model Context Protocol (MCP)**, modellere veri ve bağlam vermek için ortak bir standarttır. Sağlayıcı değişse de aynı tür bağlantıyı kurmayı hedefler.

## Getiriciler

**Getirici** (*retriever*), soruya uygun parçaları bulur.

Kaliteyi artıran fikirler:

- **sorgu yeniden yazma**: kullanıcının kısa sorusunu aramaya daha uygun hale getirmek
- **HyDE / CoRAG** gibi üretici getiriciler: önce olası bir cevap veya ara belge üretip onunla aramak
- **çok vektörlü** ve **hibrit** arama: gömme ile anahtar kelimeyi birlikte kullanmak

Hibrit arama, hem “bu kelime geçiyor mu?” hem “bu anlam yakın mı?” diye bakar.

## Bellek

Sohbet botu önceki turları hatırlamak için geçmişi **bağlam penceresine** ekler. Pencere dolunca eski turlar düşer.

Belleği iyileştirmek için:

- küçük bir modelle özetlemek
- geçmişi vektör deposuna koyup RAG ile çağırmak

## Değerlendirme

İki sahne ayrı ölçülür:

- **getirme**: gelen bağlam gerçekten ilgili mi? (**precision / recall**)
- **üretim**: cevap bağlama sadık mı, soruya uygun mu? (**faithfulness / answer relevancy**)

[Ragas](https://github.com/explodinggradients/ragas/tree/main) ve [DeepEval](https://github.com/confident-ai/deepeval) bu ölçümü kolaylaştırır.

## Mini alıştırma

1. Şirket izin yönetmeliği için 3 örnek soru yaz.
2. Bu sorularda RAG mi, ince ayar mı daha uygun? Neden?
3. Getirme iyi ama cevap kötüyse sorun nerede olabilir?

## Öz kontrol

- RAG model ağırlığını değiştirir mi?
- Hybrid retrieval neyi birleştirir?
- Faithfulness neyi sorar?

## Kaynaklar

### [LangChain](https://python.langchain.com/docs/get_started/introduction)

- **Ne öğretir:** LLM uygulamalarını zincir ve araçlarla kurma.
- **Kime uygun:** İlk RAG iskeletini hızlı kurmak isteyenlere.
- **Neden bakmalısın:** Birçok öğretici bu çerçeveyi kullanır.

### [LlamaIndex](https://docs.llamaindex.ai/en/stable/)

- **Ne öğretir:** Veriyi modele bağlama ve RAG kurma.
- **Kime uygun:** Belge odaklı uygulamalar için.
- **Neden bakmalısın:** Getirme tarafını merkeze alır.

### [Ragas](https://github.com/explodinggradients/ragas/tree/main)

- **Ne öğretir:** RAG boru hattını ölçme.
- **Kime uygun:** “Çalışıyor gibi” yerine skor isteyenlere.
- **Neden bakmalısın:** Getirme ve cevap kalitesini ayrı ayrı konuşmanı sağlar.

### [DeepEval](https://github.com/confident-ai/deepeval)

- **Ne öğretir:** LLM çıktısını test gibi değerlendirme.
- **Kime uygun:** Uygulamaya birim test alışkanlığı getirmek isteyenlere.
- **Neden bakmalısın:** RAG kalitesini tekrarlanabilir hale getirir.

### [LlamaIndex high-level concepts](https://docs.llamaindex.ai/en/stable/getting_started/concepts.html)

- **Ne öğretir:** RAG kurarken gereken ana kavramlar.
- **Kime uygun:** Koddan önce sözlüğü oturtmak isteyenlere.
- **Neden bakmalısın:** Düğüm, dizin, sorgu gibi adları yerli yerine koyar.

### [Model Context Protocol](https://modelcontextprotocol.io/introduction)

- **Ne öğretir:** MCP’nin neden çıktığını, mimarisini ve hızlı başlangıcı.
- **Kime uygun:** Modele araç ve veri bağlamak isteyenlere.
- **Neden bakmalısın:** Her entegrasyonu özel kabloyla yapmamayı hedefler.

### [Pinecone — Retrieval Augmentation](https://www.pinecone.io/learn/series/langchain/langchain-retrieval-augmentation/)

- **Ne öğretir:** Getirme ile güçlendirmenin genel akışı.
- **Kime uygun:** RAG’i ilk kez duyanlara.
- **Neden bakmalısın:** Adımları ürün dilinde özetler.

### [LangChain — Q&A with RAG](https://python.langchain.com/docs/tutorials/rag/)

- **Ne öğretir:** Tipik bir RAG boru hattını adım adım.
- **Kime uygun:** İlk çalışan örneği kurmak isteyenlere.
- **Neden bakmalısın:** Yükle, böl, göm, sor döngüsünü kodda gösterir.

### [LangChain — Memory types](https://python.langchain.com/docs/how_to/chatbots_memory/)

- **Ne öğretir:** Sohbet belleği türleri ve ne zaman kullanılacakları.
- **Kime uygun:** Botun önceki turu unutmasından şikâyet edenlere.
- **Neden bakmalısın:** Her şeyi bağlama tıkmanın neden yetmediğini gösterir.

### [Ragas metrics](https://docs.ragas.io/en/stable/concepts/metrics/index.html)

- **Ne öğretir:** RAG ölçümünde kullanılan ana metrikler.
- **Kime uygun:** Skor adını görüp ne demek olduğunu soranlara.
- **Neden bakmalısın:** Precision, faithfulness gibi kelimeleri yerli yerine koyar.

Sonraki ders: [İleri RAG](04-ileri-rag.md)
