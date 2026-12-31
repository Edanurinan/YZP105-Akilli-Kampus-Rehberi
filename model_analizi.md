# Görev 2: Model Analizi

**Hedef sınıfım:** K (Kütüphane)

## 1. Doğru ve yanlış tahminler

| Örnek | Gerçek sınıf | Tahmin | Güven skoru | Sonuç |
|---|---|---|---|---|
| 1 | K | K | %93 | Doğru |
| 2 | L | K | %84 | **Yanlış** |
| 3 | O | O | %92 | Doğru |
| 4 | K | L | %55 | **Yanlış** |
| 5 | L | L | %95 | Doğru |
| 6 | O | K | %52 | **Yanlış** |

Doğru: 1, 3, 5. Yanlış: 2, 4, 6.

## 2. Doğruluk oranı (Accuracy)

```
Accuracy = Doğru tahmin sayısı / Toplam tahmin sayısı
         = 3 / 6
         = 0,50 = %50
```

## 3. K sınıfı için Precision

Precision, modelin "K" dediği örneklerin kaçının gerçekten K olduğunu gösterir.

- Modelin K dediği örnekler: 1, 2, 6 (3 tane)
- Gerçekten K olan (doğru pozitif, TP): Örnek 1 (1 tane)
- Gerçekte K olmayan (yanlış pozitif, FP): Örnek 2 (L) ve Örnek 6 (O) (2 tane)

```
Precision(K) = TP / (TP + FP)
             = 1 / (1 + 2)
             = 1 / 3
             ≈ 0,33 = %33,3
```

Model "Kütüphane" dediğinde yaklaşık her 3 seferin 1'inde haklıdır. Örnek 4 gerçekte K olduğu hâlde L tahmin edilmiştir. Bu, K için yanlış negatiftir ve Precision hesabına girmez.

## 4. %80 eşiği ve insan kontrolü

Güven skoru %80 ve üzerindeyse tahmin otomatik kabul edilir, altındaysa insan kontrolüne gider.

| Örnek | Güven skoru | Karar |
|---|---|---|
| 1 | %93 | Otomatik kabul |
| 2 | %84 | Otomatik kabul (fakat tahmin yanlış) |
| 3 | %92 | Otomatik kabul |
| 4 | %55 | **İnsan kontrolü** |
| 5 | %95 | Otomatik kabul |
| 6 | %52 | **İnsan kontrolü** |

İnsan kontrolüne gidenler **Örnek 4 ve Örnek 6**'dır. İkisi de gerçekten yanlış tahmindir, yani eşik bu iki hatayı yakalamıştır. Otomatik kabul edilen 4 tahminin 3'ü doğrudur (%75). Örnek 2'deki hata ise gözden kaçmıştır.

## 5. Yüksek güvenle yapılan yanlış tahmin

Bu örnek **Örnek 2**'dir. Tabela gerçekte Laboratuvar (L) iken model %84 güvenle Kütüphane (K) demiştir. Eşiği geçtiği için sistem bu hatayı otomatik kabul eder ve ziyaretçi yanlış yere yönlendirilebilir.

## 6. Yüksek güven neden her zaman doğru demek değildir?

Güven skoru, modelin seçtiği sınıfa ne kadar ağırlık verdiğini gösterir. Tahminin gerçeğe uyup uymadığını ölçmez. Model şu nedenlerle emin göründüğü hâlde yanılabilir:

- **Birbirine benzeyen tabelalar:** İki tabelanın rengi, yazısı veya şekli benzerse model birini diğeri sanabilir.
- **Eksik veya dengesiz eğitim verisi:** Model bir sınıfı çok daha fazla gördüyse o sınıfa yönelebilir. Burada 6 tahminin 3'ü K'dir, oysa gerçekte K olan 2 örnek vardır.
- **Farklı koşullar:** Işık, açı veya kısmen kapanmış bir tabela eğitimdeki görüntülere benzemeyebilir.
- **Aşırı güven:** Güven skorları gerçek başarı oranıyla uyuşmayabilir. Yani %84 güven, tahminlerin %84'ünün doğru çıkacağı anlamına gelmez.

Bu yüzden güven eşiği tek başına yeterli değildir. Model, gerçek etiketleri bilinen verilerle düzenli olarak test edilmelidir.
