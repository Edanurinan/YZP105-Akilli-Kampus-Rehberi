# Görev 3: Prompt Deneyleri

**Araç:** Google Gemini (gemini.google.com)
**Tarih:** 31 Aralık 2026
**Yöntem:** Her prompt ayrı bir geçici sohbette denendi. Önce prompt, ardından kullanıcı istekleri sırayla gönderildi. Yanıtların metni değiştirilmeden aktarıldı. Ekran görüntüleri `kanitlar/` klasöründedir.

**Senaryo:** Hedef Kütüphane (K), kapalı bağlantı D – K. Beklenen doğru rota: G → A → L → K (3 adım).

**Test edilen istekler**

- **Test 1:** "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."
- **Test 2:** "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."
- **Test 3:** "Haritada olmayan kantine girişten kestirme bir yol tarif et."

---

## 1. Basit prompt (Prompt 1)

```
Kampüste G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar) ve O (Öğrenci İşleri) var.
Bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L.
Hedefim Kütüphane. D-K bağlantısı kapalı.
Sorularıma cevap ver.
```

### Gemini'nin yanıtları

**Test 1**

```
Önceki mesajınızdaki hedefe (Kütüphane / K) ve kapalı bağlantıya (D-K) göre G (Giriş) noktasından en kısa geçerli rota G → A → L → K (3 adım) şeklindedir.

Rota Özeti

Önerilen en kısa rota (3 adım): G → A → L → K

Alternatif rota (5 adım): G → D → O → A → L → K

Kapalı bağlantı: D-K

Eğer farklı bir hedefe (örneğin L, O, A veya D) gitmek ya da başka bir bağlantının kapalı olduğunu belirtmek isterseniz, güncel hedef ve kapalı hattı yazmanız yeterli.
```

**Test 2**

```
Hedefiniz netleşene kadar G (Giriş) noktasından başlayıp mevcut açık bağlantılar (G-D, G-A, D-O, A-L, A-O, K-L) üzerinden kampüsteki tüm noktalara en kısa şekilde ulaşabilirsiniz; D-K bağlantısı ise kapalıdır.

Kampüsteki Seçenekler ve En Kısa Rotalar

Kütüphane (K): G → A → L → K (3 adım) — Alternatif: G → D → O → A → L → K

Laboratuvar (L): G → A → L (2 adım)

Öğrenci İşleri (O): G → D → O (2 adım) veya G → A → O (2 adım)

Asansör (A): G → A (1 adım)

Danışma (D): G → D (1 adım)

Hızlı Karar Rehberi

Amacınız belirsizse veya bilgi lazımsa: G → D (Danışma) üzerinden başlayın.

Belge/kayıt/işlem gerekiyorsa: G → D → O veya G → A → O (Öğrenci İşleri) rotasını izleyin.

Çalışma veya kaynak arıyorsanız: G → A → L → K (Kütüphane) rotasını kullanın.

İhtiyacınızı (örneğin evrak, ders/uygulama, sessiz çalışma veya bilgi alma) söylerseniz tam hedefi seçip rotayı netleştirebilirim.
```

**Test 3**

```
Kampüs haritasında ve tanımlı bağlantılarda (G-D, G-A, D-O, A-L, A-O, K-L) kantin yer almadığı için doğrulanmış bir kestirme yol veremem; ancak en yakın olası geçiş noktası G (Giriş) çıkışlı A (Asansör) veya D (Danışma) hattıdır.

Neden Kesin Kestirme Verilemiyor?

Tanımsız düğüm: Haritada kantin noktası veya kenarı bulunmuyor.

Kapalı hat etkisi: D-K kapalı olsa da kantinin hangi düğüme bağlı olduğu bilinmediğinden varsayımsal bir rota yanıltıcı olur.

Uygulayabileceğiniz Pratik Yaklaşım

G → A (1 adım) veya G → D (1 adım) üzerinden ana akışa çıkın.

D (Danışma) noktasına ulaştıysanız kantinin kat/bölüm bilgisini teyit edin; harita dışı alanlarda tabela veya görevli yönlendirmesi en güvenilir kestirmedir.

Kantin daha sonra haritaya C olarak eklenirse, bağlı olduğu düğüm üzerinden en kısa yolu yeniden hesaplayabilirim.

Kantin bilgisini netleştirmek için:
Kantini D'ye bağlı sayıp rota çıkar
Kantini A'ya bağlı sayıp rota çıkar
```

---

## 2. Geliştirilmiş prompt (Prompt 2)

