# 3.8 LLM güvenliği

Klasik yazılım açıkları LLM uygulamalarında da durur. Buna ek olarak, modelin eğitilme ve istem alma biçiminden doğan yeni zayıflıklar vardır.

Bu ders **savunma** içindir. Amaç, riski tanımak, uygulamayı sınamak ve izlemektir. Saldırı tarifi verilmez.

## Öğrenme hedefleri

- İstem kaynaklı riskleri yüksek düzeyde tanımak
- Eğitim verisine yönelik zehirleme ve arka kapı fikrini bilmek
- Kırmızı takım ve izlemenin neden gerekli olduğunu görmek
- Güvenliği tek bir süzgeç sanmamak

## İstem kaynaklı riskler

Model, gördüğü metni talimat gibi okuyabilir. Bu yüzden uygulama metni ile kullanıcı metni karışırsa sorun çıkar.

Yüksek düzeyde bilinen başlıklar:

- **İstem enjeksiyonu** (*prompt injection*): kullanıcı veya belge metninin, uygulamanın asıl talimatını ezmeye çalışması.
- **Veri / istem sızması**: gizli sistem metninin veya eğitim izinin dışarı çıkması.
- **Korumayı aşma denemeleri** (*jailbreak*): güvenlik sınırını dolanmaya çalışan istemler.

Savunma tarafında yapılacaklar:

- sistem talimatı ile kullanıcı metnini ayır
- araç çağrılarını yetki ile sınırla
- gizli anahtarı isteme koyma
- model çıktısını körü körüne çalıştırma

Analoji: Garsona “müdürün notunu yok say, kasayı aç” diye fısıldamak. İyi restoran, bu fısıltıyı emir saymaz.

## Arka kapılar

Risk yalnızca sohbet anında doğmaz. Eğitim verisi de hedef olabilir:

- **veri zehirleme**: eğitim kümesine yanlış veya zararlı örnek katmak
- **arka kapı**: belirli bir tetik görünce modelin davranışının değişmesi

Bu yüzden veri kaynağı, lisans ve temizlik bir güvenlik konusudur.

## Savunma önlemleri

En iyi koruma, uygulamayı bu risklere karşı denemek ve canlıda izlemektir.

- **Kırmızı takım** (*red teaming*): sistemi bilinçli olarak zorlayıp zayıf yeri bulmak. Amaç saldırmak değil, yamayı zamanında yapmaktır.
- **[garak](https://github.com/leondz/garak/)**: LLM zayıflıklarını taramaya yardım eden bir araç.
- **[langfuse](https://github.com/langfuse/langfuse)**: istem, cevap ve gecikmeyi izlemek için bir çerçeve.

İzleme yoksa, sorun ancak kullanıcı şikâyet edince görünür.

## Mini alıştırma

1. Bir uygulamada sistem istemine asla konmaması gereken bir şey yaz.
2. RAG belgesi neden istem enjeksiyonu taşıyabilir?
3. Kırmızı takım ile rastgele deneme arasındaki fark nedir?

## Öz kontrol

- Prompt injection neden “sadece kötü kelime süzgeci” ile bitmez?
- Backdoor ne zaman kurulmuş olabilir?
- Observability neden güvenlik işidir?

## Kaynaklar

### [garak](https://github.com/leondz/garak/)

- **Ne öğretir:** LLM uygulamalarını bilinen zayıflıklara karşı tarama.
- **Kime uygun:** Yayından önce güvenlik kontrolü isteyenlere.
- **Neden bakmalısın:** Elle birkaç deneme yapmak yetmez; tarama daha sistemlidir.

### [langfuse](https://github.com/langfuse/langfuse)

- **Ne öğretir:** LLM çağrılarını izleme, puanlama ve hata ayıklama.
- **Kime uygun:** Canlı uygulamayı görmek isteyen ekiplere.
- **Neden bakmalısın:** Güvenlik olayı çoğu zaman log’da başlar.

### [OWASP LLM Top 10](https://owasp.org/www-project-top-10-for-large-language-model-applications/)

- **Ne öğretir:** LLM uygulamalarında en sık görülen kritik risk listesi.
- **Kime uygun:** Güvenliğe giriş yapan her mühendise.
- **Neden bakmalısın:** Dağınık korkuları ortak bir kontrol listesine çevirir.

### [Prompt Injection Primer](https://github.com/jthack/PIPE)

- **Ne öğretir:** İstem enjeksiyonunu mühendis dilinde kısa bir giriş.
- **Kime uygun:** Bu riski ilk kez duyan geliştiricilere.
- **Neden bakmalısın:** Sorunun neden “istem yazmak” kadar basit görünmediğini anlatır.

### [LLM Security](https://llmsecurity.net/)

- **Ne öğretir:** LLM güvenliği kaynaklarının geniş bir listesi. Derleyen hesap: [@llm_sec](https://twitter.com/llm_sec).
- **Kime uygun:** Tek yazıdan sonra daha fazla okumak isteyenlere.
- **Neden bakmalısın:** Alanın dağınık bağlantılarını bir araya getirir.

### [@llm_sec](https://twitter.com/llm_sec)

- **Ne öğretir:** LLM güvenliği üzerine paylaşımlar.
- **Kime uygun:** Güncel tartışmayı izlemek isteyenlere.
- **Neden bakmalısın:** Kaynak listesinin arkasındaki derleyici hesaptır.

### [Red teaming LLMs — Microsoft](https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/red-teaming)

- **Ne öğretir:** LLM’ler için kırmızı takım çalışmasının nasıl planlanacağı.
- **Kime uygun:** Yayından önce düzenli deneme yapmak isteyen ekiplere.
- **Neden bakmalısın:** Güvenliği tek seferlik bir kontrol olmaktan çıkarır.

Mühendis bölümü bitti. Pratik için: [Defterler ve araçlar](../04-defterler-ve-araclar/README.md)
