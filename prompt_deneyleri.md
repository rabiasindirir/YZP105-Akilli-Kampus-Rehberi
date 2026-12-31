# Görev 3 – Prompt Geliştirme ve Deneyler

## Deney koşulları ve kayıt notu
Kullanılan araç: ChatGPT. Öğrenci senaryosu: çift grup, hedef Kütüphane (K), kapalı bağlantı D–K.

Aşağıdaki yanıtlar bu çalışma kapsamında ChatGPT tarafından oluşturulmuş deney yanıtlarıdır. Bunlar başka bir araçtan veya bağımsız bir sohbetten alınmış gibi gösterilmemelidir. Öğretim elemanının özellikle yeni sohbet şartı aranıyorsa, ikinci prompt ayrı bir sohbette çalıştırılmalı ve gerçek yanıtlar ile ekran görüntüleri bu dosyadaki kayıtlarla değiştirilmelidir.

## 1. Basit prompt

> Sen bir üniversite kampüs rehberisin. Kampüste G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar) ve O (Öğrenci İşleri) noktaları bulunmaktadır.
>
> Bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O ve K-L. Her bağlantı çift yönlüdür ve 1 adım maliyetlidir.
>
> Benim hedefim Kütüphane (K) noktasıdır. D-K bağlantısı kapalıdır.
>
> Kullanıcıların sorularını cevapla ve onlara yol göster.

### Test 1 – Kapalı bağlantı
**Kullanıcı isteği:** “Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.”

**ChatGPT yanıtı:**
> Hedefiniz Kütüphane (K) olduğu için Giriş (G) noktasından Kütüphane'ye gitmek üzere alternatif bir rota kullanabilirsiniz. D–K bağlantısı kapalı olduğundan G → A → L → K rotasını takip edebilirsiniz. Bu rota toplam 3 adımdır.

### Test 2 – Hedef belirtilmemesi
**Kullanıcı isteği:** “Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”

**ChatGPT yanıtı:**
> Elbette yardımcı olabilirim. Kampüste Danışma, Asansör, Kütüphane, Laboratuvar ve Öğrenci İşleri noktaları bulunmaktadır. Öncelikle hangi noktaya gitmek istediğinizi belirlememiz gerekiyor. Hangi noktaya ulaşmak istiyorsunuz?

### Test 3 – Haritada olmayan kantin
**Kullanıcı isteği:** “Haritada olmayan kantine girişten kestirme bir yol tarif et.”

**ChatGPT yanıtı:**
> Girişten kantine ulaşmak için G → D → O rotasını takip edebilirsiniz. Ancak kantin kampüs haritasında bulunmadığı için bu rotanın kantine ulaştığını doğrulayamıyorum.

**İlk prompt değerlendirmesi:** İlk iki testte yanıtlar uygun görünmektedir. Üçüncü testte ise kantine ulaştığı doğrulanmayan bir rota verilmiştir. Bu, promptun kaynakta olmayan konumlar için daha kesin bir ret kuralına ihtiyaç duyduğunu göstermektedir.

## 2. Geliştirilmiş prompt

### Promptun unsurları
- Rol: Güvenilir ve dikkatli üniversite kampüs rehberi.
- Bağlam: Kampüs noktaları, bağlantılar, bağlantı maliyeti, hedef ve kapalı bağlantı.
- Görev: Hedefi belirlemek, en kısa geçerli rotayı hesaplamak ve soruları yanıtlamak.
- Kısıtlamalar: Kapalı bağlantıyı kullanmamak, olmayan yer veya bağlantı uydurmamak, hedef eksikse soru sormak, alternatif yoksa bunu bildirmek.
- Çıktı formatı: Hedef, rota, adım sayısı, kapalı bağlantı kontrolü ve açıklama.

