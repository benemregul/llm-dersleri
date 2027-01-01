# 2.2 Modelleri ön eğitmek

**Ön eğitim** (*pre-training*), modele çok büyük ham metin gösterip “sıradaki jeton ne?” diye öğretmektir. Bu iş pahalıdır ve çok bilgisayar ister. Bu kursun asıl pratiği değildir. Yine de modelin nereden geldiğini bilmek gerekir.

Kaynak kursta örnek olarak Llama 3.1’in 15 trilyon jetonla eğitildiği söylenir. Bağlantı olarak verilen makale [2307.09288](https://arxiv.org/abs/2307.09288) aslında Llama 2 raporudur; kaynak listedeki bağlantı korunmuştur. Llama 3.1 için ayrıca model kartına bakmak gerekir.

Küçük modellerle (< 1B parametre) hobi ölçeğinde ön eğitim denenebilir.

## Öğrenme hedefleri

- Ön eğitim verisinin neden temizlenmesi gerektiğini anlamak
- Veri, boru hattı ve tensör paralelliğini ayırmak
- Öğrenme oranı, kırpma ve karışık hassasiyetin ne işe yaradığını bilmek
- Eğitim sırasında hangi işaretlere bakılacağını saymak

## Veri hazırlığı

Ön eğitim verisi büyüktür ve karışıktır. İyi bir hat şunları yapar:

- toplama
- temizleme
- tekrarları silme (**deduplikasyon**)
- jetonlama
- düşük kaliteli veya sorunlu içeriği süzme

Analoji: Büyük bir kütüphane kurmak. Her kitabı rafa koymak yetmez. Yırtık, kopya ve sahte kitapları ayıklamak gerekir.

## Dağıtık eğitim

Tek GPU çoğu büyük modele yetmez. İş bölünür:

- **Veri paralelliği** (*data parallel*): aynı modelin kopyaları farklı veri yığınlarını işler.
- **Boru hattı paralelliği** (*pipeline parallel*): katmanlar farklı GPU’lara yayılır.
- **Tensör paralelliği** (*tensor parallel*): tek bir büyük işlemin parçaları bölünür.

Bu düzen, GPU’lar arasında hızlı iletişim ve dikkatli bellek yönetimi ister.

## Eğitim optimizasyonu

Sık kullanılan fikirler:

- **Uyarlanır öğrenme oranı** ve **ısınma** (*warm-up*): başta küçük adım, sonra asıl tempo.
- **Gradyan kırpma** (*gradient clipping*): bir anda çok büyük güncellemeyi kesmek.
- **Normalizasyon**: sayıları daha kararlı aralıkta tutmak.
- **Karışık hassasiyet** (*mixed precision*): bazı hesapları 16 bitte yapmak; bellek ve hız kazancı.
- **AdamW** ve **Lion** gibi eniyileyiciler, ayarları özenle seçilmiş hiperparametrelerle.

## İzleme

Eğitim kör uçuş olmamalıdır. İzlenenler:

- kayıp eğrisi
- gradyan büyüklüğü
- GPU kullanımı
- dağıtık işte kopan iletişim
- darboğaz profili: hesap mı yavaş, iletişim mi?

## Mini alıştırma

1. Ön eğitim ile okul dersi arasındaki farkı bir cümlede yaz.
2. Veri paralelliğini “aynı kitabı okuyan dört öğrenci” diye anlat.
3. Kayıp birden fırlarsa ilk bakacağın iki işaret nedir?

## Öz kontrol

- Neden ham internet metni olduğu gibi kullanılmaz?
- Pipeline parallel neyi böler?
- Warm-up neden vardır?

## Kaynaklar

### [Llama 2 / kaynak listedeki 15T notu](https://arxiv.org/abs/2307.09288)

- **Ne öğretir:** Açık ağırlıklı büyük bir dil modelinin eğitim raporunu.
- **Kime uygun:** Ön eğitimin ölçeğini merak edenlere.
- **Neden bakmalısın:** Veri, güvenlik ve değerlendirme kararlarının bir raporda nasıl yazıldığını görürsün. Kaynak kurstaki “Llama 3.1 / 15T” cümlesi bu bağlantıyla verilmiştir.

### [FineWeb](https://huggingface.co/spaces/HuggingFaceFW/blogpost-fineweb-v1)

- **Ne öğretir:** Büyük bir ön eğitim veri setinin nasıl kurulduğunu; FineWeb-Edu adlı daha temiz alt kümeyi.
- **Kime uygun:** “İyi veri nasıl seçilir?” diye soranlara.
- **Neden bakmalısın:** Süzgeçlerin model kalitesine etkisini somut örnekle gösterir.

### [RedPajama v2](https://www.together.ai/blog/redpajama-data-v2)

- **Ne öğretir:** Büyük ölçekli bir ön eğitim veri setini ve kalite süzgeçlerini.
- **Kime uygun:** Veri hazırlığının ayrıntısına inmek isteyenlere.
- **Neden bakmalısın:** Açık veri işinin hangi kalite sinyallerine baktığını anlatır.

### [nanotron](https://github.com/huggingface/nanotron)

- **Ne öğretir:** Hugging Face’in sade LLM eğitim kod tabanını. [SmolLM2](https://github.com/huggingface/smollm) bu çizgide üretilmiştir.
- **Kime uygun:** Küçük ölçekte eğitim kodu okumak isteyenlere.
- **Neden bakmalısın:** Dev şirket kodu yerine daha okunur bir iskelet sunar.

### [SmolLM2](https://github.com/huggingface/smollm)

- **Ne öğretir:** Küçük, açık bir model ailesinin veri ve eğitim tarafını.
- **Kime uygun:** Hobi ölçeğinde ön eğitimi merak edenlere.
- **Neden bakmalısın:** “Küçük model de ciddi veri ister” fikrini somutlar.

### [Parallel training — Chenyan Xiong](https://www.andrew.cmu.edu/course/11-667/lectures/W10L2%20Scaling%20Up%20Parallel%20Training.pdf)

- **Ne öğretir:** Paralellik ve ölçekleme tekniklerine ders notu tadında bakış.
- **Kime uygun:** Dağıtık eğitimin haritasını görmek isteyenlere.
- **Neden bakmalısın:** Üç paralellik türünü tek yerde toplar.

### [Distributed training survey](https://arxiv.org/abs/2407.20018)

- **Ne öğretir:** LLM’leri dağıtık sistemlerde verimli eğitmeye dair bir tarama.
- **Kime uygun:** Konuyu makale düzeyinde toparlamak isteyenlere.
- **Neden bakmalısın:** Tek bir yönteme saplanmadan alanın haritasını verir.

### [OLMo 2](https://allenai.org/olmo)

- **Ne öğretir:** Model, veri, eğitim ve değerlendirme kodu açık bir dil modeli çalışmasını.
- **Kime uygun:** “Açık model”in gerçekten ne kadar açık olduğunu görmek isteyenlere.
- **Neden bakmalısın:** Yalnızca ağırlık değil, sürecin de paylaşıldığı bir örnektir.

### [LLM360](https://www.llm360.ai/)

- **Ne öğretir:** Eğitim kodu, veri hazırlığı, metrik ve modelleri birlikte sunan açık bir çerçeve.
- **Kime uygun:** Ön eğitimi uçtan uca izlemek isteyenlere.
- **Neden bakmalısın:** Ara kontrol noktaları sayesinde eğitimin nasıl ilerlediği görülebilir.

Sonraki ders: [Son eğitim veri setleri](03-son-egitim-veri-setleri.md)
