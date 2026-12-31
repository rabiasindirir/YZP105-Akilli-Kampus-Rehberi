# Görev 4 – Bireysel Değerlendirme

## 1. Tabela tanıma işleminde hangi makine öğrenmesi türü kullanılabilir?
Kampüs tabelalarını tanımak için denetimli öğrenme (Supervised Learning) kullanılabilir. Model, önceden etiketlenmiş tabela görüntüleriyle eğitilir. Örneğin Kütüphane, Laboratuvar ve Öğrenci İşleri tabelalarının görüntüleri ayrı sınıflara ayrılır. Model yeni bir görüntüyle karşılaştığında tabelanın hangi sınıfa ait olduğunu tahmin eder.

## 2. CNN ve aktarımlı öğrenme bu sistemde nasıl kullanılabilir?
CNN (Convolutional Neural Network), görüntülerdeki şekil, kenar, renk ve desen gibi özellikleri öğrenebilen bir derin öğrenme modelidir. Kampüs tabelalarının görüntülerini analiz ederek tabelanın hangi noktaya ait olduğunu belirleyebilir.

Aktarımlı öğrenme (Transfer Learning) sayesinde daha önce büyük görüntü veri kümeleriyle eğitilmiş bir model kampüs tabelalarına uyarlanabilir. Böylece sıfırdan model eğitmeye göre daha az veri ve eğitim süresiyle başarılı sonuçlar elde edilebilir.

## 3. ELIZA ile günümüzdeki büyük dil modelleri arasındaki temel fark nedir?
1966 yılında geliştirilen ELIZA, belirli kelimelere ve kalıplara göre cevap veren kural tabanlı bir sohbet programıdır. Gerçek anlamda cümlelerin anlamını kavrayamaz ve sınırlı cevaplar üretir.

Günümüzdeki büyük dil modelleri ise çok büyük metin veri kümeleri üzerinde eğitilir. Kelimeler arasındaki ilişkileri ve bağlamı öğrenerek daha doğal, çeşitli ve kapsamlı cevaplar oluşturabilir. Farklı konulardaki sorulara uyum sağlayabilir; ancak bu durum her yanıtının doğru olduğu anlamına gelmez.

## 4. Kampüs rehberinde hangi durumlarda kural tabanlı sistemler tercih edilebilir?
Kural tabanlı sistemler belirli ve önceden tanımlanmış durumlarda tercih edilebilir:
- Bir bağlantı kapalı olduğunda alternatif rota oluşturulması.
- Kullanıcının hedef belirtmemesi durumunda hedef sorulması.
- Haritada bulunmayan konumlara rota verilmemesi.
- Engelli erişimine uygun olmayan bir yolun önerilmemesi.
- Bir binanın ziyaretçilere kapalı olması durumunda uyarı verilmesi.

Bu kurallar, sistemin belirli durumlarda tutarlı ve kontrol edilebilir kararlar vermesini sağlar.

## 5. Yapay zekânın yanlış yönlendirme yapması nasıl önlenebilir?
Güncel ve doğrulanmış kampüs haritası kullanılmalıdır. Rota oluşturulmadan önce bağlantıların açık veya kapalı olduğu kontrol edilmelidir. Ayrıca haritada olmayan konumlar sisteme eklenmemeli, rotalar BFS gibi uygun algoritmalarla hesaplanmalı, düşük güvenli tabela tahminleri insan kontrolüne gönderilmeli ve sistem düzenli olarak test edilmelidir. Doğrulanmamış bilgiler kesinmiş gibi sunulmamalıdır.

## 6. Kullanıcıların kişisel verilerini korumak için hangi önlemler alınmalıdır?
- Gereksiz kişisel bilgiler toplanmamalıdır.
- Kullanıcıların konum bilgileri izinsiz kaydedilmemelidir.
- Veriler güvenli şekilde saklanmalı ve şifrelenmelidir.
- Yetkisiz erişimler engellenmelidir.
- Kişisel bilgiler üçüncü kişilerle izinsiz paylaşılmamalıdır.
- Veriler yalnızca belirlenen amaç doğrultusunda kullanılmalıdır.

## 7. Gerçekleştirilen deneylerde karşılaşılan en önemli hata nedir?
Deneylerde karşılaşılan en önemli hata, haritada bulunmayan kantin için rota istenmesi durumunda basit promptun doğrulanmamış bir güzergâh önermesidir. Sistem, kantinin haritada bulunmadığını yeterince dikkate almadan G → D → O şeklinde bir rota belirtmiştir. Ancak bu rotanın kantine ulaştığına dair herhangi bir bilgi bulunmamaktadır.

Bu hata, yapay zekânın eksik bilgiler karşısında tahminde bulunabileceğini göstermiştir. Geliştirilmiş promptlarda haritada bulunmayan konumlara rota verilmemesi kuralı eklenerek bu sorun giderilmiştir.

## 8. Sistem hangi durumlarda insan kontrolüne ihtiyaç duyar?
- Tabela görüntüsü bulanık veya okunamayacak durumdaysa.
- Modelin güven skoru düşükse.
- Birden fazla tabela sınıfı arasında kararsız kalıyorsa.
- Harita ile gerçek kampüs bağlantıları uyuşmuyorsa.
- Bir bağlantının açık veya kapalı olduğu doğrulanamıyorsa.
- Kullanıcı engelli erişimi veya acil durum gibi özel yönlendirme talep ediyorsa.
- Sistem haritada bulunmayan bir konumla ilgili soru alıyorsa.

## Genel kişisel değerlendirme
Bu çalışma sonucunda yapay zekâ destekli kampüs rehberinin yalnızca doğru rota oluşturmasının yeterli olmadığı görülmüştür. Sistem aynı zamanda eksik bilgileri fark etmeli, kapalı bağlantıları kontrol etmeli ve emin olmadığı durumlarda insan desteğine başvurmalıdır. Bu özellikler kullanıcı güvenliği ve sistem güvenilirliği açısından önemlidir.