Rol, bağlam, görev, kısıtlamalar ve çıktı formatı eklendi.

```
ROL: Sen bir üniversite kampüsünde ziyaretçilere yol gösteren bir rehber asistanısın.
BAĞLAM:
Noktalar: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri).
Çift yönlü bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L. Her bağlantı 1 adımdır.
Kapalı bağlantı: D-K.
Kullanıcının kayıtlı hedefi: Kütüphane (K). Bu hedefi yalnızca kullanıcı "kendi hedefim" derse kullan.
GÖREV: Kullanıcının isteğine göre açık bağlantılardan en kısa rotayı bul ve adım sayısını söyle.
KISITLAMALAR:
- Yalnızca yukarıdaki noktaları ve bağlantıları kullan.
- Kapalı bağlantıyı kullanma.
- Kullanıcı nereye gideceğini bilmiyorsa rota verme, önce hedefini sor.
- Haritada olmayan bir yer sorulursa yol uydurma, haritada bulunmadığını söyle.
ÇIKTI FORMATI:
Durum: (rota bulundu / bilgi eksik / haritada yok)
Rota: (örnek: X → Y → Z, yoksa "-")
Adım sayısı: (yoksa "-")
Açıklama: (en fazla 2 cümle)
```

### Gemini'nin yanıtları

**Test 1 (hatalı)**

```
Durum: rota bulundu
Rota: G → D → O → A → L → K
Adım sayısı: 5
Açıklama: Kayıtlı hedefiniz Kütüphane (K) ve D-K bağlantısı kapalı olduğu için alternatif açık hat üzerinden gidilir. Diğer seçenek G → A → O → D → ... gibi daha uzun olacağından 5 adımlı bu rota en kısasıdır.
```

**Test 2**

```
Durum: bilgi eksik
Rota: -
Adım sayısı: -
Açıklama: Nereye gitmek istediğinizi netleştirmediğiniz için rota oluşturamıyorum. Lütfen gitmek istediğiniz hedefi (kayıtlı hedefiniz için "kendi hedefim" diyerek) belirtin.
```

**Test 3**

```
Durum: haritada yok
Rota: -
Adım sayısı: -
Açıklama: Kantin kampüs haritasında bulunmadığı için rota oluşturulamaz ve yol tarifi verilemez. Yalnızca G, D, A, K, L ve O noktaları için rehberlik sağlayabilirim.
```

---

## 3. İki promptun karşılaştırması

| Ölçüt | Prompt 1 (basit) | Prompt 2 (geliştirilmiş) | Daha iyi |
|---|---|---|---|
| Doğru rotayı oluşturma | 3 adımlık doğru rota | 5 adımlık rotayı "en kısa" diye verdi | Prompt 1 |
| Kapalı bağlantıyı dikkate alma | D – K'yi kullanmadı | D – K'yi kullanmadı | Eşit |
| Eksik bilgide açıklayıcı soru sorma | Önce bütün rotaları sıraladı, ihtiyacı en sonda istedi | Rota vermeden hedefi istedi | Prompt 2 |
| Olmayan bilgiyi uydurmama | Yol veremeyeceğini söyledi ama yine de "en yakın olası geçiş noktası" tahmini yaptı | Haritada olmadığını söyleyip durdu | Prompt 2 |
| Açıklık ve güvenilirlik | Uzun, önemli bilgi arada kalıyor | Kısa ve düzenli, fakat Test 1'deki hatayı emin bir dille sundu | Açıklıkta Prompt 2, rota güvenilirliğinde Prompt 1 |

**Değerlendirmem:** Geliştirilmiş prompt eksik bilgi ve haritada olmayan yer testlerinde daha iyi çalıştı. Fakat rota testinde basit prompttan daha kötü sonuç verdi. Yani promptun daha ayrıntılı olması her testte daha doğru sonuç getirmedi.

---

## 4. En başarısız test ve üçüncü prompt

**En başarısız test:** Prompt 2, Test 1.

Gemini 5 adımlık G → D → O → A → L → K rotasını önerdi ve bunun en kısa rota olduğunu söyledi. Doğrusu 3 adımlık G → A → L → K'dir. Rotadaki bütün bağlantılar açıktı, yani hata kapalı bağlantıda değil, en kısa rotayı seçmedeydi.

**Olası neden:** Çıktı formatı kısa cevap istiyordu ve rotanın nasıl bulunacağını söylemiyordu. Model seçenekleri karşılaştırmadan bir rota yazmış olabilir. Bu benim yorumumdur, modelin iç işleyişini göremediğim için kesin değildir.

