# 1. Temeller

Bu bölüm isteğe bağlıdır. LLM’lerin dayandığı zemini kurar: matematik, Python, sinir ağları ve doğal dil işleme (NLP).

NLP (*Natural Language Processing*), bilgisayarın insan dilini işlemesidir. LLM’ler bu alanın büyük modelleridir.

![Temeller yol haritası](../assets/yol-haritasi-temeller.svg)

```mermaid
flowchart LR
  M[Matematik] --> P[Python]
  P --> S[Sinir ağları]
  S --> N[NLP]
```

## Dersler

1. [Matematik](01-matematik.md) — Vektör, türev, olasılık. Modelin “sayılarla düşünmesi” buradan gelir.
2. [Python](02-python.md) — Veriyi okumak, çizmek ve basit model kurmak.
3. [Sinir ağları](03-sinir-aglari.md) — Katmanlar, hata, öğrenme.
4. [Doğal dil işleme](04-dogal-dil-isleme.md) — Metni sayıya çevirmenin eski ve hâlâ yararlı yolları.

## Bu bölümü ne zaman atlayabilirsin?

- Python ile veri okuyabiliyorsan 1.2’yi hızlı geç.
- Sinir ağının katman ve kayıp fikrini biliyorsan 1.3’ü özetle.
- Kelime gömme ve RNN adını biliyorsan 1.4’ü kısa tut.

Yine de 1.1’deki vektör fikri, sonraki tüm derslerde işine yarar.

## Bölüm sonu öz kontrol

1. Bir vektör ile bir matris arasındaki fark nedir?
2. Eğitim, doğrulama ve test kümesi neden ayrıdır?
3. Aşırı öğrenme (*overfitting*) ne demektir?
4. Kelime gömme, kelimeyi neden bir sayı listesine çevirir?

Sonraki durak: [LLM Bilimcisi](../02-llm-bilimcisi/README.md) veya doğrudan [LLM Mühendisi](../03-llm-muhendisi/README.md).
