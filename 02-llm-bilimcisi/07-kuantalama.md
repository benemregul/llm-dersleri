# 2.7 Kuantalama

**Kuantalama** (*quantization*), modelin sayılarını daha az bitle saklamaktır. Örneğin 16 bitlik bir ağırlık, 4 bitlik bir gösterime inebilir.

Amaç, bellek ve hesap maliyetini düşürmektir. Böylece model daha küçük GPU’da, hatta bazen işlemcide çalışabilir.

![Kuantalama fikri](../assets/kuantalama.svg)

```mermaid
flowchart LR
  A[Yüksek hassasiyet<br/>16 veya 32 bit] --> B[Daha az bit<br/>8 veya 4]
  B --> C[Daha az bellek]
  C --> D[Daha kolay çalıştırma]
```

## Öğrenme hedefleri

- FP32, FP16, INT8 gibi hassasiyet adlarını tanımak
- Absmax ve zero-point fikrini sade anlatmak
- GGUF, GPTQ, AWQ, EXL2 adlarının ne için kullanıldığını bilmek
- Aykırı değerlerin kuantalmayı neden zorlaştırdığını görmek

## Temel teknikler

Hassasiyet, bir sayının ne kadar ince yazıldığıdır.

- **FP32**: 32 bit ondalık. Geniş ama ağır.
- **FP16 / BF16**: 16 bit. Eğitimde sık.
- **INT8 / INT4**: tam sayıya yakın, daha kaba.

Naif yöntemler:

- **Absmax**: en büyük mutlak değere göre ölçeklemek.
- **Zero-point**: sıfır noktasını kaydırarak aralığı daha iyi kullanmak.

Analoji: Bir fotoğrafı milyon renkten 16 renge indirmek. Dosya küçülür. Bazı geçişler kabalaşır.

## GGUF ve llama.cpp

