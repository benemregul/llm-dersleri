# 2.8 Yeni eğilimler

Bazı konular diğer derslere tam sığmaz. Bir kısmı artık yerleşik tekniktir: model birleştirme, çok kipli modeller. Bir kısmı daha deneyseldir: yorumlanabilirlik, test anında daha çok hesap kullanmak.

Bu ders, o başlıkları sade bir harita olarak verir.

## Öğrenme hedefleri

- Model birleştirmenin ince ayardan farkını bilmek
- Çok kipli modelin metin dışını da işlediğini görmek
- Seyrek oto-kodlayıcının yorumlama için neden kullanıldığını anlamak
- Test anı hesabının “daha uzun düşünmek” demek olduğunu kavramak

## Model birleştirme

**Model birleştirme** (*model merging*), eğitilmiş birkaç modeli, yeni bir ince ayar yapmadan tek modelde toplamaktır.

[mergekit](https://github.com/cg123/mergekit) sık kullanılan kütüphanedir. Yöntem adları: **SLERP**, **[DARE](https://arxiv.org/abs/2311.03099)**, **TIES**.

Kaynak kursta TIES için de DARE makale bağlantısı verilmiştir. Bağlantı olduğu gibi korunur. TIES’in kendi makalesi ayrıca aranabilir.

Analoji: İki aşçının tarifini karıştırmak. Yeni bir okul açmadan, iki güçlü yanı bir tencerede denersin. Her karışım iyi olmaz; tadına bakmak gerekir.

## Çok kipli modeller

**Çok kipli** (*multimodal*) modeller birden fazla girdi türü işler: metin, görüntü, ses. Bunları ortak bir gömme uzayına yaklaştırırlar.

Örnekler: [CLIP](https://openai.com/research/clip), [Stable Diffusion](https://stability.ai/stable-image), [LLaVA](https://llava-vl.github.io/).

Bu, “bu resimde ne var?” veya “bu cümleden resim üret” gibi işleri açar.

## Yorumlanabilirlik

**Yorumlanabilirlik** (*interpretability*), modelin içinde ne olduğunu anlamaya çalışır.

**Seyrek oto-kodlayıcı** (*Sparse Autoencoder*, SAE), iç aktivasyonu daha seyrek ve daha okunur parçalara ayırmaya çalışır. Amaç, karışık bir iç sinyali “şu özellik açık” diye okumaktır.

**Abliteration**, bu yorumlama çizgisinin bir uygulaması olarak kaynak kursta geçer: modeli yeniden eğitmeden davranışını değiştirmeye yönelik bir teknik. Bu Türkçe kursta yöntem, güvenlik ve sorumluluk açısından dikkatle ele alınmalıdır. Amaç, iç temsil fikrini anlamaktır; güvenlik katmanını kaldırmanın tarifi değildir.

## Test anı hesabı

**Test anı hesabı** (*test-time compute*): model cevap verirken daha fazla hesap harcamak.

Bu, birden fazla deneme, ağaç arama (**MCTS**) veya adım adım puanlayan bir **süreç ödül modeli** (*Process Reward Model*, PRM) olabilir.

Akıl yürütme modellerinde, daha uzun ve daha dikkatli düşünmek zor görevlerde skoru yükseltebilir. Bedeli gecikme ve maliyettir.

## Mini alıştırma

1. Birleştirme ile ince ayar arasındaki farkı bir cümlede yaz.
2. CLIP neden “resim ile yazıyı aynı haritaya koyar” diye anlatılabilir?
3. Test anında daha çok hesap kullanmanın bir faydası ve bir bedeli nedir?

## Öz kontrol

- SAE neyi seyreltir?
- Multimodal ne demektir?
- PRM, tek bir son puandan nasıl farklıdır?

## Kaynaklar

### [mergekit](https://github.com/cg123/mergekit)

- **Ne öğretir:** Model birleştirme yöntemlerinin kodu.
- **Kime uygun:** GPU’suz yeni bir model denemek isteyenlere.
- **Neden bakmalısın:** Birleştirmenin pratik kapısıdır.

### [DARE paper](https://arxiv.org/abs/2311.03099)

- **Ne öğretir:** Birleştirmede kullanılan DARE fikri. Kaynak kurs TIES için de bu bağlantıyı verir.
- **Kime uygun:** Yöntem adının arkasını merak edenlere.
- **Neden bakmalısın:** Birleştirmenin rastgele karıştırmadan ibaret olmadığını gösterir.

### [CLIP](https://openai.com/research/clip)

- **Ne öğretir:** Görüntü ile metni ortak uzayda eşleyen model.
- **Kime uygun:** Çok kipli fikre giriş arayanlara.
- **Neden bakmalısın:** “Resmi yazıyla aramak” fikrinin temel örneklerindendir.

### [Stable Diffusion](https://stability.ai/stable-image)

- **Ne öğretir:** Metinden görüntü üreten yaygın bir model ailesi.
- **Kime uygun:** Üretim tarafını merak edenlere.
- **Neden bakmalısın:** Çok kipli modellerin yalnızca anlamak değil, üretmek için de kullanıldığını gösterir.

### [LLaVA](https://llava-vl.github.io/)

- **Ne öğretir:** Görüntü ve dili birlikte konuşan açık bir model çizgisi.
- **Kime uygun:** Görüntü soru-cevap isteyenlere.
- **Neden bakmalısın:** Sohbet modeline göz eklemenin açık bir örneğidir.

### [Merge LLMs with mergekit](https://mlabonne.github.io/blog/posts/2024-01-08_Merge_LLMs_with_mergekit.html)

- **Ne öğretir:** mergekit ile birleştirme uygulaması. Defter listesinde [kopya adlı bir yol](https://mlabonne.github.io/blog/posts/2024-01-08_Merge_LLMs_with_mergekit%20copy.html) da vardır; ikisi de kaynakta geçer.
- **Kime uygun:** İlk birleştirmeyi denemek isteyenlere.
- **Neden bakmalısın:** Yöntem adlarını çalışan bir tarife bağlar.

### [Smol Vision](https://github.com/merveenoyan/smol-vision)

- **Ne öğretir:** Küçük çok kipli modeller için defter ve betikler.
- **Kime uygun:** Büyük görüntü modeli yerine küçük örnek isteyenlere.
- **Neden bakmalısın:** Konuyu daha ucuz donanımda denemeyi sağlar.

### [Large Multimodal Models — Chip Huyen](https://huyenchip.com/2023/10/10/multimodal.html)

- **Ne öğretir:** Çok kipli sistemlere ve alanın yakın tarihine genel bakış.
- **Kime uygun:** Tek tek model adı ezberlemek yerine harita isteyenlere.
- **Neden bakmalısın:** Parçaları bir hikâyede toplar.

### [Uncensor / abliteration yazısı](https://huggingface.co/blog/mlabonne/abliteration)

- **Ne öğretir:** Yorumlama fikrinin model davranışına uygulanışını. Kaynak başlık sansür kaldırmayı konuşur.
- **Kime uygun:** İç temsil ile davranış arasındaki bağı merak edenlere.
- **Neden bakmalısın:** Yorumlamanın yalnızca izlemek değil, müdahale etmek de olabileceğini gösterir. Güvenlik sınırlarını kaldırmak için kullanılmamalıdır.

### [Intuitive Explanation of SAEs](https://adamkarvonen.github.io/machine_learning/2024/06/11/sae-intuitions.html)

- **Ne öğretir:** SAE’nin neden işe yaradığını sezgisel anlatır.
- **Kime uygun:** Yorumlamaya yeni başlayanlara.
- **Neden bakmalısın:** “Nöron = tek kavram” varsayımının neden yetmediğini gösterir.

### [Scaling test-time compute](https://huggingface.co/spaces/HuggingFaceH4/blogpost-scaling-test-time-compute)

- **Ne öğretir:** Küçük bir modelin, test anında daha çok hesapla zor matematik görevinde nasıl güçlenebileceğini.
- **Kime uygun:** “Daha büyük model mi, daha uzun düşünme mi?” diye soranlara.
- **Neden bakmalısın:** Hesabı yalnızca eğitimde değil, cevap anında da harcayabileceğini gösterir.

Bilimci bölümü bitti. Devam: [LLM Mühendisi](../03-llm-muhendisi/README.md)
