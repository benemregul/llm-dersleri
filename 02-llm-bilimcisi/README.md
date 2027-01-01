# 2. LLM Bilimcisi

Bu bölüm, mümkün olduğunca iyi bir LLM kurmayı ve geliştirmeyi anlatır. “Bilimci” burada laboratuvar önlüğü demek değildir. Modelin nasıl öğrendiğini, nasıl ölçüldüğünü ve nasıl küçültüldüğünü anlayan kişidir.

![LLM Bilimcisi yol haritası](../assets/yol-haritasi-bilimci.svg)

```mermaid
flowchart TD
  A[Mimari] --> B[Ön eğitim]
  B --> C[Son eğitim verisi]
  C --> D[Gözetimli ince ayar]
  D --> E[Tercih hizalama]
  E --> F[Değerlendirme]
  F --> G[Kuantalama]
  G --> H[Yeni eğilimler]
```

![Ön eğitimden asistana](../assets/on-egitim-son-egitim.svg)

## Dersler

1. [Mimari](01-mimari.md)
2. [Ön eğitim](02-on-egitim.md)
3. [Son eğitim veri setleri](03-son-egitim-veri-setleri.md)
4. [Gözetimli ince ayar](04-gozetimli-ince-ayar.md)
5. [Tercih hizalama](05-tercih-hizalama.md)
6. [Değerlendirme](06-degerlendirme.md)
7. [Kuantalama](07-kuantalama.md)
8. [Yeni eğilimler](08-yeni-egilimler.md)

## Pratik not

Çoğu kişi sıfırdan dev model eğitmez. Yine de ön eğitimi bilmek gerekir: modelin bilgisi, sınırı ve maliyeti oradan gelir. Küçük modellerle (< 1 milyar parametre) hobi ölçeğinde deneme yapılabilir.

Uygulama kurmak istiyorsan 2.1, 2.6 ve 2.7’yi oku, sonra [LLM Mühendisi](../03-llm-muhendisi/README.md) bölümüne geç.

## Bölüm sonu öz kontrol

1. Jetonlama neden gerekir?
2. Ön eğitim ile ince ayar arasındaki fark nedir?
3. LoRA neden tüm ağırlıkları değiştirmez?
4. Bir benchmark skoru neden tek başına yeterli değildir?
5. Kuantalama neyi küçültür?
