# 3.6 Çıkarım optimizasyonu

**Çıkarım** (*inference*), eğitilmiş modelin cevap üretmesidir. Bu iş pahalıdır. Kuantalama bellek kazandırır. Bunun yanında hız ve maliyet için başka teknikler de vardır.

Kaynak kurs Flash Attention için “karmaşıklığı kareselden doğrusala indirir” der. Daha doğru sezgi şudur: dikkat hesabı hâlâ uzundur, ama bellek trafiği daha akıllı yönetilir. Bu yüzden eğitim ve çıkarım hızlanır. Bu uyarlama, o cümleyi bu sade ve daha dikkatli haliyle anlatır.

## Öğrenme hedefleri

- Flash Attention’ın neden bellek dostu olduğunu görmek
- KV önbelleğin aynı hesabı tekrar etmemeyi sağladığını anlamak
- MQA ve GQA’nın önbelleği neden küçülttüğünü bilmek
- Spekülatif çözmenin küçük model + büyük model iş bölümü olduğunu kavramak

## Flash Attention

Dikkat, uzun metinde pahalıdır. Klasik uygulama ara sonuçları belleğe çok yazar ve okur.

**Flash Attention**, bu trafiği azaltan bir hesap düzenidir. Sonuç aynı kalmaya çalışır, yol daha hızlıdır. Hem eğitimde hem çıkarımda kullanılır.

Analoji: Aynı hesabı yapmak, ama masaya sürekli kâğıt yığmamak.

## Anahtar-değer önbelleği

Üretim sırasında model her yeni jeton için geçmişe yeniden bakmak zorunda kalabilir. **KV önbellek** (*key-value cache*), önceki jetonların dikkat anahtar ve değerlerini saklar. Yeni adım, eski hesabı baştan yapmaz.

Uzun sohbette bu önbellek büyür. Belleğin önemli bir kısmını yer.

- **[Çok sorgulu dikkat (MQA)](https://arxiv.org/abs/1911.02150)**: birçok başlık aynı anahtar/değeri paylaşır. Önbellek küçülür.
- **[Gruplanmış sorgulu dikkat (GQA)](https://arxiv.org/abs/2305.13245)**: başlıklar gruplar halinde paylaşır. Kalite ile bellek arasında orta yol arar.

## Spekülatif çözme

**Spekülatif çözme** (*speculative decoding*): küçük ve hızlı bir model birkaç jetonluk taslak yazar. Büyük model bu taslağı kontrol eder. Doğruysa kabul edilir, yanlışsa düzeltilir.

Amaç, büyük modelin her jetonu tek tek beklemesini azaltmaktır. **EAGLE-3** bu ailede sık anılan bir yöntemdir.

Hugging Face tarafında benzer fikir **assisted generation** diye geçer.

## Mini alıştırma

1. KV cache neden uzun sohbette şişer?
2. Küçük taslak model yanılırsa ne olur?
3. Flash Attention’ı “aynı yemek, daha az bulaşık” diye anlat.

## Öz kontrol

- Inference ile training farkı nedir?
- GQA neyi paylaşır?
- Speculative decoding kaliteyi bozmak zorunda mıdır?

## Kaynaklar

### [Multi-Query Attention paper](https://arxiv.org/abs/1911.02150)

- **Ne öğretir:** MQA’nın asıl makalesi.
- **Kime uygun:** Önbellek küçültmenin kaynağını okumak isteyenlere.
- **Neden bakmalısın:** Paylaşılan anahtar/değer fikrinin nereden geldiğini gösterir.

### [Grouped-Query Attention paper](https://arxiv.org/abs/2305.13245)

- **Ne öğretir:** GQA’nın MQA ile klasik dikkat arasındaki yerini.
- **Kime uygun:** Modern açık modellerin neden GQA kullandığını merak edenlere.
- **Neden bakmalısın:** Birçok güncel model kartında bu kısaltma geçer.

### [GPU Inference — Hugging Face](https://huggingface.co/docs/transformers/main/en/perf_infer_gpu_one)

- **Ne öğretir:** GPU’da çıkarımı hızlandırma.
- **Kime uygun:** Modeli kendi GPU’sunda çalıştıranlara.
- **Neden bakmalısın:** Yavaşlığın modelden mi, ayardan mı geldiğini ayırmaya yardım eder.

### [LLM Inference best practices — Databricks](https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices)

- **Ne öğretir:** Üretimde LLM çıkarımını iyileştirme pratikleri.
- **Kime uygun:** Demo’dan gerçek trafiğe geçenlere.
- **Neden bakmalısın:** Gecikme, verim ve maliyeti birlikte düşünmeni sağlar.

### [Optimizing LLMs for Speed and Memory](https://huggingface.co/docs/transformers/main/en/llm_tutorial_optimization)

- **Ne öğretir:** Kuantalama, Flash Attention ve mimari yeniliklerle hız/bellek.
- **Kime uygun:** Üç ana kolu tek yazıda görmek isteyenlere.
- **Neden bakmalısın:** Bu dersin konularını resmi bir öğreticide toplar.

### [Assisted Generation](https://huggingface.co/blog/assisted-generation)

- **Ne öğretir:** Spekülatif çözmenin Hugging Face hali ve kodu.
- **Kime uygun:** Fikri uygulamada denemek isteyenlere.
- **Neden bakmalısın:** Taslak + kontrol döngüsünü somutlar.

### [EAGLE-3 paper](https://arxiv.org/abs/2503.01840?utm_source=chatgpt.com)

- **Ne öğretir:** EAGLE-3 yöntemini ve bildirilen hız kazançlarını.
- **Kime uygun:** Spekülatif çözmenin güncel bir örneğini okumak isteyenlere.
- **Neden bakmalısın:** Taslak üretiminin neden ayrı bir araştırma konusu olduğunu gösterir.

### [Speculators](https://github.com/vllm-project/speculators)

- **Ne öğretir:** vLLM için spekülatif çözme algoritmalarını kurma, ölçme ve saklama.
- **Kime uygun:** Çıkarım sunucusunda bu tekniği denemek isteyenlere.
- **Neden bakmalısın:** Makaleden sonra mühendislik kutusunu gösterir.

Sonraki ders: [Dağıtım](07-dagitim.md)