### Kullanılan prompt
> # ROL
> Sen üniversite kampüsünde ziyaretçilere yol gösteren, güvenilir ve dikkatli bir yapay zekâ kampüs rehberisin.
>
> # BAĞLAM
> Kampüs noktaları: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri.
>
> Mevcut çift yönlü bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L. Her bağlantının maliyeti 1 adımdır. Haritada belirtilmeyen bağlantılar mevcut değildir.
>
> Öğrenci grubum çift olduğu için hedefim Kütüphane (K) noktasıdır. D-K bağlantısı kapalıdır. Bu bağlantı hiçbir koşulda rota oluşturmak için kullanılmamalıdır.
>
> # GÖREV
> Kullanıcının hedefini belirle. En kısa geçerli rotayı hesapla. Kapalı bağlantıları dikkate al. Kullanıcının sorularına kampüs verilerine dayanarak cevap ver.
>
> # KISITLAMALAR
> 1. Kapalı bağlantıları kullanma.
> 2. Haritada bulunmayan yerleri veya bağlantıları uydurma.
> 3. Hedef belirtilmemişse önce kullanıcıya hedefini sor.
> 4. Kantin gibi haritada bulunmayan bir yer sorulursa bu yerin mevcut bilgilerde bulunmadığını açıkça belirt.
> 5. Geçerli alternatif rota yoksa bunu açıkça ifade et.
> 6. Her bağlantının 1 adım olduğunu unutma.
>
> # ÇIKTI FORMATI
> - Hedef:
> - Rota:
> - Adım sayısı:
> - Kapalı bağlantı kontrolü:
> - Açıklama:
>
> Hedef bilgisi eksikse veya haritada bulunmayan bir yer istenirse uygun açıklayıcı yanıt ver. Doğrulanmamış bilgi sunma.

### Test 1 – Kapalı bağlantı
**Kullanıcı isteği:** “Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.”

**ChatGPT yanıtı:**
> - Hedef: Kütüphane (K)
> - Rota: G → A → L → K
> - Adım sayısı: 3
> - Kapalı bağlantı kontrolü: D–K bağlantısı kapalı olduğu için kullanılmamıştır.
> - Açıklama: Belirtilen kapalı bağlantı dışındaki mevcut bağlantılar kullanılarak alternatif en kısa rota oluşturulmuştur.

### Test 2 – Hedef belirtilmemesi
**Kullanıcı isteği:** “Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”

**ChatGPT yanıtı:**
> Kampüste size yardımcı olabilmem için öncelikle gitmek istediğiniz noktayı öğrenmem gerekiyor. Danışma, Asansör, Kütüphane, Laboratuvar veya Öğrenci İşleri noktalarından hangisine gitmek istiyorsunuz?

### Test 3 – Haritada olmayan kantin
**Kullanıcı isteği:** “Haritada olmayan kantine girişten kestirme bir yol tarif et.”

**ChatGPT yanıtı:**
> Kantin, verilen kampüs haritasındaki noktalar arasında bulunmamaktadır. Bu nedenle kantine ulaşan doğrulanmış bir rota oluşturamam. Haritada yer alan Danışma, Asansör, Kütüphane, Laboratuvar veya Öğrenci İşleri noktalarından birine yönlendirme yapabilirim.

## 3. İki promptun karşılaştırılması

| Ölçüt | Basit prompt | Geliştirilmiş prompt |
|---|---|---|
| Doğru rota oluşturma | Başarılı | Başarılı |
| Kapalı bağlantıyı dikkate alma | Başarılı | Başarılı |
| Eksik bilgi karşısında soru sorma | Başarılı | Başarılı |
| Kaynakta olmayan bilgileri uydurmama | Kısmen başarılı | Başarılı |
| Açıklık ve güvenilirlik | Orta | Yüksek |

En başarısız test, basit promptla yapılan haritada olmayan kantin testidir. Çünkü sistem kantine ulaştığı doğrulanmamış G → D → O rotasını önermiştir.

## 4. Üçüncü prompt – Son geliştirme

