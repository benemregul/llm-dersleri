<p align="center">
  <img src="assets/banner.svg" alt="LLM Dersleri" width="720"/>
</p>

# LLM Dersleri

Bu depo, büyük dil modellerini (**LLM**, *Large Language Model*) sade Türkçe ile öğrenmek için hazırlanmış bir kurstur.

LLM, çok büyük metin yığınından “sıradaki kelime ne olur?” diye öğrenen bir yazılım modelidir. Sohbet botu, çeviri, kod yazma ve belge özetleme gibi işlerde kullanılır.

Bu kurs, [Maxime Labonne’un LLM Course](https://github.com/mlabonne/llm-course) çalışmasının **özgün bir Türkçe uyarlamasıdır**. Metinler birebir çeviri değildir. Amaç, aynı konuları daha yavaş, daha açıklayıcı ve alıştırmalı anlatmaktır.

Kaynak kurs her zaman ücretsiz kalır. Daha uzun bir İngilizce anlatım için yazarın [DeepWiki](https://deepwiki.com/mlabonne/llm-course/) sayfasına bakabilirsin. Uygulamalı bir kitap istersen yazarın ortak yazdığı [LLM Engineer's Handbook](https://packt.link/a/9781836200079) ([Amazon](https://a.co/d/a2M67rE)) vardır. Bu Türkçe kurs da ücretsizdir.

Yazarın diğer sayfaları: [X / Twitter](https://twitter.com/maximelabonne), [Hugging Face](https://huggingface.co/mlabonne), [blog](https://mlabonne.github.io/blog).

## Bu kurs kime göre?

- LLM adını duydun ama içinin nasıl çalıştığını bilmiyorsun.
- İngilizce kaynaklar ağır geliyor.
- Hem modeli anlamak hem de uygulama kurmak istiyorsun.

Kod bilmek işe yarar, ama ilk dersler kodsuz da okunabilir. Takıldığın terim için [sözlüğe](sozluk.md) bak.

## Öğrenme yolu

![Genel öğrenme yolu](assets/yol-haritasi-genel.svg)

```mermaid
flowchart LR
  A[1. Temeller<br/>isteğe bağlı] --> B[2. LLM Bilimcisi<br/>modeli anlamak]
  A --> C[3. LLM Mühendisi<br/>uygulama kurmak]
  B --> C
```

Üç bölüm vardır:

1. **[Temeller](01-temeller/README.md)** — Matematik, Python, sinir ağları ve doğal dil işleme. Zorunlu değildir; ihtiyaç oldukça dön.
2. **[LLM Bilimcisi](02-llm-bilimcisi/README.md)** — Daha iyi model üretmek: mimari, eğitim, veri, ince ayar, hizalama, ölçme, küçültme.
3. **[LLM Mühendisi](03-llm-muhendisi/README.md)** — LLM ile uygulama yapmak: çalıştırma, RAG, ajan, dağıtım, güvenlik.

Pratik defterler ve hazır araçlar için: **[Defterler ve araçlar](04-defterler-ve-araclar/README.md)**.

Tüm dış bağlantıların kısa listesi: **[Kaynak dizini](kaynaklar.md)**.

## Nasıl çalışmalısın?

1. Bir dersi oku. Jargon ilk geçtiği yerde açıklanır.
2. Diyagrama bak. Kutular azdır; akış net olsun diye sadeleştirildi.
3. Mini alıştırmayı veya öz kontrol sorularını dene.
4. Kaynak listesinden **bir** bağlantı seç. Hepsini aynı gün bitirmek zorunda değilsin.
5. Anlamadığın terimi sözlükte ara.

Her kaynakta üç şey yazılır: ne öğretir, kime uygundur, neden bakmalısın. Dış metinler kopyalanmaz; bağlantı korunur.

## İçindekiler

### 1. Temeller

| Ders | Konu |
|------|------|
| [1.1 Matematik](01-temeller/01-matematik.md) | Doğrusal cebir, kalkülüs, olasılık |
| [1.2 Python](01-temeller/02-python.md) | Dil, veri kütüphaneleri, basit makine öğrenmesi |
| [1.3 Sinir ağları](01-temeller/03-sinir-aglari.md) | Katman, kayıp, aşırı öğrenme, MLP |
| [1.4 Doğal dil işleme](01-temeller/04-dogal-dil-isleme.md) | Metin temizliği, gömme, RNN |

### 2. LLM Bilimcisi

| Ders | Konu |
|------|------|
| [2.1 Mimari](02-llm-bilimcisi/01-mimari.md) | Transformer, jeton, dikkat, örnekleme |
| [2.2 Ön eğitim](02-llm-bilimcisi/02-on-egitim.md) | Veri, dağıtık eğitim, izleme |
| [2.3 Son eğitim veri setleri](02-llm-bilimcisi/03-son-egitim-veri-setleri.md) | Sohbet şablonu, sentetik veri, süzme |
| [2.4 Gözetimli ince ayar](02-llm-bilimcisi/04-gozetimli-ince-ayar.md) | SFT, LoRA, QLoRA |
| [2.5 Tercih hizalama](02-llm-bilimcisi/05-tercih-hizalama.md) | DPO, GRPO, PPO |
| [2.6 Değerlendirme](02-llm-bilimcisi/06-degerlendirme.md) | Benchmark, insan, yargıç model |
| [2.7 Kuantalama](02-llm-bilimcisi/07-kuantalama.md) | Daha küçük sayı hassasiyeti |
| [2.8 Yeni eğilimler](02-llm-bilimcisi/08-yeni-egilimler.md) | Birleştirme, çok kipli model, yorumlama |

### 3. LLM Mühendisi

| Ders | Konu |
|------|------|
| [3.1 LLM çalıştırma](03-llm-muhendisi/01-llm-calistirma.md) | API, yerel model, istem, yapılandırılmış çıktı |
| [3.2 Vektör deposu](03-llm-muhendisi/02-vektor-deposu.md) | Belge, parça, gömme, vektör veritabanı |
| [3.3 RAG](03-llm-muhendisi/03-rag.md) | Getirme destekli üretim |
| [3.4 İleri RAG](03-llm-muhendisi/04-ileri-rag.md) | Sorgu kurma, araç, son işleme, DSPy |
| [3.5 Ajanlar](03-llm-muhendisi/05-ajanlar.md) | Düşün-eylem-gözlem döngüsü |
| [3.6 Çıkarım optimizasyonu](03-llm-muhendisi/06-cikarim-optimizasyonu.md) | Flash Attention, KV önbellek, spekülatif çözme |
| [3.7 Dağıtım](03-llm-muhendisi/07-dagitim.md) | Yerel, demo, sunucu, uç cihaz |
| [3.8 Güvenlik](03-llm-muhendisi/08-guvenlik.md) | İstem saldırısı, arka kapı, savunma |

### Yardımcı sayfalar

- [Sözlük](sozluk.md)
- [Defterler ve araçlar](04-defterler-ve-araclar/README.md)
- [Kaynak dizini](kaynaklar.md)
- [Lisans](LICENSE)
- [Kaynak ve teşekkür](NOTICE)

## Diyagramlar

Görseller bu uyarlama için yeniden çizildi. Kaynak kurstaki PNG yol haritaları kullanılmadı.

| Dosya | Ne gösterir |
|-------|-------------|
| [assets/banner.svg](assets/banner.svg) | Kurs kapağı |
| [assets/yol-haritasi-genel.svg](assets/yol-haritasi-genel.svg) | Üç bölümlük yol |
| [assets/yol-haritasi-temeller.svg](assets/yol-haritasi-temeller.svg) | Temeller |
| [assets/yol-haritasi-bilimci.svg](assets/yol-haritasi-bilimci.svg) | Bilimci yolu |
| [assets/yol-haritasi-muhendis.svg](assets/yol-haritasi-muhendis.svg) | Mühendis yolu |
| [assets/transformer-akis.svg](assets/transformer-akis.svg) | Metinden cevaba |
| [assets/on-egitim-son-egitim.svg](assets/on-egitim-son-egitim.svg) | Ön eğitim → ince ayar → hizalama |
| [assets/lora-fikri.svg](assets/lora-fikri.svg) | Tam ince ayar ve LoRA |
| [assets/kuantalama.svg](assets/kuantalama.svg) | Bit sayısını düşürmek |
| [assets/rag-boru-hatti.svg](assets/rag-boru-hatti.svg) | RAG adımları |
| [assets/ajan-dongusu.svg](assets/ajan-dongusu.svg) | Ajan döngüsü |

Derslerin içinde ayrıca GitHub’da çizilen Mermaid diyagramları vardır.

## Kaynak ve lisans

Bu çalışma [mlabonne/llm-course](https://github.com/mlabonne/llm-course) deposunun Apache-2.0 lisanslı uyarlamasıdır. Ayrıntı için [NOTICE](NOTICE) dosyasına bak.

Kaynak yol haritası, Milan Milanović ve Romano Roth’un [DevOps Roadmap](https://github.com/milanm/DevOps-Roadmap) çalışmasından esinlenmiştir.

Kaynak yazarın teşekkür ettiği kişiler: Thomas Thelen, André Frade, Dino Dunn, Magdalena Kuhn, Odoverdose ve eğitim bağlantılarına katkı veren herkes. Kaynak yazar, listelenen kaynaklarla bağlantılı olmadığını belirtir.

Bu uyarlama eğitim içindir. Dış sitelerin içeriği kendi sahiplerine aittir.

Lisans: [Apache License 2.0](LICENSE).
