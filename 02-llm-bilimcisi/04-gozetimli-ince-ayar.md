# 2.4 Gözetimli ince ayar

**Gözetimli ince ayar** (*Supervised Fine-Tuning*, SFT), taban modeli yardımcı bir asistana çevirir. Model, soruya cevap vermeyi ve talimat izlemeyi öğrenir.

Bu süreçte model, cevap biçimini öğrenir ve ön eğitimde gördüğü bilginin bir kısmını yeniden kullanır. Yeni bilgi eklemek mümkündür ama yüzeysel kalabilir. Tamamen yeni bir dili yalnızca SFT ile öğretmek zordur.

Kaynak kursun net kuralı: **parametre avından önce veri kalitesi**.

![Tam ince ayar ve LoRA](../assets/lora-fikri.svg)

## Öğrenme hedefleri

- Tam ince ayar ile LoRA / QLoRA farkını bilmek
- Öğrenme oranı, yığın boyutu ve epoch gibi ayarları tanımak
- DeepSpeed ve FSDP’nin neden kullanıldığını görmek
- Eğitim sırasında hangi bozulma işaretlerine bakılacağını saymak

## Eğitim teknikleri

- **Tam ince ayar** (*full fine-tuning*): tüm ağırlıklar güncellenir. İyi sonuç verebilir, çok hesap ister.
- **LoRA** (*Low-Rank Adaptation*): ana ağırlıklar donar. Küçük adaptör matrisleri eğitilir. Bellek düşer.
- **QLoRA**: ana modeli 4 bitte tutar, üstüne LoRA ekler. VRAM daha da azalır.

Bu teknikler sık kullanılan çerçevelerde vardır: [TRL](https://huggingface.co/docs/trl/en/index), [Unsloth](https://docs.unsloth.ai/), [Axolotl](https://axolotl.ai/).

Analoji: Tam ince ayar, kitabın tüm sayfalarını yeniden yazmaktır. LoRA, kenara not eklemektir. Kitap durur, notlar değişir.

## Eğitim parametreleri

Sık ayarlar:

- **öğrenme oranı** ve zamanlayıcı
- **yığın boyutu** (*batch size*)
- **gradyan biriktirme**: küçük yığınları toplayıp büyük yığın etkisi yaratmak
- **epoch**: verinin kaç kez görüldüğü
- **eniyileyici**: örneğin 8 bit AdamW
- **weight decay**: büyük ağırlıklara ceza
- **ısınma adımları**

LoRA’nın ek üç ayarı:

- **rank**: genelde 16–128. Adaptörün kapasitesi.
- **alpha**: çoğu zaman rank’in 1–2 katı. Güncellemenin ölçeği.
- **hedef modüller**: hangi katmanlara adaptör konacağı.

## Dağıtık eğitim

Birden fazla GPU için **DeepSpeed** veya **FSDP** kullanılır.

DeepSpeed’in **ZeRO** aşamaları, eğitim durumunu parçalayarak belleği azaltır. Aşama yükseldikçe bellek kazancı artar, iletişim maliyeti de değişir.

Her iki yol da **gradyan kontrol noktası** (*gradient checkpointing*) kullanabilir: ara sonuçları saklamak yerine gerektiğinde yeniden hesaplamak.

## İzleme

Bakılacaklar:

- kayıp eğrisi
- öğrenme oranı takvimi
- gradyan normu

Sık sorunlar: kayıp sıçraması, gradyan patlaması, kalitenin sessizce düşmesi.

## Mini alıştırma

1. LoRA neden “daha az parametre eğitmek” demektir?
2. Rank’i çok büyütürsen ne artar?
3. Veri kötüyse öğrenme oranını kurcalamak neden ilk iş olmamalıdır?

## Öz kontrol

- QLoRA, LoRA’dan neyi farklı yapar?
- Gradient accumulation ne kazandırır?
- SFT yeni bir dili neden zor öğretir?

## Kaynaklar

### [TRL](https://huggingface.co/docs/trl/en/index)

- **Ne öğretir:** Hugging Face’in ince ayar ve hizalama kütüphanesi.
- **Kime uygun:** SFT, DPO gibi işleri standart kodla yapmak isteyenlere.
- **Neden bakmalısın:** Birçok eğitim tarifi bu kütüphanenin üstüne kurulur.

### [Unsloth](https://docs.unsloth.ai/)

- **Ne öğretir:** Daha hızlı ve daha az bellekli ince ayar.
- **Kime uygun:** Colab gibi sınırlı GPU’da deneme yapanlara.
- **Neden bakmalısın:** Aynı işi daha küçük kaynakla bitirmeye yardım eder.

### [Axolotl](https://axolotl.ai/)

- **Ne öğretir:** Yapılandırma dosyasıyla ince ayar çerçevesi.
- **Kime uygun:** YAML ile deneyi tekrarlamak isteyenlere.
- **Neden bakmalısın:** Dağıtık eğitim ve veri biçimleri için olgun bir yoldur.

### [Fine-tune Llama 3.1 with Unsloth](https://huggingface.co/blog/mlabonne/sft-llama3)

- **Ne öğretir:** Llama 3.1’i Unsloth ile verimli SFT etme uygulaması.
- **Kime uygun:** İlk gerçek ince ayarını yapmak isteyenlere.
- **Neden bakmalısın:** LoRA ayarı, sohbet şablonu ve kayıt adımlarını uçtan uca gösterir.

Aynı işin blog ve Colab hali [defterler sayfasında](../04-defterler-ve-araclar/README.md) durur.

### [Axolotl dokümantasyonu](https://axolotl-ai-cloud.github.io/axolotl/)

- **Ne öğretir:** Dağıtık eğitim ve veri biçimleri hakkında ayrıntı.
- **Kime uygun:** Tek GPU’dan çok GPU’ya geçmek isteyenlere.
- **Neden bakmalısın:** Ayar dosyasının hangi alanı ne işe yarar, orada yazar.

### [Mastering LLMs — Hamel Husain](https://parlance-labs.com/education/)

- **Ne öğretir:** İnce ayar yanında RAG, değerlendirme, uygulama ve istem mühendisliği kaynakları.
- **Kime uygun:** Tek bir yazı değil, düzenli bir okuma listesi isteyenlere.
- **Neden bakmalısın:** SFT’yi tek başına değil, ürün bağlamında düşünmeni sağlar.

### [LoRA insights — Sebastian Raschka](https://lightning.ai/pages/community/lora-insights/)

- **Ne öğretir:** LoRA ayarlarını pratikte nasıl seçeceğine dair notlar.
- **Kime uygun:** Rank ve hedef modül seçiminde kaybolanlara.
- **Neden bakmalısın:** Varsayılan ayarı körü körüne kopyalamak yerine nedenini görürsün.

Sonraki ders: [Tercih hizalama](05-tercih-hizalama.md)
