# 2.3 Son eğitim veri setleri

**Son eğitim** (*post-training*), ön eğitimden sonra modeli daha yararlı hale getiren aşamadır. Burada veri artık rastgele paragraf değildir. Daha düzenli örnekler vardır:

- **Gözetimli ince ayar** için: talimat + cevap
- **Tercih hizalama** için: talimat + seçilen cevap + reddedilen cevap

Sohbet verisi, ham metinden çok daha azdır. Bu yüzden tohum örnekler işlenir, çoğaltılır ve süzülür. Amaç doğruluk, çeşitlilik ve zorluk düzeyini artırmaktır.

Kaynak yazarın veri listesi: [LLM Datasets](https://github.com/mlabonne/llm-datasets).

## Öğrenme hedefleri

- Sohbet şablonunun neden gerekli olduğunu anlamak
- Sentetik verinin nasıl üretildiğini bilmek
- Kaliteyi artıran birkaç yöntemi saymak
- Tekrar ve sızıntı süzgeçlerinin işini görmek

## Depolama ve sohbet şablonları

Sohbet verisi çoğu zaman **ShareGPT** veya **OpenAI / Hugging Face** biçiminde saklanır. Eğitimden önce bu kayıtlar bir **sohbet şablonuna** (*chat template*) dökülür. Sık adlar: **ChatML**, **Alpaca**.

Şablon, kimin konuştuğunu özel işaretlerle belli eder. Model, “kullanıcı bitti, şimdi asistan konuşacak” sınırını böyle öğrenir.

Analoji: Tiyatro metni. Karakter adı yazılmazsa kimin konuştuğu karışır.

## Sentetik veri üretimi

**Sentetik veri**, güçlü bir modelin (örneğin GPT-4o gibi) tohum görevlerden soru-cevap üretmesidir. Esnek ve ölçeklenebilir bir yoldur.

Dikkat edilecekler:

- tohum görevler çeşitli olsun
- sistem istemi net olsun
- üretilen cevaplar körü körüne kabul edilmesin

## Veriyi güçlendirme

Var olan örneği daha iyi hale getirmek için:

- **Doğrulanmış çıktı**: birim test veya çözücü ile kontrol
- **Birden fazla cevap + eleme** (*rejection sampling*): birkaç cevap üret, zayıfı at
- **Auto-Evol**: talimatı daha zor ve ayrıntılı hale getirme
- **Düşünce zinciri** (*Chain-of-Thought*): ara adımları yazdırma
- **Branch-Solve-Merge**: parçala, çöz, birleştir
- **Persona**: farklı rol ve üsluplarla çeşitlilik

## Kalite süzme

Klasik süzgeçler:

- kural tabanlı eleme
- birebir veya yakın tekrar silme (**MinHash** veya gömme ile)
- **n-gram dekontaminasyon**: test sorularının eğitime sızmasını azaltmak

Bunlara **ödül modeli** ve **yargıç LLM** eklenebilir. Daha ince ve özelleştirilebilir kalite kontrolü sağlar.

## Mini alıştırma

1. Bir sohbet örneği yaz: sistem, kullanıcı, asistan.
2. Sentetik verinin bir avantajını ve bir riskini söyle.
3. Test setinin eğitime karışması neden hile sayılır?

## Öz kontrol

- Chat template ne işe yarar?
- Rejection sampling neyi seçer?
- Yakın tekrar neden silinir?

## Kaynaklar

### [LLM Datasets](https://github.com/mlabonne/llm-datasets)

- **Ne öğretir:** Son eğitim için veri seti ve araç listesi.
- **Kime uygun:** Hangi açık veriye bakacağını arayanlara.
- **Neden bakmalısın:** Dağınık veri dünyasında bir başlangıç rafı verir.

### [Auto-Evol paper](https://arxiv.org/abs/2406.00770)

- **Ne öğretir:** Talimatları otomatik evrimleştirerek daha zor örnek üretme fikrini.
- **Kime uygun:** Veri kalitesini yöntem olarak merak edenlere.
- **Neden bakmalısın:** “Daha çok örnek” yerine “daha iyi örnek” yaklaşımını gösterir.

### [Synthetic Data Generator](https://huggingface.co/spaces/argilla/synthetic-data-generator)

- **Ne öğretir:** Hugging Face Space üzerinde, doğal dille veri seti kurmayı.
- **Kime uygun:** Kod yazmadan sentetik veri denemek isteyen yeni başlayanlara.
- **Neden bakmalısın:** Fikri tıklayarak görmek, uzun makaleden kolaydır.
- **Not:** Kontrol sırasında bu Space 401 döndü; bağlantı kaynak kurstaki haliyle duruyor. Açılmazsa Distilabel belgelerine geç.

### [NeMo-Curator](https://github.com/NVIDIA/NeMo-Curator)

- **Ne öğretir:** Ön eğitim ve son eğitim verisini hazırlama ve kürasyon çerçevesi.
- **Kime uygun:** Büyük veri hattı kurmak isteyenlere.
- **Neden bakmalısın:** Temizlik ve süzme işini tek seferlik betikten çıkarıp hatta bağlar.

### [Distilabel](https://distilabel.argilla.io/dev/sections/pipeline_samples/)

- **Ne öğretir:** Sentetik veri üretme hatları; UltraFeedback gibi makale tekrarları.
- **Kime uygun:** Üretim hattını örnekle görmek isteyenlere.
- **Neden bakmalısın:** “Hangi adımlar peş peşe gelir?” sorusuna hazır boru hatları verir.

### [Semhash](https://github.com/MinishLab/semhash)

- **Ne öğretir:** Yakın tekrar silme ve dekontaminasyon için sade bir kütüphane.
- **Kime uygun:** Veri setini hızlıca temizlemek isteyenlere.
- **Neden bakmalısın:** Küçük bir araçla sızıntı ve kopya sorununa bakmanı sağlar.

### [Hugging Face — Chat Template](https://huggingface.co/docs/transformers/main/en/chat_templating)

- **Ne öğretir:** Sohbet şablonlarının resmi kullanımı.
- **Kime uygun:** Modeli doğru konuşma biçiminde çalıştırmak isteyenlere.
- **Neden bakmalısın:** Yanlış şablon, iyi modeli bile kötü konuşturabilir.

Sonraki ders: [Gözetimli ince ayar](04-gozetimli-ince-ayar.md)
