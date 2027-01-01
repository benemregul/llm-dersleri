# 2.6 Değerlendirme

LLM’yi güvenilir ölçmek zordur, ama şarttır. Ölçüm; veri üretimini, eğitimi ve “model gerçekten iyileşti mi?” sorusunu yönlendirir.

İyi bir ölçüm, veri karışımını, kaliteyi ve eğitim ayarını değiştirmene yardım eder.

Unutmaman gereken kural **Goodhart yasasıdır**: bir ölçü hedef haline gelince, iyi ölçü olmaktan çıkar. Model yalnızca sınava çalışırsa gerçek işte zayıf kalabilir.

## Öğrenme hedefleri

- Otomatik benchmark’ın gücünü ve sınırını bilmek
- İnsan değerlendirmesinin ne zaman daha uygun olduğunu görmek
- Yargıç modelin yanlılığını fark etmek
- Hata örüntüsünden eğitim kararı çıkarmak

## Otomatik benchmark

**Benchmark**, seçilmiş sorular ve bir puan kuralıdır. Örnek: **MMLU**.

İyi olduğu yer: net, kapalı görevler.  
Zayıf olduğu yer: yaratıcılık, üslup, uzun iş.  
Risk: **veri kirlenmesi** (*contamination*). Test sorusu eğitime sızmış olabilir.

## İnsan değerlendirmesi

İnsanlar modele soru sorar ve cevabı puanlar. Yöntemler:

- hızlı “his” kontrolü (*vibe check*)
- yazılı yönergeyle sistemli etiketleme
- büyük topluluk oyu (**arena**)

Öznel işlerde daha uygundur. Olgusal doğrulukta tek başına yetmeyebilir.

## Model tabanlı değerlendirme

Bir **yargıç model** veya **ödül modeli**, başka bir modelin çıktısını puanlar. İnsan tercihiyle çoğu zaman uyumludur.

Zayıf yanları:

- kendi üslubuna benzeyen cevabı kayırmak
- aynı cevaba her seferinde aynı puanı vermemek

## Geri bildirim sinyali

Hata türlerine bak:

- karmaşık talimatı izleyememek
- belirli bir bilgi eksiği
- tuzak soruya kanmak

Bu bakış, “skor 2 puan düştü” demekten daha yararlıdır. Sonraki veri ve eğitim kararı buradan çıkar.

## Mini alıştırma

1. Kendi işin için 5 soruluk küçük bir sınav yaz.
2. Bu sınavda otomatik puan mı, insan puanı mı daha doğru olur?
3. Goodhart yasasını bir okul örneğiyle anlat.

## Öz kontrol

- Contamination nedir?
- Arena neyi ölçer?
- Yargıç model neden tek başına hakem olamaz?

## Kaynaklar

### [LLM evaluation guidebook](https://huggingface.co/spaces/OpenEvals/evaluation-guidebook)

- **Ne öğretir:** Değerlendirmeyi pratik tavsiyelerle genişçe.
- **Kime uygun:** “Modelimi nasıl ölçerim?” diye başlayanlara.
- **Neden bakmalısın:** Tek bir skora indirgemeden ölçme planı kurmana yardım eder.

### [Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard)

- **Ne öğretir:** Açık modelleri tekrarlanabilir otomatik testlerle karşılaştırma.
- **Kime uygun:** Modelleri kaba bir sıraya koymak isteyenlere.
- **Neden bakmalısın:** Ortak bir cetvel verir; ama tek gerçek değildir.

### [Language Model Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness)

- **Ne öğretir:** Otomatik benchmark çalıştırmak için yaygın çerçeve.
- **Kime uygun:** Kendi modelini standart görevlerde denemek isteyenlere.
- **Neden bakmalısın:** Birçok açık değerlendirme bu iskeleti kullanır.

### [Lighteval](https://github.com/huggingface/lighteval)

- **Ne öğretir:** Hugging Face’in değerlendirme çerçevesi; model tabanlı ölçümü de kapsar.
- **Kime uygun:** Harness’e alternatif arayanlara.
- **Neden bakmalısın:** Yalnızca kapalı soru değil, yargıçlı ölçümü de düşünmeni sağlar.

### [Chatbot Arena](https://lmarena.ai/)

- **Ne öğretir:** İnsanların iki modeli karşılaştırdığı Elo tipi sıralama.
- **Kime uygun:** Genel sohbet kalitesini merak edenlere.
- **Neden bakmalısın:** Benchmark skorunun göremediği tercih farkını gösterir.

Sonraki ders: [Kuantalama](07-kuantalama.md)
