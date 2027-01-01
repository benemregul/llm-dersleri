# Defterler ve araçlar

Kaynak kurs, Maxime Labonne’un yazdığı Colab defterlerini ve yazıları ayrıca listeler. Bu sayfa o listenin Türkçe öğrenme notudur.

**Colab**, tarayıcıda çalışan bir Python defteridir. Kurulumun bir kısmı hazırdır. GPU bazen ücretsiz, bazen ücretlidir.

Bu defterler kaynak yazara aittir. Burada kod kopyalanmaz. Her madde için ne işe yaradığı, kime uygun olduğu ve neden bakılacağı yazılır.

Uygulamadan önce ilgili dersi oku. Defter, dersin yerine geçmez.

## Araçlar

### LLM AutoEval

- **Ne yapar:** Modeli RunPod GPU’sunda otomatik değerlendirir.
- **Kime uygun:** Kendi ince ayarından sonra skor görmek isteyenlere.
- **Neden bakmalısın:** Değerlendirmeyi elle kurulumdan çıkarır.
- **Bağlantılar:** [GitHub](https://github.com/mlabonne/llm-autoeval) · [Colab](https://colab.research.google.com/drive/1Igs3WZuXAIv9X0vwqiE90QlEPys8e8Oa?usp=sharing)

### LazyMergekit

- **Ne yapar:** MergeKit ile modelleri tek tıkla birleştirir.
- **Kime uygun:** GPU’suz yeni bir model denemek isteyenlere.
- **Neden bakmalısın:** Birleştirme fikrini hızlı bir deneye çevirir.
- **Bağlantı:** [Colab](https://colab.research.google.com/drive/1obulZ1ROXHjYLn6PPZJwRR6GzgQogxxb?usp=sharing)

### LazyAxolotl

- **Ne yapar:** Axolotl ile bulutta ince ayarı tek tıkla başlatır.
- **Kime uygun:** Yerel GPU’su olmayanlara.
- **Neden bakmalısın:** SFT dersini çalışan bir hatta bağlar.
- **Bağlantı:** [Colab](https://colab.research.google.com/drive/1TsDKNo2riwVmU55gjuBgB1AXVtRRfRHW?usp=sharing)

### AutoQuant

- **Ne yapar:** Modeli GGUF, GPTQ, EXL2, AWQ ve HQQ biçimlerinde kuantalar.
- **Kime uygun:** Aynı modeli farklı çalıştırma ortamlarına hazırlamak isteyenlere.
- **Neden bakmalısın:** Kuantalama dersindeki biçim adlarını tek defterde toplar.
- **Bağlantı:** [Colab](https://colab.research.google.com/drive/1b6nqC7UZVt8bx4MksX7s656GXPM-eWw4?usp=sharing)

### Model Family Tree

- **Ne yapar:** Birleştirilmiş modellerin soy ağacını çizer.
- **Kime uygun:** Hub’daki “bu model kimden türedi?” sorusunu merak edenlere.
- **Neden bakmalısın:** Birleştirme kültürünün ne kadar iç içe geçtiğini gösterir.
- **Bağlantı:** [Colab](https://colab.research.google.com/drive/1s2eQlolcI1VGgDhqWIANfkfKvcKrMyNr?usp=sharing)

### ZeroSpace

- **Ne yapar:** Ücretsiz ZeroGPU ile Gradio sohbet arayüzü kurar.
- **Kime uygun:** Modelini hızlıca denemek ve göstermek isteyenlere.
- **Neden bakmalısın:** Dağıtım dersindeki demo fikrini somutlar.
- **Bağlantı:** [Colab](https://colab.research.google.com/drive/1LcVUW5wsJTO2NGmozjji5CkC--646LgC)

### AutoAbliteration

- **Ne yapar:** Kaynak listede, özel veri setleriyle otomatik abliteration denemesi olarak geçer.
- **Kime uygun:** Yorumlama fikrini araştırma düzeyinde izleyenlere.
- **Neden bakmalısın:** İç temsil ile davranış arasındaki bağın bir uygulaması olarak anılır. Güvenlik sınırını kaldırmak için kullanılmamalıdır.
- **Bağlantı:** [Colab](https://colab.research.google.com/drive/1RmLv-pCMBBsQGXQIM8yF-OdCNyoylUR1?usp=sharing)

### AutoDedup

- **Ne yapar:** Rensa kütüphanesiyle veri setindeki tekrarları siler.
- **Kime uygun:** Eğitim verisini temizleyenlere.
- **Neden bakmalısın:** Tekrar, modeli ezbere ve şişmiş skora iter.
- **Bağlantı:** [Colab](https://colab.research.google.com/drive/1o1nzwXWAa8kdkEJljbJFW1VuI-3VZLUn?usp=sharing)

## İnce ayar defterleri

### Llama 3.1 + Unsloth

- **Ne öğretir:** Colab’de verimli gözetimli ince ayar.
- **Kime uygun:** İlk ciddi SFT denemesini yapanlara.
- **Neden bakmalısın:** LoRA, şablon ve kayıt adımlarını uçtan uca gösterir.
- **Bağlantılar:** [Yazı](https://mlabonne.github.io/blog/posts/2024-07-29_Finetune_Llama31.html) · [Colab](https://colab.research.google.com/drive/164cg_O7SV7G8kZr_JXqLd6VC7pd86-1Z?usp=sharing)

### Llama 3 + ORPO

- **Ne öğretir:** ORPO ile tek aşamada daha ucuz hizalama.
- **Kime uygun:** SFT ve tercih eğitimini ayrı ayrı koşturmak istemeyenlere.
- **Neden bakmalısın:** Hizalamanın yalnızca DPO olmadığını gösterir.
- **Bağlantılar:** [Yazı](https://mlabonne.github.io/blog/posts/2024-04-19_Fine_tune_Llama_3_with_ORPO.html) · [Colab](https://colab.research.google.com/drive/1eHNWg9gnaXErdAa8_mcvjMupbSS6rDvi)

### Mistral-7B + DPO

- **Ne öğretir:** SFT görmüş modeli DPO ile güçlendirme.
- **Kime uygun:** Tercih hizalamayı uygulamada görmek isteyenlere.
- **Neden bakmalısın:** Seçilen/reddedilen verinin gerçek etkisini gösterir.
- **Bağlantılar:** [Yazı](https://mlabonne.github.io/blog/posts/Fine_tune_Mistral_7b_with_DPO.html) · [Colab](https://colab.research.google.com/drive/15iFBr1xWgztXvhrj5I9fBv20c7CFOPBE?usp=sharing)

### Mistral-7B + QLoRA

- **Ne öğretir:** Ücretsiz Colab katmanında TRL ile SFT.
- **Kime uygun:** Sınırlı GPU’su olanlara.
- **Neden bakmalısın:** QLoRA’nın neden “küçük bellek” diye anıldığını yaşatır.
- **Bağlantı:** [Colab](https://colab.research.google.com/drive/1o_w0KastmEJNVwT5GoqMCciH-18ca5WS?usp=sharing)

### CodeLlama + Axolotl

- **Ne öğretir:** Axolotl ile uçtan uca ince ayar.
- **Kime uygun:** Yapılandırma dosyasıyla çalışmak isteyenlere.
- **Neden bakmalısın:** Kod modeli üzerinden SFT hattını gösterir.
- **Bağlantılar:** [Yazı](https://mlabonne.github.io/blog/posts/A_Beginners_Guide_to_LLM_Finetuning.html) · [Colab](https://colab.research.google.com/drive/1Xu0BrCB7IShwSWKVcfAfhehwjDrDMH5m?usp=sharing)

### Llama 2 + QLoRA

- **Ne öğretir:** Llama 2’yi Colab’de adım adım SFT etme.
- **Kime uygun:** Daha eski ama hâlâ öğretici bir tarife bakmak isteyenlere.
- **Neden bakmalısın:** İnce ayarın temel iskeleti model adı değişse de benzer kalır.
- **Bağlantılar:** [Yazı](https://mlabonne.github.io/blog/posts/Fine_Tune_Your_Own_Llama_2_Model_in_a_Colab_Notebook.html) · [Colab](https://colab.research.google.com/drive/1PEQyJO1-f6j0S_XJ8DV50NkpzasXkrzd?usp=sharing)

## Kuantalama defterleri

### Kuantalamaya giriş

- **Ne öğretir:** 8 bit kuantalamayla modeli küçültme.
- **Kime uygun:** Konuya ilk kez girenlere.
- **Neden bakmalısın:** Bit düşünce belleğin nasıl değiştiğini gösterir.
- **Bağlantılar:** [Yazı](https://mlabonne.github.io/blog/posts/Introduction_to_Weight_Quantization.html) · [Colab](https://colab.research.google.com/drive/1DPr4mUQ92Cc-xf4GgAaB6dFcFnWIvqYi?usp=sharing)

### GPTQ ile 4 bit

- **Ne öğretir:** Açık modeli tüketici donanımında çalışacak hale getirme.
- **Kime uygun:** 4 bit GPU çıkarımı denemek isteyenlere.
- **Neden bakmalısın:** GPTQ’yu uygulama olarak gösterir.
- **Bağlantılar:** [Yazı](https://mlabonne.github.io/blog/4bit_quantization/) · [Colab](https://colab.research.google.com/drive/1lSvVDaRgqQp_mWK_jC9gydz6_-y6Aq4A?usp=sharing)

### GGUF ve llama.cpp

- **Ne öğretir:** Llama 2’yi GGUF’a çevirip Hub’a yükleme.
- **Kime uygun:** Yerel çalıştırma dosyası üretmek isteyenlere.
- **Neden bakmalısın:** Kuantalama ile dağıtımı birbirine bağlar.
- **Bağlantılar:** [Yazı](https://mlabonne.github.io/blog/posts/Quantize_Llama_2_models_using_ggml.html) · [Colab](https://colab.research.google.com/drive/1pL8k7m04mgE5jo2NrjGi8atB0j_37aDD?usp=sharing)

### ExLlamaV2

- **Ne öğretir:** EXL2 modeli kuantalamak, çalıştırmak ve Hub’a yüklemek.
- **Kime uygun:** Hızlı GPU çıkarımı arayanlara.
- **Neden bakmalısın:** GGUF dışındaki bir kuant yolunu gösterir.
- **Bağlantılar:** [Yazı](https://mlabonne.github.io/blog/posts/ExLlamaV2_The_Fastest_Library_to_Run%C2%A0LLMs.html) · [Colab](https://colab.research.google.com/drive/1yrq4XBlxiA0fALtMoT2dwiACVc77PHou?usp=sharing)

## Diğer defterler

### MergeKit ile LLM birleştirme

- **Ne öğretir:** GPU’suz model birleştirme.
- **Kime uygun:** Yeni eğilimler dersini denemek isteyenlere.
- **Neden bakmalısın:** Birleştirmenin ucuz bir deney olduğunu gösterir.
- **Bağlantılar:** [Yazı](https://mlabonne.github.io/blog/posts/2024-01-08_Merge_LLMs_with_mergekit%20copy.html) · [Colab](https://colab.research.google.com/drive/1_JS7JKJAQozD48-LhYdegcuuZ2ddgXfr?usp=sharing)

### MergeKit ile MoE

- **Ne öğretir:** Birkaç uzman modeli tek bir karışık uzman yapıda toplama. Kaynak adı: frankenMoE.
- **Kime uygun:** MoE fikrini birleştirme üzerinden merak edenlere.
- **Neden bakmalısın:** “Uzman karışımı”nı sıfırdan eğitmeden denemeyi gösterir.
- **Bağlantılar:** [Yazı](https://mlabonne.github.io/blog/posts/2024-03-28_Create_Mixture_of_Experts_with_MergeKit.html) · [Colab](https://colab.research.google.com/drive/1obulZ1ROXHjYLn6PPZJwRR6GzgQogxxb?usp=sharing)
- **Not:** Kaynak kursta bu Colab bağlantısı LazyMergekit ile aynıdır.

### Abliteration yazısı ve defteri

- **Ne öğretir:** Kaynak başlık, yeniden eğitmeden model davranışını değiştirmeyi konuşur.
- **Kime uygun:** Yorumlama uygulamalarını araştırma olarak izleyenlere.
- **Neden bakmalısın:** İç yönlerin davranışa etkisini gösterir. Güvenlik sınırını kaldırmak için kullanılmamalıdır.
- **Bağlantılar:** [Yazı](https://mlabonne.github.io/blog/posts/2024-06-04_Uncensor_any_LLM_with_abliteration.html) · [Colab](https://colab.research.google.com/drive/1VYm3hOcvCpbGiqKZb141gJwjdmmCcVpR?usp=sharing)

### Bilgi çizgesiyle ChatGPT

- **Ne öğretir:** Cevabı bilgi çizgesiyle güçlendirme.
- **Kime uygun:** RAG’in yalnızca düz metin olmadığını görmek isteyenlere.
- **Neden bakmalısın:** İlişkili bilgiyi çizge olarak tutmanın faydasını gösterir.
- **Bağlantılar:** [Yazı](https://mlabonne.github.io/blog/posts/Article_Improve_ChatGPT_with_Knowledge_Graphs.html) · [Colab](https://colab.research.google.com/drive/1mwhOSw9Y9bgEaIFKT4CLi0n18pXRM4cj?usp=sharing)

### Çözme stratejileri

- **Ne öğretir:** Işın aramadan çekirdek örneklemeye metin üretme.
- **Kime uygun:** Aynı modelin farklı ayarla neden değiştiğini merak edenlere.
- **Neden bakmalısın:** Mimari dersindeki örnekleme bölümünün uygulamasıdır.
- **Bağlantılar:** [Yazı](https://mlabonne.github.io/blog/posts/2022-06-07-Decoding_strategies.html) · [Colab](https://colab.research.google.com/drive/19CJlOS5lI29g-B3dziNn93Enez1yiHk2?usp=sharing)

## Mini alıştırma

1. İlk denemen için bir defter seç. Neden onu seçtin?
2. Defteri çalıştırmadan önce hangi dersi okuman gerekir?
3. GPU yoksa hangi araç daha gerçekçidir: AutoEval mü, LazyMergekit mi?

## Öz kontrol

- Colab nedir?
- AutoQuant hangi biçimleri anar?
- Dedup neden eğitimden önce gelir?
