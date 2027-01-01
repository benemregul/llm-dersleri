# 3. LLM Mühendisi

Bu bölüm, LLM ile **kullanılabilir uygulama** kurmayı anlatır. Odak, modeli büyütmek değil; modeli bilgiyle güçlendirmek, hızlı çalıştırmak, yayınlamak ve korumaktır.

![LLM Mühendisi yol haritası](../assets/yol-haritasi-muhendis.svg)

```mermaid
flowchart TD
  A[Modeli çalıştır] --> B[Vektör deposu]
  B --> C[RAG]
  C --> D[İleri RAG]
  D --> E[Ajanlar]
  A --> F[Çıkarım hızı]
  F --> G[Dağıtım]
  G --> H[Güvenlik]
```

## Dersler

1. [LLM çalıştırma](01-llm-calistirma.md)
2. [Vektör deposu](02-vektor-deposu.md)
3. [RAG](03-rag.md)
4. [İleri RAG](04-ileri-rag.md)
5. [Ajanlar](05-ajanlar.md)
6. [Çıkarım optimizasyonu](06-cikarim-optimizasyonu.md)
7. [Dağıtım](07-dagitim.md)
8. [Güvenlik](08-guvenlik.md)

## İlk ürün için kısa yol

1. Bir modeli API veya yerelde çalıştır.
2. Kendi belgelerini parçala ve vektör deposuna koy.
3. Basit bir RAG kur.
4. Küçük bir demo yayınla.
5. Güvenlik dersini atlama.

## Bölüm sonu öz kontrol

1. API ile yerel model arasında hangi ödünleşim vardır?
2. RAG, ince ayarın yerini ne zaman tutar?
3. Ajan, düz sohbetten nasıl ayrılır?
4. KV önbellek neden hız kazandırır?
5. İstem enjeksiyonu neden klasik web açığına benzer?
