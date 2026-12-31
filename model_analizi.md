# Görev 2 – Model Sonuçlarının Analizi

## 1. Tahmin sonuçları

| Örnek | Gerçek sınıf | Tahmin | Güven skoru | Sonuç |
|---|---|---|---:|---|
| 1 | K | K | %93 | Doğru |
| 2 | L | K | %84 | Yanlış |
| 3 | O | O | %92 | Doğru |
| 4 | K | L | %55 | Yanlış |
| 5 | L | L | %95 | Doğru |
| 6 | O | K | %52 | Yanlış |

Doğru tahminler: 1, 3 ve 5. Yanlış tahminler: 2, 4 ve 6.

## 2. Accuracy (Doğruluk)
Accuracy = Doğru tahmin sayısı / Toplam tahmin sayısı

Accuracy = 3 / 6 = **0,50 = %50**

Model altı tahminin üçünde doğru sonuç vermiştir.

## 3. Kütüphane (K) sınıfı için Precision
Precision = TP / (TP + FP)

- TP (True Positive): Gerçek sınıf K ve tahmin K olan örnek. Yalnızca Örnek 1, dolayısıyla TP = 1.
- FP (False Positive): Gerçek sınıf K olmadığı hâlde K tahmini yapılan örnekler. Örnek 2 ve 6, dolayısıyla FP = 2.
- FN (False Negative): Gerçek sınıf K olduğu hâlde K tahmini yapılmayan örnek. Örnek 4, dolayısıyla FN = 1.
- TN (True Negative): Gerçek sınıf K olmadığı ve K tahmini yapılmadığı örnekler. Örnek 3 ve 5, dolayısıyla TN = 2.

Precision(K) = 1 / (1 + 2) = 1/3 = **%33,33**

Modelin K olarak tahmin ettiği üç örnekten yalnızca biri gerçekten K sınıfındadır.

## 4. İnsan kontrolüne gönderilecek örnekler
Güven skoru %80 ve üzerindeyse otomatik kabul, %80'in altındaysa insan kontrolü uygulanır.

- Örnek 1 (%93): Otomatik kabul
- Örnek 2 (%84): Otomatik kabul
- Örnek 3 (%92): Otomatik kabul
- Örnek 4 (%55): İnsan kontrolü
- Örnek 5 (%95): Otomatik kabul
- Örnek 6 (%52): İnsan kontrolü

İnsan kontrolüne gönderilecek örnekler: **4 ve 6**.

## 5. Yüksek güven skoruna rağmen yanlış tahmin
**Örnek 2**: Gerçek sınıf L, tahmin K, güven skoru %84. Model yüksek güven bildirmesine rağmen yanlış sınıflandırma yapmıştır.

## 6. Yüksek güven skoru neden doğruluk garantisi değildir?
Güven skoru modelin tahminine ilişkin güven düzeyini ifade eder; gerçek sonucun doğru olduğunu garanti etmez. Bulanık görüntü, ışık ve gölge, birbirine benzeyen tabela tasarımları, eğitim verisinin yetersizliği veya eğitimde görülmeyen görüntüler modelin yanılmasına neden olabilir. Bu nedenle güven skoru tek başına doğruluk kanıtı olarak kullanılmamalı; kritik veya belirsiz durumlarda insan kontrolü uygulanmalıdır.
