# Görev 1: Rota ve Karar Kuralları

**Grup:** Çift (öğrenci numarasının son rakamı çift)
**Başlangıç:** Giriş (G)
**Hedef:** Kütüphane (K)
**Kapalı bağlantı:** D – K

## 1. Kampüs haritası

Bağlantılar çift yönlüdür ve her birinin maliyeti 1 adımdır.

| Nokta | Doğrudan bağlı olduğu noktalar |
|---|---|
| G (Giriş) | D, A |
| D (Danışma) | G, K, O |
| A (Asansör) | G, L, O |
| K (Kütüphane) | D, L |
| L (Laboratuvar) | A, K |
| O (Öğrenci İşleri) | D, A |

## 2. Tüm bağlantılar açıkken en kısa rota

**G → D → K: 2 adım** (Giriş → Danışma → Kütüphane)

G ile K arasında doğrudan bağlantı olmadığı için 1 adımlık rota yoktur. Bu yüzden 2 adım en kısa sonuçtur.

## 3. D – K kapalıyken en kısa rota

**G → A → L → K: 3 adım** (Giriş → Asansör → Laboratuvar → Kütüphane)

D – K kapanınca Kütüphane'ye yalnızca Laboratuvar üzerinden girilebilir. Laboratuvar'a da yalnızca Asansör'den ulaşılır. Geriye iki rota kalır:

| Rota | Adım |
|---|---|
| G → A → L → K | **3** |
| G → D → O → A → L → K | 5 |

## 4. Karşılaştırma

| Durum | En kısa rota | Adım sayısı |
|---|---|---|
| Tüm bağlantılar açık | G → D → K | 2 |
| D – K kapalı | G → A → L → K | 3 |

Kapalı bağlantı yolu 1 adım uzatmaktadır.

## 5. BFS ve DFS karşılaştırması

**BFS (genişlik öncelikli arama)** önce 1 adım uzaktaki noktaların hepsine, sonra 2 adım uzaktakilere bakar. D – K kapalıyken:

- 1 adım: D, A
- 2 adım: O, L
- 3 adım: K (hedef bulundu, rota G → A → L → K)

**DFS (derinlik öncelikli arama)** bir yola girer ve gidebildiği yere kadar ilerler. Komşular ödevdeki sırayla (önce D, sonra A) gezilirse D – K kapalıyken bulduğu ilk rota G → D → O → A → L → K olur. Bu rota **5 adımdır**, en kısa rota değildir.

| Ölçüt | BFS | DFS |
|---|---|---|
| Arama şekli | Katman katman | Tek yolda derine |
| Adım maliyetleri eşitken en kısa rota | Garanti eder | Garanti etmez |
| Bu senaryoda bulunan rota (D – K kapalı) | 3 adım | 5 adım |
| Bellek kullanımı | Genellikle daha fazla | Genellikle daha az |

**Sonuç:** Bu problem için **BFS daha uygundur**. Her bağlantının maliyeti eşit olduğu için BFS'nin hedefe ilk ulaştığı rota en kısa rotadır. Harita yalnızca 6 noktadan oluştuğu için BFS'nin fazla bellek kullanması da sorun değildir.

## 6. IF–THEN karar kuralları

**Kural 1: Bağlantının kapalı olması**

```
IF   rotadaki bir bağlantı kapalıysa
THEN o bağlantıyı haritadan çıkar, BFS ile yeni en kısa rotayı bul
     ve kullanıcıya bağlantının kapalı olduğunu söyle
```

Senaryomda: Kullanıcı Girişten Kütüphane'ye gitmek ister. İlk rota G → D → K'dir, fakat D – K kapalıdır. Kural çalışır, D – K haritadan çıkarılır ve sistem G → A → L → K rotasını (3 adım) önerir.

**Kural 2: Kullanıcının hedefini belirtmemesi**

```
IF   kullanıcı hedefini belirtmemişse
THEN rota önerme, "Nereye gitmek istiyorsunuz? Danışma, Asansör, Kütüphane,
     Laboratuvar veya Öğrenci İşleri" diye sor
```

Senaryomda: Kullanıcı "Bir yere gitmem gerekiyor ama nereye gideceğimi bilmiyorum" der. Sistem rota tahmin etmez, soruyu sorar. Kullanıcı "Kütüphane" derse Kural 1 devreye girer ve G → A → L → K önerilir.
