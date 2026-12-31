# Görev 1 – Rota Planlama ve Karar Kuralları

## 1. Kampüs ağı
![Kampüs Grafı ve Alternatif Rota](kanitlar/kampus_graf.png)

Noktalar:
- G: Giriş
- D: Danışma
- A: Asansör
- K: Kütüphane
- L: Laboratuvar
- O: Öğrenci İşleri

Çift yönlü bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L. Her bağlantının maliyeti 1 adımdır. Listede olmayan bağlantılar mevcut değildir.

Bu çalışmada öğrenci grubu çift olduğu için hedef Kütüphane (K), kapalı bağlantı D–K'dir.

## 2. Tüm bağlantılar açıkken en kısa rota
Rota: **G → D → K**

- G–D: 1 adım
- D–K: 1 adım
- Toplam: **2 adım**

## 3. D–K bağlantısı kapalıyken alternatif en kısa rota
D–K bağlantısı kullanılamaz. Alternatif en kısa rota:

**G → A → L → K**

- G–A: 1 adım
- A–L: 1 adım
- L–K: 1 adım
- Toplam: **3 adım**

## 4. BFS ve DFS karşılaştırması
**BFS (Breadth-First Search / Genişlik Öncelikli Arama)** başlangıç düğümünden itibaren komşuları katman katman ziyaret eder. Her bağlantının maliyeti eşit olduğunda en az kenar sayısına sahip yolu garanti eder. Genellikle kuyruk (queue) veri yapısını kullanır.

**DFS (Depth-First Search / Derinlik Öncelikli Arama)** bir dal boyunca mümkün olduğunca ilerler, sonra geri dönerek diğer dalları inceler. Yığıt (stack) veya özyineleme kullanabilir. Hedefe ulaşabilir ancak bulduğu ilk yolun en kısa yol olması garanti değildir.

**Tercih:** Bu problemde BFS daha uygundur. Çünkü her bağlantı 1 adım maliyetlidir ve amaç en az adımlı rotayı bulmaktır. Kapalı D–K bağlantısı aramadan çıkarıldığında BFS, G → A → L → K rotasını 3 adımda bulur.

## 5. IF–THEN karar kuralları

### Kural 1 – Bağlantının kapalı olması
**IF:** Kullanıcının rotasında kullanılması gereken D–K bağlantısının kapalı olduğu tespit edilirse,

**THEN:** Sistem D–K bağlantısını kullanmaz, kullanıcıya bağlantının kapalı olduğunu bildirir ve yalnızca açık bağlantılardan alternatif en kısa rotayı hesaplar.

**Bu senaryodaki işleyiş:** Kullanıcı Kütüphane'ye gitmek istediğinde D–K kapalı olduğu için sistem G → A → L → K rotasını önerir. Rota 3 adımdır.

### Kural 2 – Hedef bilgisinin belirtilmemesi
**IF:** Kullanıcı gideceği hedef noktayı belirtmezse,

**THEN:** Sistem rastgele bir hedef veya rota seçmez; kullanıcıya hangi noktaya gitmek istediğini sorar.

**Bu senaryodaki işleyiş:** Kullanıcı “Bana yol göster.” derse sistem “Kampüste hangi noktaya gitmek istiyorsunuz: Danışma, Asansör, Kütüphane, Laboratuvar veya Öğrenci İşleri?” diye sorar.
