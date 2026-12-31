# Görev 4: Bireysel Değerlendirme

**Senaryom:** Girişten Kütüphane'ye gitmek, D – K bağlantısı kapalı.

## 1. Tabela tanıma için hangi makine öğrenmesi türü kullanılabilir?

**Denetimli öğrenme** kullanılabilir. Her tabela fotoğrafının hangi noktaya ait olduğu (K, L, O gibi) önceden bellidir ve model bu etiketli örneklerden öğrenir. Problem, fotoğrafı sınıflardan birine ayırmak olduğu için bir **sınıflandırma** problemidir.

## 2. CNN ve aktarımlı öğrenme nasıl kullanılabilir?

**CNN**, görüntüdeki kenar, şekil ve harf gibi özellikleri kendisi öğrenir. Tabela fotoğrafını alır ve her sınıf için bir olasılık üretir.

**Aktarımlı öğrenmede** sıfırdan başlamak yerine, çok sayıda görüntüyle önceden eğitilmiş bir model (örneğin MobileNet) alınır. Son katmanı kampüsteki tabela sınıflarına göre değiştirilir ve az sayıda kampüs fotoğrafıyla eğitilir. Kampüste binlerce tabela fotoğrafı toplamak zor olduğu için bu yöntem daha uygundur.

## 3. ELIZA ile büyük dil modelleri arasındaki temel fark nedir?

**ELIZA** (1966), kullanıcının cümlesinde anahtar kelime arar ve elle yazılmış kalıplarla cevap verir. Öğrenme yoktur, kalıplarında olmayan bir soruya anlamlı cevap veremez.

**Büyük dil modelleri** çok büyük metin verilerinden dil örüntülerini öğrenir ve bağlama göre yeni cümleler üretir. Daha esnektirler. Buna karşılık ELIZA kalıplarının dışına çıkmazken büyük dil modelleri doğru gibi görünen yanlış bilgiler uydurabilir. Kampüs rehberinde olmayan bir kantine yol tarif etmek buna örnektir.

## 4. Hangi durumlarda kural tabanlı sistem tercih edilebilir?

Kuralın açık olduğu ve hatanın kabul edilemeyeceği durumlarda:

- Kapalı bağlantıyı rotadan çıkarmak
- En kısa rotayı BFS ile hesaplamak
- Hedef belirtilmediğinde soru sormak
- Haritada olmayan bir yer için "bu bilgi haritada yok" demek
- Acil durumda sabit tahliye yönünü göstermek

Dil modeli kullanıcının cümlesini anlamak için, kurallar ise rotayı belirlemek için kullanılabilir.

## 5. Yanlış yönlendirme nasıl önlenebilir?

- Rota dil modeline tahmin ettirilmez, haritadan algoritmayla hesaplanır.
- Verilen rotadaki her bağlantının haritada olup olmadığı ve açık olup olmadığı kontrol edilir.
- Prompt içinde "yalnızca verilen haritayı kullan, bilmiyorsan söyle" kısıtlaması bulunur.
- Kapalı bağlantı bilgisi güncel tutulur.
- Düşük güvenli tabela tahminleri insan kontrolüne gönderilir, yüksek güvenli olanlardan da düzenli örnek alınıp denetlenir.

## 6. Kişisel verileri korumak için hangi önlemler alınmalıdır?

- Yalnızca gerekli bilgi alınır. Rota için ad veya öğrenci numarası gerekmez.
- Tabela fotoğraflarında görünen yüzler bulanıklaştırılır veya fotoğraf işlendikten sonra silinir.
- Konum ve sohbet kayıtları kısa süre saklanır, erişim sınırlandırılır.
- Kullanıcıya hangi verinin neden alındığı açıklanır ve gerektiğinde açık rızası istenir (KVKK).
- Yapay zekâ aracına kişisel bilgi yazılmaması konusunda kullanıcı uyarılır.

## 7. Deneylerimde karşılaştığım en önemli hata

Gemini'nin **5 adımlık bir rotayı en kısa rota diye sunmasıdır** (Prompt 2, Test 1). Önerdiği rota G → D → O → A → L → K idi, doğrusu ise 3 adımlık G → A → L → K'dir.

Bu hata önemlidir, çünkü cevap düzenli ve emin görünüyordu. Rotayı elle hesaplamamış bir kullanıcı yanlış olduğunu fark etmezdi. Ayrıca aynı soruya daha basit olan ilk prompt doğru cevap vermişti. Promptta rota bulma yöntemini (BFS) ve kontrol adımını istediğimde hata düzeldi.

Bu durum Görev 2'deki Örnek 2'ye benziyor: emin görünen bir sonuç her zaman doğru değildir.

## 8. Sistem hangi durumlarda insan kontrolüne ihtiyaç duyar?

- Tabela tahmininin güven skoru %80'in altındaysa (Görev 2'deki Örnek 4 ve 6 gibi)
- Tabela tahmini ile kullanıcının bulunduğu konum birbiriyle çelişiyorsa
- Hedefe giden açık bir rota kalmadıysa
- Kullanıcı sorulara rağmen hedefini belirtemiyorsa (Danışma'ya yönlendirilir)
- Acil durum, sağlık sorunu veya erişilebilirlik ihtiyacı varsa
- Kullanıcı yanlış yönlendirildiğini bildirirse
