# License Plate Image Enhancement

Bu proje, düşük ışık ve bulanıklık gibi olumsuz koşullarda çekilmiş araç plakası görüntülerinin klasik görüntü işleme yöntemleriyle iyileştirilerek karakter okunabilirliğinin artırılması amacıyla geliştirilmiştir.

## Uygulanan Görüntü İyileştirme Adımları

Projede giriş görüntüsüne sırasıyla 4 aşamalı bir işleme hattı (pipeline) uygulanmaktadır:

1. **Gürültü Azaltma (Median Filtering):** Kenar detaylarını koruyarak tuz-biber (salt-and-pepper) gürültüsünü temizlemek için `3x3` çekirdek boyutunda medyan filtre (`cv2.medianBlur`) uygulanır.
2. **Lokal Kontrast Artırma (CLAHE):** Görüntü BGR renk uzayından LAB uzayına dönüştürülür ve yalnızca parlaklık (`L`) kanalına `clipLimit=5.0`, `tileGridSize=(8,8)` parametreleriyle CLAHE uygulanarak renk bozulması olmadan lokal kontrast artırılır.
3. **Uyarlanabilir Gamma Düzeltme (Adaptive Gamma Correction):** Görüntünün ortalama parlaklık değerine (`mean`) göre dinamik gamma seçimi yapılır (`< 90` için `1.2`, `> 170` için `0.9`, ara değerler için `1.0`) ve dinamik aralık dengelenir.
4. **Kenar Keskinleştirme (High-Pass Sharpening):** `3x3` yüksek geçiren (high-pass) konvolüsyon çekirdeği (`cv2.filter2D`) ile plaka karakterlerinin sınırları belirginleştirilir.

## Değerlendirme Metrikleri ve Sonuçlar

İşlem öncesi ve sonrası görüntüler gri tonlamaya dönüştürülerek **PSNR**, **SSIM** ve yapısal değişim oranını ifade eden **Overall Improvement (`(1 - SSIM) * 100`)** metrikleri ile karşılaştırılmıştır.

| Test Senaryosu | Plaka | PSNR (dB) | SSIM | Overall Improvement |
| :--- | :---: | :---: | :---: | :---: |
| **1. Düşük Işık (Low-Light)** | `FJY-9514` | 11.83 | 0.1136 | %88.64 |
| **2. Bulanıklık (Blur / Degraded)** | `21-51349` | 13.55 | 0.3616 | %63.84 |

* **Not:** Referans olarak ideal bir aydınlık/net görüntü yerine doğrudan bozulmuş orijinal görüntüler kullanıldığı için düşük SSIM ve PSNR değerleri, uygulanan aydınlatma ve keskinleştirme işlemlerinin orijinal piksel yapısında yarattığı güçlü iyileşme farkını temsil etmektedir.

### Örnek Çıktılar

#### 1. Düşük Işık Senaryosu (`FJY-9514`)
<img width="1221" height="387" alt="image" src="https://github.com/user-attachments/assets/f5031cc5-6e0b-48d1-aeaf-7eae9967208a" />
<img width="1198" height="460" alt="image" src="https://github.com/user-attachments/assets/300a2140-01fb-431f-b5c3-e2fa6a1f185b" />



#### 2. Bulanıklık Senaryosu (`21-51349`)
<img width="1200" height="255" alt="image" src="https://github.com/user-attachments/assets/e5a24ba3-004c-419d-a452-5d1aa48714c4" />