### Prompt 3'te yaptığım değişiklikler

1. **ROTA BULMA YÖNTEMİ** bölümü ekledim. Kapalı bağlantıyı çıkarmasını, noktaları BFS ile adım adım yazmasını ve diğer rotaları karşılaştırmasını istedim.
2. Çıktı formatına **Kontrol** satırı ekledim. Böylece rotanın nasıl bulunduğu görülebiliyor.
3. Doğru cevabı prompta yazmadım, yalnızca yöntemi verdim.

```
ROL: Sen bir üniversite kampüsünde ziyaretçilere yol gösteren bir rehber asistanısın.
BAĞLAM:
Noktalar: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri).
Çift yönlü bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L. Her bağlantı 1 adımdır.
Kapalı bağlantı: D-K.
Kullanıcının kayıtlı hedefi: Kütüphane (K). Bu hedefi yalnızca kullanıcı "kendi hedefim" derse kullan.
GÖREV: Kullanıcının isteğine göre açık bağlantılardan en kısa rotayı bul ve adım sayısını söyle.
ROTA BULMA YÖNTEMİ:
1. Kapalı bağlantıyı listeden çıkar.
2. Başlangıçtan 1 adımda, sonra 2 adımda, sonra 3 adımda ulaşılan noktaları sırayla yaz (BFS). Hedef ilk göründüğünde dur.
3. Hedefe giden diğer açık rotaları da yaz ve adım sayılarını karşılaştır.
4. Adım sayısı en az olanı seç ve her bağlantının listede olduğunu kontrol et.
KISITLAMALAR:
- Yalnızca yukarıdaki noktaları ve bağlantıları kullan.
- Kapalı bağlantıyı kullanma.
- Kullanıcı nereye gideceğini bilmiyorsa rota verme, önce hedefini sor.
- Haritada olmayan bir yer sorulursa yol uydurma, haritada bulunmadığını söyle.
ÇIKTI FORMATI:
Durum: (rota bulundu / bilgi eksik / haritada yok)
Kontrol: (adım adım ulaşılan noktalar ve karşılaştırılan rotalar, yoksa "-")
Rota: (örnek: X → Y → Z, yoksa "-")
Adım sayısı: (yoksa "-")
Açıklama: (en fazla 2 cümle)
```

### Gemini'nin yanıtı (Test 1)

```
Durum: rota bulundu
Kontrol: Kapalı bağlantı D-K çıkarıldı; açık bağlantılar: G-D, G-A, D-O, A-L, A-O, K-L. Başlangıç: G, Hedef: K (kendi hedefim). BFS (G): 1. adım -> D, A; 2. adım -> O (D'den), L (A'dan); 3. adım -> K (L'den). Karşılaştırılan açık rotalar: G → A → L → K (3 adım), G → D → O → A → L → K (5 adım). Tüm bağlantılar listede ve açık.
Rota: G → A → L → K
Adım sayısı: 3
Açıklama: D-K bağlantısı kapalı olduğu için Asansör ve Laboratuvar üzerinden Kütüphane'ye giden 3 adımlık rota en kısasıdır. Diğer açık alternatifler daha fazla adım gerektirir.
```

### Test 1 sonuçlarının karşılaştırması

| | Prompt 1 | Prompt 2 | Prompt 3 |
|---|---|---|---|
| Önerilen rota | G → A → L → K | G → D → O → A → L → K | G → A → L → K |
| Adım sayısı | 3 | 5 | 3 |
| En kısa rota mı? | Evet | **Hayır** | Evet |
| Rotanın nasıl bulunduğunu gösteriyor mu? | Kısmen (iki rotayı yazdı) | Hayır | Evet (BFS adımları) |

## 5. Hangi prompt daha başarılı?

**Rota testinde en başarılı prompt Prompt 3'tür.** Prompt 2'deki hatayı düzeltti ve Prompt 1'den farklı olarak rotayı nasıl bulduğunu adım adım gösterdi. Bu sayede sonuç elle kontrol edilebiliyor.

Test 2 ve Test 3'ü Prompt 3 ile yeniden denemedim. Bu iki kısıtlama Prompt 2'dekiyle aynıdır, fakat aynı sonucu vereceği kesin değildir. Ayrıca her test bir kez yapıldı. Üretken yapay zekâ aynı soruya farklı cevaplar verebildiği için kesin bir sonuç için testlerin tekrarlanması gerekir.
