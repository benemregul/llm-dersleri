# 3.5 Ajanlar

**LLM ajanı**, çevresine bakarak eylem seçen bir sistemdir. Çoğu zaman araç veya fonksiyon çağırarak dış dünyaya dokunur.

Düz sohbet modeli cevap yazar. Ajan, gerekirse arar, hesaplar, dosya okur ve sonuca göre bir sonraki adımı seçer.

![Ajan döngüsü](../assets/ajan-dongusu.svg)

```mermaid
flowchart LR
  D[Düşün] --> E[Eyleme geç]
  E --> G[Gözle]
  G --> D
```

## Öğrenme hedefleri

- Düşünce, eylem ve gözlem döngüsünü anlatmak
- MCP ve A2A’nın neyi standartlaştırmaya çalıştığını bilmek
- Satıcı çerçeveleri ile genel çerçeveleri ayırmak
- Çok ajanlı denemenin ne zaman gereksiz karmaşa olduğunu görmek

## Ajan temelleri

Üç parça yeter:

1. **Düşünce**: sıradaki adımı içinden planlamak
2. **Eylem**: çoğu zaman bir araç çağırmak
3. **Gözlem**: dönen sonuca bakıp planı düzeltmek

Döngü, iş bitince veya adım sınırı dolunca durmalıdır. Sınırsız döngü hem pahalıdır hem tehlikelidir.

## Ajan protokolleri

- **[MCP](https://modelcontextprotocol.io/)**: ajanı araçlara ve veri kaynaklarına bağlamak için yaygın standart. Sunucu ve istemci tarafı vardır.
- **[A2A](https://a2a-protocol.org/)**: ajanların birbirleriyle konuşması için ortak bir dil denemesi.

Protokol, her aracı ayrı ayrı kablolama işini azaltmayı hedefler.

## Satıcı çerçeveleri

Bir bulut sağlayıcısına bağlıysan onun ajan kiti işini kolaylaştırabilir:

- [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)
- [Google ADK](https://google.github.io/adk-docs/)
- [Claude Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview)

Kolaylık getirir. Taşınabilirlik azalabilir.

## Diğer çerçeveler

- [LangGraph](https://www.langchain.com/langgraph): iş akışını çizmek ve izlemek
- [LlamaIndex ajanları](https://docs.llamaindex.ai/en/stable/use_cases/agents/): RAG ile güçlendirilmiş ajan
- [CrewAI](https://docs.crewai.com/introduction): rollere bölünmüş ekip işi
- [AutoGen](https://github.com/microsoft/autogen): konuşarak iş bölen çok ajanlı sistem

Çok ajan, her iş için şart değildir. Tek ajan + iyi araç çoğu zaman yeter.

## Mini alıştırma

1. “Yarın hava nasıl, şemsiye alayım mı?” işini düşün-eylem-gözlem diye yaz.
2. Ajanın durma koşulu ne olmalı?
3. İki ajanlı sistem ne zaman fazla gelir?

## Öz kontrol

- Observation adımı neden şarttır?
- MCP neyi bağlar?
- Vendor SDK ne zaman mantıklıdır?

## Kaynaklar

### [Model Context Protocol](https://modelcontextprotocol.io/)

- **Ne öğretir:** MCP’nin ana sitesi.
- **Kime uygun:** Araç bağlantısını standartlaştırmak isteyenlere.
- **Neden bakmalısın:** Ajan dersinin altyapı tarafıdır.

### [Agent2Agent](https://a2a-protocol.org/)

- **Ne öğretir:** Ajanlar arası iletişim protokolü.
- **Kime uygun:** Birden fazla ajanın konuşması gereken sistemler için.
- **Neden bakmalısın:** Tek ajanın dışına çıkınca ortak dil ihtiyacını gösterir.

### [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)

- **Ne öğretir:** OpenAI tarafında ajan kurma.
- **Kime uygun:** Bu sağlayıcıya bağlı ekiplere.
- **Neden bakmalısın:** Araç çağrısı ve izlemeyi hazır kalıpla verir.

### [Google ADK](https://google.github.io/adk-docs/)

- **Ne öğretir:** Google’ın ajan geliştirme kiti.
- **Kime uygun:** Google ekosistemindeki ekiplere.
- **Neden bakmalısın:** Satıcı kitlerinin nasıl ayrıştığını gösterir.

### [Claude Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview)

- **Ne öğretir:** Claude ile ajan uygulaması kurma.
- **Kime uygun:** Anthropic modellerini kullananlara.
- **Neden bakmalısın:** Ajan döngüsünü bu sağlayıcının belgesinde görürsün.

### [LangGraph](https://www.langchain.com/langgraph)

- **Ne öğretir:** Durumlu ajan iş akışları.
- **Kime uygun:** Döngü, dal ve insan onayı olan işler için.
- **Neden bakmalısın:** Ajanı düz bir sohbet zincirinden çıkarır.

### [LlamaIndex agents](https://docs.llamaindex.ai/en/stable/use_cases/agents/)

- **Ne öğretir:** Veri ile güçlendirilmiş ajan örnekleri.
- **Kime uygun:** RAG + ajan birleştirmek isteyenlere.
- **Neden bakmalısın:** Belge ajanının doğal devamıdır.

### [CrewAI](https://docs.crewai.com/introduction)

- **Ne öğretir:** Rol tabanlı çok ajanlı ekipler.
- **Kime uygun:** İşi “araştırmacı / yazar / denetçi” diye bölmek isteyenlere.
- **Neden bakmalısın:** Çok ajan fikrini somut bir çerçevede gösterir.

### [AutoGen](https://github.com/microsoft/autogen)

- **Ne öğretir:** Konuşarak iş bölen çok ajanlı sistemler.
- **Kime uygun:** Ajanların birbirine mesaj attığı denemeler için.
- **Neden bakmalısın:** İşbirliğinin hem gücünü hem karmaşasını gösterir.

### [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/unit0/introduction)

- **Ne öğretir:** Ajanlar hakkında düzenli, ücretsiz bir kurs.
- **Kime uygun:** Bu dersi bir üniteyle derinleştirmek isteyenlere.
- **Neden bakmalısın:** Kavramdan uygulamaya sıralı ilerler.

### [Why LangGraph?](https://langchain-ai.github.io/langgraph/concepts/why-langgraph/)

- **Ne öğretir:** LangGraph ile ajan kurmanın gerekçesi.
- **Kime uygun:** Çerçeve seçmeden önce fikir arayanlara.
- **Neden bakmalısın:** Durum ve döngü ihtiyacını netleştirir.

### [LlamaIndex Agents use cases](https://docs.llamaindex.ai/en/stable/use_cases/agents/)

- **Ne öğretir:** LlamaIndex ile ajan kullanım senaryoları. Kaynak kursta bu bağlantı hem konuda hem kaynakçada geçer.
- **Kime uygun:** Örnek üzerinden ilerleyenlere.
- **Neden bakmalısın:** Belge ajanından araçlı ajana geçişi gösterir.

Sonraki ders: [Çıkarım optimizasyonu](06-cikarim-optimizasyonu.md)
