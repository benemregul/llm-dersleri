# 3.7 LLM dağıtımı

Dağıtım, modeli birinin gerçekten kullanabileceği hale getirmektir. Bu, bazen bir dizüstü bilgisayar, bazen birçok GPU’lu bir küme demektir.

Ölçek büyüdükçe iş zorlaşır. Demo için gereken düzen, üretim için yetmez.

```mermaid
flowchart TD
  M[Model] --> Y[Yerel]
  M --> D[Demo]
  M --> S[Sunucu]
  M --> U[Uç cihaz]
```

## Öğrenme hedefleri

- Yerel, demo, sunucu ve uç dağıtımı ayırmak
- Gizliliğin yerel yolu neden çekici kıldığını görmek
- Gradio ve Streamlit’in ne için kullanıldığını bilmek
- TGI ve vLLM gibi çıkarım sunucularının işini anlamak

## Yerel dağıtım

Açık modellerin önemli bir artısı gizliliktir. Veri makineden çıkmayabilir.

Yerel sunucu örnekleri: [LM Studio](https://lmstudio.ai/), [Ollama](https://ollama.ai/), [oobabooga text-generation-webui](https://github.com/oobabooga/text-generation-webui), [kobold.cpp](https://github.com/LostRuins/koboldcpp).

Bu araçlar, yerel uygulamalara model kapısı açar.

## Demo dağıtımı

**Demo**, fikri göstermek için hızlı arayüzdür.

- [Gradio](https://www.gradio.app/)
- [Streamlit](https://docs.streamlit.io/)

Bunları [Hugging Face Spaces](https://huggingface.co/spaces) üzerinde yayınlamak kolaydır. Demo, üretim güvenliği ve ölçeği yerine geçmez.

## Sunucu dağıtımı

Çok kullanıcı için bulut veya şirket içi altyapı gerekir. [SkyPilot](https://skypilot.readthedocs.io/en/latest/) birden fazla bulutta iş koşturmaya yardım eder.

Metin üretimi için sık motorlar:

- [TGI](https://github.com/huggingface/text-generation-inference)
- [vLLM](https://github.com/vllm-project/vllm/tree/main)

Bu motorlar, aynı anda birçok isteği daha verimli işlemeye çalışır.

## Uç dağıtım

**Uç** (*edge*): tarayıcı, Android, iOS gibi kısıtlı ortam.

Örnekler: [MLC LLM](https://github.com/mlc-ai/mlc-llm), [mnn-llm](https://github.com/wangzhaode/mnn-llm/blob/master/README_en.md).

Burada model küçük, kuantalanmış ve cihaza göre derlenmiş olmalıdır.

## Mini alıştırma

1. Okul projesi için hangi dağıtım yolu yeter?
2. Hastane notları için neden yerel veya şirket içi yol düşünülür?
3. Demo ile üretim arasındaki bir farkı yaz.

## Öz kontrol

- Edge deployment neden ayrı bir başlıktır?
- vLLM neyi hızlandırmaya çalışır?
- Spaces ne için uygundur?

## Kaynaklar

### [LM Studio](https://lmstudio.ai/)

- **Ne öğretir:** Yerel model çalıştırma uygulaması.
- **Kime uygun:** Kendi makinesinde deneme yapanlara.
- **Neden bakmalısın:** Dağıtımın en küçük hali yerelde başlar.

### [Ollama](https://ollama.ai/)

- **Ne öğretir:** Yerel model indirme ve çalıştırma.
- **Kime uygun:** Geliştirme ortamında hızlı sunucu isteyenlere.
- **Neden bakmalısın:** Uygulamaya yerel bir API vermeyi kolaylaştırır.

### [oobabooga text-generation-webui](https://github.com/oobabooga/text-generation-webui)

- **Ne öğretir:** Yerel modeller için web arayüzü.
- **Kime uygun:** Tarayıcıdan yerel model kullanmak isteyenlere.
- **Neden bakmalısın:** Birçok açık model biçimini tek arayüzde dener.

### [kobold.cpp](https://github.com/LostRuins/koboldcpp)

- **Ne öğretir:** llama.cpp tabanlı, hikâye ve sohbet odaklı yerel çalıştırma.
- **Kime uygun:** Hafif yerel kurulum arayanlara.
- **Neden bakmalısın:** Tüketici donanımında pratik bir seçenektir.

### [Gradio](https://www.gradio.app/)

- **Ne öğretir:** Model için hızlı web arayüzü.
- **Kime uygun:** Demo göstermek isteyenlere.
- **Neden bakmalısın:** Az kodla paylaşılabilir bir yüz verir.

### [Streamlit](https://docs.streamlit.io/)

- **Ne öğretir:** Python ile veri ve model uygulaması.
- **Kime uygun:** Hızlı iç araç veya demo isteyenlere.
- **Neden bakmalısın:** Sohbet ekranını kısa sürede kurmayı sağlar.

### [Hugging Face Spaces](https://huggingface.co/spaces)

- **Ne öğretir:** Demoyu internette barındırma.
- **Kime uygun:** Arkadaşına link atmak isteyenlere.
- **Neden bakmalısın:** Yerel demoyu paylaşılır hale getirir.

### [SkyPilot](https://skypilot.readthedocs.io/en/latest/)

- **Ne öğretir:** İşi farklı bulutlarda koşturma.
- **Kime uygun:** GPU’yu tek sağlayıcıya kilitlemek istemeyenlere.
- **Neden bakmalısın:** Dağıtımın maliyet tarafını görünür kılar.

### [TGI](https://github.com/huggingface/text-generation-inference)

- **Ne öğretir:** Hugging Face’in metin üretim sunucusu.
- **Kime uygun:** Açık modeli servis etmek isteyenlere.
- **Neden bakmalısın:** Tek kullanıcılık denemeden çok istekli servise geçiş aracıdır.

### [vLLM](https://github.com/vllm-project/vllm/tree/main)

- **Ne öğretir:** Yüksek verimli LLM çıkarım motoru.
- **Kime uygun:** Üretim gecikmesi ve kapasitesiyle uğraşanlara.
- **Neden bakmalısın:** Birçok açık model servisinin motorudur.

### [MLC LLM](https://github.com/mlc-ai/mlc-llm)

- **Ne öğretir:** LLM’yi tarayıcı ve mobil dahil çeşitli ortamlarda çalıştırma.
- **Kime uygun:** Uç cihaz denemesi yapanlara.
- **Neden bakmalısın:** Modelin sunucu dışında da yaşayabileceğini gösterir.

### [mnn-llm](https://github.com/wangzhaode/mnn-llm/blob/master/README_en.md)

- **Ne öğretir:** MNN üzerinde hafif LLM çalıştırma.
- **Kime uygun:** Mobil ve kısıtlı cihazlara bakanlara.
- **Neden bakmalısın:** Uç dağıtımın başka bir yolunu gösterir.

### [Streamlit — basic LLM app](https://docs.streamlit.io/knowledge-base/tutorials/build-conversational-apps)

- **Ne öğretir:** Streamlit ile basit sohbet uygulaması.
- **Kime uygun:** İlk demoyu kurmak isteyenlere.
- **Neden bakmalısın:** Dağıtımın “ekran” tarafını somutlar.

### [HF LLM Inference Container](https://huggingface.co/blog/sagemaker-huggingface-llm)

- **Ne öğretir:** Hugging Face çıkarım kabını Amazon SageMaker’da kullanma.
- **Kime uygun:** AWS üzerinde model yayınlamak isteyenlere.
- **Neden bakmalısın:** Bulut dağıtımının hazır bir yolunu gösterir.

### [Philschmid blog](https://www.philschmid.de/)

- **Ne öğretir:** Özellikle SageMaker ile LLM dağıtımı üzerine yazılar.
- **Kime uygun:** Bulut yayınını örneklerle izlemek isteyenlere.
- **Neden bakmalısın:** Tek bir öğreticiden fazla, bir yazı dizisi sunar.

### [Optimizing latency — Hamel Husain](https://hamel.dev/notes/llm/inference/03_inference.html)

- **Ne öğretir:** TGI, vLLM, CTranslate2 ve mlc’yi verim ve gecikme açısından karşılaştırma.
- **Kime uygun:** Motor seçmeden önce sayı görmek isteyenlere.
- **Neden bakmalısın:** “Hangisi daha hızlı?” sorusunu ölçülebilir hale getirir.

Sonraki ders: [Güvenlik](08-guvenlik.md)
