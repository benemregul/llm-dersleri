# 3.1 LLM çalıştırma

LLM çalıştırmak bazen zordur, çünkü donanım ister. İşine göre iki yol vardır:

- modeli bir **API** üzerinden kullanmak
- modeli **yerelde** çalıştırmak

Hangi yolu seçersen seç, iyi istem ve çıktı kısıtı uygulamanın kalitesini yükseltir.

## Öğrenme hedefleri

- Kapalı ve açık model API’lerini ayırmak
- Yerel çalıştırma araçlarını tanımak
- Sıfır örnek, birkaç örnek, düşünce zinciri ve ReAct’i bilmek
- Yapılandırılmış çıktının neden gerekli olduğunu görmek

## LLM API’leri

API, modeli kendi sunucunda tutmadan kullanmaktır. İstek gönderirsin, cevap alırsın.

Kapalı modeller: [OpenAI](https://platform.openai.com/), [Google](https://cloud.google.com/vertex-ai/docs/generative-ai/learn/overview), [Anthropic](https://docs.anthropic.com/claude/reference/getting-started-with-the-api).

Açık ağırlıklı modellere erişim: [OpenRouter](https://openrouter.ai/), [Hugging Face Inference](https://huggingface.co/inference-api), [Together AI](https://www.together.ai/).

API kolaydır. Veri dışarı çıkar, maliyet istek başınadır, modelin içini değiştiremezsin.

## Açık kaynak LLM’ler

[Hugging Face Hub](https://huggingface.co/models) model aramak için iyi bir yerdir. Bazı modeller [Spaces](https://huggingface.co/spaces) üzerinde denenebilir.

Yerelde çalıştırmak için:

- [LM Studio](https://lmstudio.ai/): pencereli uygulama
- [llama.cpp](https://github.com/ggerganov/llama.cpp): komut satırı
- [Ollama](https://ollama.ai/): modeli indirip çalıştırmayı sadeleştirir

Yerel yol gizlilik sağlar. Kurulum ve donanım senin işindir.

## İstem mühendisliği

**İstem** (*prompt*), modele verdiğin talimattır.

- **Sıfır örnek** (*zero-shot*): örnek vermeden sor.
- **Birkaç örnek** (*few-shot*): 1–3 örnek göster.
- **Düşünce zinciri** (*chain of thought*): ara adımları yazmasını iste.
- **ReAct**: düşün + araç kullan + sonucu gör.

Bu teknikler büyük modellerde daha iyi çalışır. Küçük modellere de uyarlanabilir, ama beklentiyi düşürmek gerekir.

## Çıktıyı yapılandırmak

Birçok iş serbest yazı değil, katı biçim ister: şablon veya JSON.

[Outlines](https://github.com/outlines-dev/outlines) üretimi bir yapıya zorlayabilir. Bazı API’ler JSON şeması ile yapılandırılmış çıktıyı doğrudan destekler.

Analoji: Serbest kompozisyon yerine form doldurtmak. Sonraki program, formu daha kolay okur.

## Mini alıştırma

1. Aynı soruyu sıfır örnek ve birkaç örnek ile yaz.
2. Bir hava durumu cevabı için JSON alanları seç.
3. Gizli şirket belgesi için API mi, yerel model mi seçersin? Neden?

## Öz kontrol

- API kullanmanın bir riski nedir?
- Few-shot ne ekler?
- Structured output neden parser’ı rahatlatır?

## Kaynaklar

### [OpenAI platform](https://platform.openai.com/)

- **Ne öğretir:** Kapalı bir model ailesine API ile erişim.
- **Kime uygun:** Hızlı prototip isteyenlere.
- **Neden bakmalısın:** Birçok uygulamanın ilk kapısıdır.

### [Google Vertex AI generative overview](https://cloud.google.com/vertex-ai/docs/generative-ai/learn/overview)

- **Ne öğretir:** Google bulutunda üretken model kullanımı.
- **Kime uygun:** Google Cloud kullanan ekiplere.
- **Neden bakmalısın:** API seçeneklerinin tek satıcıdan ibaret olmadığını gösterir.

### [Anthropic API başlangıç](https://docs.anthropic.com/claude/reference/getting-started-with-the-api)

- **Ne öğretir:** Claude modellerine API ile bağlanma.
- **Kime uygun:** Bu sağlayıcıyı denemek isteyenlere.
- **Neden bakmalısın:** İstek biçimi ve kimlik doğrulamayı resmi belgeden öğrenirsin.

### [OpenRouter](https://openrouter.ai/)

- **Ne öğretir:** Birçok modeli tek API kapısından deneme.
- **Kime uygun:** Model karşılaştırmak isteyenlere.
- **Neden bakmalısın:** Sağlayıcı değiştirmenin maliyetini düşürür.

### [Hugging Face Inference API](https://huggingface.co/inference-api)

- **Ne öğretir:** Hub’daki modellere barındırılan çıkarım.
- **Kime uygun:** Açık modeli kendi GPU’su olmadan denemek isteyenlere.
- **Neden bakmalısın:** İndirmeden önce modeli yoklamanı sağlar.

### [Together AI](https://www.together.ai/)

- **Ne öğretir:** Açık modeller için bulut çıkarımı.
- **Kime uygun:** Açık ağırlıklı modeli API gibi kullanmak isteyenlere.
- **Neden bakmalısın:** Yerel kurulum ile kapalı API arasında bir orta yol sunar.

### [Hugging Face Hub](https://huggingface.co/models)

- **Ne öğretir:** Model arama ve model kartları.
- **Kime uygun:** Hangi açık modeli seçeceğini araştıranlara.
- **Neden bakmalısın:** Lisans, boyut ve kullanım notu çoğu zaman kartta yazar.

### [Hugging Face Spaces](https://huggingface.co/spaces)

- **Ne öğretir:** Modelleri tarayıcıda deneme ve demo yayınlama.
- **Kime uygun:** Kurulum yapmadan denemek isteyenlere.
- **Neden bakmalısın:** İlk izlenimi hızlı verir.

### [LM Studio](https://lmstudio.ai/)

- **Ne öğretir:** Yerel LLM’yi pencereli uygulamada çalıştırma.
- **Kime uygun:** Komut satırından çekinenlere.
- **Neden bakmalısın:** İlk yerel deneme için sürtünmesi düşüktür.

### [llama.cpp](https://github.com/ggerganov/llama.cpp)

- **Ne öğretir:** GGUF modelleri yerelde çalıştırma.
- **Kime uygun:** Daha fazla kontrol isteyenlere.
- **Neden bakmalısın:** Birçok yerel uygulamanın motorudur.

### [Ollama](https://ollama.ai/)

- **Ne öğretir:** Modeli tek komutla indirip çalıştırma.
- **Kime uygun:** Geliştirme makinesinde hızlı deneme isteyenlere.
- **Neden bakmalısın:** Yerel API kurmayı sadeleştirir.

### [Outlines](https://github.com/outlines-dev/outlines)

- **Ne öğretir:** Üretimi şema, düzenli ifade veya dilbilgisi ile kısıtlama.
- **Kime uygun:** JSON veya katı biçim isteyen uygulamalara.
- **Neden bakmalısın:** “Lütfen JSON yaz” demekten daha güvenilir bir yoldur.

### [LM Studio ile yerel LLM — KDnuggets](https://www.kdnuggets.com/run-an-llm-locally-with-lm-studio)

- **Ne öğretir:** LM Studio’yu kısa bir rehberle kullanma.
- **Kime uygun:** İlk yerel kurulumu adım adım görmek isteyenlere.
- **Neden bakmalısın:** Araç sayfasından sonra kısa bir yürüyüş sunar.

### [Prompt engineering guide](https://www.promptingguide.ai/)

- **Ne öğretir:** İstem tekniklerinin geniş bir listesi ve örnekleri.
- **Kime uygun:** İstemi deneme-yanılmadan çıkarmak isteyenlere.
- **Neden bakmalısın:** Teknik adlarını örnekle bağlar.

### [Outlines Quickstart](https://dottxt-ai.github.io/outlines/latest/quickstart/)

- **Ne öğretir:** Outlines ile güdümlü üretimin hızlı girişi.
- **Kime uygun:** Kütüphaneyi ilk kez açanlara.
- **Neden bakmalısın:** Yapılandırılmış çıktının kodda nasıl durduğunu gösterir.
- **Not:** Bu adres kontrol sırasında 404 verdi. Güncel giriş için [Outlines belgelerine](https://dottxt-ai.github.io/outlines/latest/) veya [getting started sayfasına](https://dottxt-ai.github.io/outlines/latest/guide/getting_started/) bak. Orijinal bağlantı korunmuştur.

### [LMQL overview](https://lmql.ai/docs/language/overview.html)

- **Ne öğretir:** LMQL dilini: istemi kısıt ve kontrol akışıyla yazma.
- **Kime uygun:** İstemi düz metin yerine program gibi düşünmek isteyenlere.
- **Neden bakmalısın:** Çıktı kısıtının başka bir yolunu gösterir.

Sonraki ders: [Vektör deposu](02-vektor-deposu.md)
