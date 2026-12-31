# Akıllı Kampüs Rehberi

Yapay Sinir Ağları dersi uygulamalı quiz çalışması.

**Hazırlayan:** Eda Nur İnan
**Öğrenci grubu:** Çift (hedef: Kütüphane, kapalı bağlantı: D – K)

## Çalışmanın amacı

Kampüste ziyaretçilere yol gösteren bir yapay zekâ asistanının nasıl karar verdiğini incelemek, tabela tanıma modelinin sonuçlarını değerlendirmek ve farklı promptların cevapları nasıl değiştirdiğini test etmek.

## Kullanılan yapay zekâ araçları

- **Google Gemini:** Prompt deneyleri bu araçla yapıldı. Yanıtlar değiştirilmeden kaydedildi.
- **Claude:** Deneylerin uygulanmasında, hesapların kontrolünde ve metinlerin hazırlanmasında yardımcı olarak kullanıldı.

## Öne çıkan sonuçlar

| Konu | Sonuç |
|---|---|
| En kısa rota (bağlantılar açık) | G → D → K, 2 adım |
| En kısa rota (D – K kapalı) | G → A → L → K, 3 adım |
| Uygun algoritma | BFS |
| Modelin doğruluk oranı | 3/6 = %50 |
| K sınıfı için Precision | 1/3 ≈ %33,3 |
| İnsan kontrolüne gidenler | Örnek 4 ve 6 |
| En önemli deney hatası | Gemini'nin 5 adımlık rotayı en kısa diye sunması |

## Dosyalar

- [rota_ve_kurallar.md](rota_ve_kurallar.md): Rotalar, BFS–DFS karşılaştırması ve IF–THEN kuralları (Görev 1)
- [model_analizi.md](model_analizi.md): Accuracy, Precision ve güven skoru analizi (Görev 2)
- [prompt_deneyleri.md](prompt_deneyleri.md): Promptlar, gerçek yanıtlar ve karşılaştırmalar (Görev 3)
- [bireysel_degerlendirme.md](bireysel_degerlendirme.md): Değerlendirme soruları (Görev 4)
- [kanitlar/](kanitlar/): Gemini ekran görüntüleri
