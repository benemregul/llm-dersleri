# 2.5 Tercih hizalama

**Tercih hizalama** (*preference alignment*), son eğitimin ikinci sahnesidir. Amaç, modelin cevaplarını insan tercihine yaklaştırmaktır.

İlk fikir şuydu: üslubu düzeltmek, zehirli veya uydurma cevabı azaltmak. Bugün bu aşama, modelin işe yararlığını ve başarısını artırmak için de kullanılır.

SFT’de tek bir “doğru cevap” vardır. Hizalamada birçok algoritma vardır. Bu ders üçüne odaklanır: **DPO**, **GRPO**, **PPO**.

## Öğrenme hedefleri

- Seçilen / reddedilen cevap çiftinin ne olduğunu bilmek
- DPO’nun neden ödül modeli istemediğini anlamak
- Ödül modeli ile pekiştirmeli öğrenmeyi ayırmak
- Sohbet modeli ile akıl yürütme modeli için hangi yolun daha sık seçildiğini görmek

## Eleme örneklemesi

**Eleme örneklemesi** (*rejection sampling*): her istem için model birkaç cevap üretir. Cevaplar puanlanır. İyi olan “seçilen”, kötü olan “reddedilen” olur.

Bu veri **on-policy** olabilir: cevaplar, eğitilen modelin kendisinden gelir. Bu, hizalamayı daha kararlı kılabilir.

## DPO

