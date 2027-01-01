# Sözlük

Terimler alfabetik değil, öğrenme sırasına yakın durur. İngilizce ad parantez içindedir.

**LLM (Large Language Model)**  
Çok büyük metinden sıradaki jetonu tahmin etmeyi öğrenen model.

**Jeton (token)**  
Modelin okuduğu küçük metin parçası. Kelime veya kelime parçası olabilir.

**Jetonlama (tokenization)**  
Metni jetonlara ve numaralara çevirme.

**Gömme (embedding)**  
Bir kelime, jeton veya belgenin anlamını taşıyan sayı listesi.

**Vektör (vector)**  
Sıralı sayı listesi. Gömme bir vektördür.

**Bağlam penceresi (context window)**  
Modelin bir seferde bakabildiği jeton miktarı.

**Transformer**  
Dikkat mekanizmasına dayanan modern LLM mimarisi.

**Dikkat (attention)**  
Bir jetonun diğer jetonlara ne kadar bakacağını hesaplama.

**Öz dikkat (self-attention)**  
Cümlenin kendi içindeki bağları kurması.

**Örnekleme (sampling)**  
Olasılık listesinden sıradaki jetonu seçme.

**Sıcaklık (temperature)**  
Seçimi daha emin veya daha çeşitli yapan ayar.

**Ön eğitim (pre-training)**  
Ham metinle sıradaki jetonu tahmin etmeyi öğrenme.

**Son eğitim (post-training)**  
Ön eğitimden sonra modeli talimat ve tercihle iyileştirme.

**SFT (Supervised Fine-Tuning)**  
Soru-cevap örnekleriyle gözetimli ince ayar.

**LoRA**  
Ana ağırlıkları dondurup küçük adaptör eğitme.

**QLoRA**  
Ana modeli 4 bitte tutup LoRA uygulama.

**Tercih hizalama (preference alignment)**  
Seçilen cevabı reddedilene tercih ettirme.

**DPO**  
Ödül modeli olmadan tercih çiftleriyle hizalama.

**PPO / GRPO**  
Ödülü artırmaya çalışan pekiştirmeli öğrenme yöntemleri.

**Ödül modeli (reward model)**  
Bir cevabın ne kadar iyi olduğunu puanlayan model.

**RLHF**  
İnsan geri bildirimiyle pekiştirmeli hizalama.

**Benchmark**  
Sabit sorular ve puan kuralıyla otomatik sınav.

**Kuantalama (quantization)**  
Sayıları daha az bitle saklama.

**GGUF**  
llama.cpp dünyasında yaygın model dosya biçimi.

**RAG (Retrieval Augmented Generation)**  
Cevap anında ilgili belge getirip modele verme.

**Vektör veritabanı (vector database)**  
Gömme vektörlerini saklayıp benzerlik arayan depo.

**Parça (chunk)**  
Uzun belgeden kesilmiş kısa metin.

**Ajan (agent)**  
Düşünüp araç kullanan ve sonuca göre devam eden sistem.

**MCP (Model Context Protocol)**  
Modele araç ve bağlam bağlamak için ortak protokol.

**İstem (prompt)**  
Modele verilen talimat veya soru.

**Çıkarım (inference)**  
Eğitilmiş modelin cevap üretmesi.

**KV önbellek (KV cache)**  
Önceki jetonların dikkat anahtar ve değerlerini saklama.

**Aşırı öğrenme (overfitting)**  
Eğitim örneğini ezberleyip yeni örnekte kötü kalma.

**Kayıp (loss)**  
Tahminin ne kadar yanlış olduğunu ölçen sayı.

**Gradyan (gradient)**  
Hatayı en hızlı artıran yön. Eğitim çoğu zaman tersine adım atar.

**İstem enjeksiyonu (prompt injection)**  
Kullanıcı veya belge metninin uygulamanın asıl talimatını ezmeye çalışması.

**Kırmızı takım (red teaming)**  
Sistemi bilinçli zorlayıp zayıf yeri bulma. Amaç savunmadır.

Daha fazla terim için derslere dön. Bu sözlük ezber listesi değil, takılınca bakılan kısa karttır.