[llama.cpp](https://github.com/ggerganov/llama.cpp) önce işlemcide çalışmak için doğdu. Bugün tüketici donanımında LLM çalıştırmanın en yaygın yollarından biridir.

**GGUF**, model ağırlığını, sözlüğü ve üst veriyi tek dosyada tutabilen bir biçimdir. LM Studio ve Ollama gibi araçlar bu dünyaya yakındır.

## GPTQ ve AWQ

[GPTQ](https://arxiv.org/abs/2210.17323), [EXL2](https://github.com/turboderp/exllamav2) ve [AWQ](https://arxiv.org/abs/2306.00978), katman katman kalibrasyon kullanır. Çok düşük bitte bile kaliteyi daha iyi korumaya çalışır.

Ortak dert: bazı ağırlıklar veya aktivasyonlar aşırı büyüktür (**aykırı değer**, *outlier*). Bu yöntemler ölçeği dinamik ayarlar, en ağır değerleri ayrı tutar veya yeniden ortalar.

## SmoothQuant ve ZeroQuant

- **SmoothQuant**: kuantalama öncesi dönüşümle aykırı değerleri yumuşatır.
- **ZeroQuant**: derleyici tarafı eniyilemelerle ek yükü azaltır; bazı işlemleri birleştirir.

Kaynak listedeki DeepSpeed sıkıştırma öğreticisi [eski adreste 404](https://www.deepspeed.ai/tutorials/model-compression/) verir. Güncel metin [DeepSpeed deposunda](https://github.com/deepspeedai/DeepSpeed/blob/master/docs/_tutorials/model-compression.md) duruyor. Orijinal bağlantı korunmuştur.

## Mini alıştırma

1. 16 bitten 4 bite inmek kabaca kaç kat küçülme demektir? (İpucu: 16/4)
2. GGUF neden “tek dosya” diye sevilir?
3. Aykırı değer, cetveli neden bozar?

## Öz kontrol

- Kuantalama eğitimin yerini tutar mı?
- Absmax neye göre ölçekler?
- AWQ neden “aktivasyona duyarlı” diye anılır?

## Kaynaklar

### [llama.cpp](https://github.com/ggerganov/llama.cpp)

- **Ne öğretir:** LLM’yi yerelde, özellikle GGUF ile çalıştırma.
- **Kime uygun:** Kendi bilgisayarında model denemek isteyenlere.
- **Neden bakmalısın:** Kuantalanmış modelin gerçek hayattaki evidir.

### [GPTQ paper](https://arxiv.org/abs/2210.17323)

- **Ne öğretir:** GPTQ’nun katman katman 4 bit yöntemini.
- **Kime uygun:** Yöntemin aslını okumak isteyenlere.
- **Neden bakmalısın:** “4 bit neden birden çökmez?” sorusunun kaynağıdır.

### [EXL2](https://github.com/turboderp/exllamav2)

- **Ne öğretir:** EXL2 biçimi ve hızlı GPU çıkarımı.
- **Kime uygun:** NVIDIA GPU’da hızlı yerel çalıştırma isteyenlere.
- **Neden bakmalısın:** GGUF dışındaki bir kuant dünyasını gösterir.

### [AWQ paper](https://arxiv.org/abs/2306.00978)

- **Ne öğretir:** Aktivasyona duyarlı ağırlık kuantalama.
- **Kime uygun:** Düşük bitte kaliteyi koruma fikrini merak edenlere.
- **Neden bakmalısın:** Tüm ağırlıkların eşit önemli olmadığını anlatır.

### [Introduction to quantization](https://mlabonne.github.io/blog/posts/Introduction_to_Weight_Quantization.html)

- **Ne öğretir:** Absmax, zero-point ve LLM.int8() fikrini kodla.
- **Kime uygun:** Kuantalamaya ilk kez girenlere.
- **Neden bakmalısın:** Terimleri çalışan küçük örnekle bağlar.

### [Quantize Llama models with llama.cpp](https://mlabonne.github.io/blog/posts/Quantize_Llama_2_models_using_ggml.html)

- **Ne öğretir:** Llama modelini llama.cpp ve GGUF ile küçültme.
- **Kime uygun:** Yerel çalıştırma dosyası üretmek isteyenlere.
- **Neden bakmalısın:** Teoriyi dosya üretme adımına indirir.

### [4-bit LLM Quantization with GPTQ](https://mlabonne.github.io/blog/posts/4_bit_Quantization_with_GPTQ.html)

- **Ne öğretir:** AutoGPTQ ile 4 bit kuantalamayı. Kaynak listede ayrıca [eski 4bit_quantization yolu](https://mlabonne.github.io/blog/4bit_quantization/) da vardır.
- **Kime uygun:** Tüketici GPU’sunda model çalıştırmak isteyenlere.
- **Neden bakmalısın:** GPTQ’yu uygulama olarak gösterir.

### [Understanding AWQ — FriendliAI](https://medium.com/friendliai/understanding-activation-aware-weight-quantization-awq-boosting-inference-serving-efficiency-in-10bb0faf63a8)

- **Ne öğretir:** AWQ’nun ne yaptığını ve neden hız kazandırdığını.
- **Kime uygun:** Makaleden önce düz yazı isteyenlere.
- **Neden bakmalısın:** AWQ’yu servis maliyetiyle bağlar.

### [SmoothQuant on Llama 2 7B](https://github.com/mit-han-lab/smoothquant/blob/main/examples/smoothquant_llama_demo.ipynb)

- **Ne öğretir:** SmoothQuant’ı Llama 2 üzerinde 8 bitte deneme.
- **Kime uygun:** Defter üzerinden yöntem görmek isteyenlere.
- **Neden bakmalısın:** Aykırı değer yumuşatmayı örnek kodda gösterir.

### [DeepSpeed Model Compression](https://www.deepspeed.ai/tutorials/model-compression/)

- **Ne öğretir:** ZeroQuant ve aşırı sıkıştırma (XTC) öğreticisi.
- **Kime uygun:** Derleyici ve sistem tarafını merak edenlere.
- **Neden bakmalısın:** Kuantalamanın yalnızca dosya küçültmek olmadığını gösterir.
- **Not:** Bu adres kontrol sırasında 404 verdi. Okumak için [GitHub’daki öğretici metne](https://github.com/deepspeedai/DeepSpeed/blob/master/docs/_tutorials/model-compression.md) bak.

Sonraki ders: [Yeni eğilimler](08-yeni-egilimler.md)