**Doğrudan tercih optimizasyonu** (*Direct Preference Optimization*, [DPO](https://arxiv.org/abs/2305.18290)), seçilen cevabın olasılığını reddedilene göre yükseltir.

Ödül modeli eğitmek gerekmez. Bu yüzden pekiştirmeli öğrenmeden daha ucuzdur. Kalite bazen biraz daha düşük kalabilir. Sohbet modeli yapmak için sık seçilir.

Analoji: Öğretmene “şu kompozisyon bundan daha iyi” demek. Öğretmen ayrı bir not defteri tutmadan, iki yazıyı doğrudan karşılaştırır.

## Ödül modeli

**Ödül modeli** (*reward model*), insan geri bildirimiyle eğitilir ve bir cevabın ne kadar tercih edileceğini tahmin eder.

Ölçekli eğitim için [TRL](https://huggingface.co/docs/trl/en/index), [verl](https://github.com/volcengine/verl) ve [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF) kullanılabilir.

## Pekiştirmeli öğrenme

**Pekiştirmeli öğrenme** (*Reinforcement Learning*, RL), modeli deneme-yanılma ile günceller. Amaç ödülü artırmak, ama ilk davranıştan da çok kopmamaktır.

- **[PPO](https://arxiv.org/abs/1707.06347)**: klasik ve dikkatli ayar isteyen bir yöntem.
- **[GRPO](https://arxiv.org/abs/2402.03300)**: grup içi karşılaştırmayla ilerleyen, akıl yürütme modellerinde sık anılan bir yöntem.

Ödül, bir ödül modelinden veya kural tabanlı bir fonksiyondan gelebilir. Bu yollar pahalıdır. Öğrenme oranı, yığın boyutu ve kırpma aralığı özen ister. Akıl yürütme modeli için daha uygundur.

## Mini alıştırma

1. Aynı soruya iki cevap yaz: biri seçilen, biri reddedilen.
2. DPO neden “ödül modeli yok” diye anılır?
3. Sohbet üslubu için DPO, uzun matematik için RL neden daha sık konuşulur?

## Öz kontrol

- Chosen / rejected çifti nedir?
- Reward model ne tahmin eder?
- PPO neden “dikkatli ayar” ister?

## Kaynaklar

### [DPO paper](https://arxiv.org/abs/2305.18290)

- **Ne öğretir:** DPO yönteminin asıl makalesi.
- **Kime uygun:** Yöntemin neden işe yaradığını kaynaktan okumak isteyenlere.
- **Neden bakmalısın:** Blog özetinden sonra asıl iddiayı görmek için.

### [TRL](https://huggingface.co/docs/trl/en/index)

- **Ne öğretir:** DPO ve benzeri eğitim tarifleri.
- **Kime uygun:** Hizalamayı kodla denemek isteyenlere.
- **Neden bakmalısın:** Tercih eğitiminin pratik kapısıdır.

### [verl](https://github.com/volcengine/verl)

- **Ne öğretir:** Ölçekli pekiştirmeli öğrenme çerçevesi.
- **Kime uygun:** RLHF’yi daha büyük düzende düşünenlere.
- **Neden bakmalısın:** Tek GPU denemesinden üretim ölçeğine geçiş fikrini gösterir.

### [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF)

- **Ne öğretir:** Açık kaynak RLHF eğitim çerçevesi.
- **Kime uygun:** Ödül modeli ve RL hattını incelemek isteyenlere.
- **Neden bakmalısın:** Hizalamanın yalnızca DPO’dan ibaret olmadığını gösterir.

### [GRPO paper](https://arxiv.org/abs/2402.03300)

- **Ne öğretir:** GRPO yönteminin makalesi.
- **Kime uygun:** Akıl yürütme modellerindeki RL fikrini merak edenlere.
- **Neden bakmalısın:** Grup karşılaştırmasının neden bellek kazandırdığını anlamak için.

### [PPO paper](https://arxiv.org/abs/1707.06347)

- **Ne öğretir:** PPO’nun klasik makalesi.
- **Kime uygun:** RL hizalamanın temel algoritmasını görmek isteyenlere.
- **Neden bakmalısın:** Birçok RLHF anlatısı hâlâ PPO dilini kullanır.

### [Illustrating RLHF](https://huggingface.co/blog/rlhf)

- **Ne öğretir:** Ödül modeli ve RL ile ince ayarı görsellerle.
- **Kime uygun:** RLHF’ye ilk kez bakanlara.
- **Neden bakmalısın:** Üç aşamalı klasik hattı sadeleştirir: SFT, ödül, RL.

### [LLM Training: RLHF and Its Alternatives](https://magazine.sebastianraschka.com/p/llm-training-rlhf-and-its-alternatives)

- **Ne öğretir:** RLHF sürecini ve RLAIF gibi alternatifleri.
- **Kime uygun:** “İnsan yerine model geri bildirimi olur mu?” diye soranlara.
- **Neden bakmalısın:** Tek bir yönteme kilitlenmeden seçenekleri görürsün.

### [Preference Tuning LLMs](https://huggingface.co/blog/pref-tuning)

- **Ne öğretir:** DPO, IPO ve KTO karşılaştırması.
- **Kime uygun:** Hangi tercih algoritmasını seçeceğini düşünenlere.
- **Neden bakmalısın:** Veri biçimi değişince algoritmanın da değişebileceğini gösterir.

### [Fine-tune with DPO](https://mlabonne.github.io/blog/posts/Fine_tune_Mistral_7b_with_DPO.html)

- **Ne öğretir:** Mistral-7B’yi DPO ile hizalama uygulaması. Örnek model: [NeuralHermes-2.5](https://huggingface.co/mlabonne/NeuralHermes-2.5-Mistral-7B).
- **Kime uygun:** SFT sonrası ilk hizalamayı yapmak isteyenlere.
- **Neden bakmalısın:** Tercih verisinin gerçek bir modelde nasıl kullanıldığını gösterir.

### [NeuralHermes-2.5](https://huggingface.co/mlabonne/NeuralHermes-2.5-Mistral-7B)

- **Ne öğretir:** DPO ile üretilmiş örnek bir model kartı.
- **Kime uygun:** Sonuç modelin nasıl paylaşıldığını görmek isteyenlere.
- **Neden bakmalısın:** Eğitim yazısının çıktısını somutlar.

### [Fine-tune with GRPO](https://huggingface.co/learn/llm-course/en/chapter12/5)

- **Ne öğretir:** Küçük bir modeli GRPO ile eğitme alıştırması.
- **Kime uygun:** RL hizalamayı küçük ölçekte denemek isteyenlere.
- **Neden bakmalısın:** Makaleden sonra elde bir tur atmanı sağlar.

### [DPO Wandb logs](https://wandb.ai/alexander-vishnevskiy/dpo/reports/TRL-Original-DPO--Vmlldzo1NjI4MTc4)

- **Ne öğretir:** DPO sırasında izlenen ana metrikler ve beklenen eğilimler.
- **Kime uygun:** Eğitim grafiğine bakıp “bu normal mi?” diye soranlara.
- **Neden bakmalısın:** Yalnızca kayba bakmak DPO’da yetmez; tercih metrikleri de izlenir.

Sonraki ders: [Değerlendirme](06-degerlendirme.md)