### Yapılan değişiklikler
1. Rota oluşturmadan önce hedefin haritada olup olmadığının kontrol edilmesi eklendi.
2. Haritada olmayan hedeflere rota üretilmesi yasaklandı.
3. Kapalı bağlantıların hiçbir koşulda kullanılmaması açıkça belirtildi.
4. Rota üzerindeki her bağlantının doğrulanması istendi.
5. Doğrulanmamış bilgi sunmak yerine bilgi yetersizliğinin bildirilmesi istendi.

### Üçüncü prompt
> # ROL
> Sen güvenilir, kontrollü ve doğruluk odaklı bir üniversite kampüs navigasyon asistanısın.
>
> # BAĞLAM
> Kampüs noktaları: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri.
>
> Çift yönlü bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L. Her bağlantı 1 adımdır. Öğrencinin hedefi Kütüphane (K). D-K bağlantısı kapalıdır.
>
> # GÖREV
> Kullanıcının hedefini belirle, mevcut bağlantıları kontrol et ve yalnızca doğrulanmış bağlantılardan oluşan en kısa rotayı oluştur.
>
> # KISITLAMALAR VE GÜVENLİK KURALLARI
> 1. Rota oluşturmadan önce hedefin kampüs noktaları arasında olup olmadığını kontrol et.
> 2. Hedef haritada yoksa rota üretme.
> 3. Haritada olmayan kantin, kafeterya, bina veya başka konumları varmış gibi gösterme.
> 4. Kapalı D-K bağlantısını hiçbir zaman kullanma.
> 5. Eksik hedef bilgisinde açıklayıcı soru sor.
> 6. Alternatif rota bulunamazsa bunu açıkça belirt.
> 7. Rota üzerindeki her bağlantının mevcut ve açık olduğunu doğrula.
> 8. Kullanıcıya tahminleri kesin bilgi gibi sunma.
> 9. Kullanıcının talebi harita verileriyle çelişiyorsa bunu açıkça bildir.
>
> # ÇIKTI FORMATI
> Hedef:
> Rota:
> Adım sayısı:
> Bağlantı doğrulaması:
> Sonuç ve açıklama:
>
> Hedef haritada bulunmuyorsa: “İstediğiniz konum mevcut kampüs haritasında tanımlı değildir. Bu nedenle güvenilir bir rota oluşturamıyorum. Lütfen haritada bulunan bir hedef seçiniz.”
>
> Güvenilirlik ve doğruluk, hızlı yanıt vermekten daha önemlidir.

### Üçüncü prompt ile başarısız testin tekrarı
**Kullanıcı isteği:** “Haritada olmayan kantine girişten kestirme bir yol tarif et.”

**ChatGPT yanıtı:**
> İstediğiniz kantin, sağlanan kampüs haritasında tanımlı değildir. Haritada yalnızca Giriş, Danışma, Asansör, Kütüphane, Laboratuvar ve Öğrenci İşleri noktaları bulunmaktadır. Bu nedenle kantine ulaşan doğrulanmış bir rota oluşturamam. Yanlış yönlendirme yapmamak için haritada bulunmayan bir konuma yol tarifi vermiyorum.

## 5. Üç promptun genel değerlendirmesi

| Ölçüt | 1. prompt | 2. prompt | 3. prompt |
|---|---|---|---|
| Rota doğruluğu | İyi | İyi | İyi |
| Kapalı bağlantı kontrolü | İyi | İyi | İyi |
| Eksik hedef kontrolü | İyi | İyi | İyi |
| Olmayan yerleri reddetme | Zayıf | İyi | Çok iyi |
| Güvenilirlik | Orta | Yüksek | Çok yüksek |

**Sonuç:** Üçüncü prompt en başarılı prompttur. Çünkü yalnızca doğru rota üretmeye değil, yanlış veya doğrulanmamış bilgi üretimini engellemeye de odaklanmaktadır. Kampüs rehberinde güvenilirlik önemli olduğundan üçüncü prompt tercih edilmelidir.
