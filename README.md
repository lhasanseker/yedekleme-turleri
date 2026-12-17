# Yedekleme Türlerinin Karşılaştırılması

Bu notlar dört yedekleme yöntemini iki başlıkta karşılaştırır.

* Ayna yedekleme ve tam yedekleme
* Disk imajı ve anlık görüntü

---

# 1. Ayna Yedekleme ve Tam Yedekleme

## 1.1. Tam Yedekleme Nedir?

Tam yedekleme, seçilen bütün dosya ve verilerin belirli bir tarihte eksiksiz olarak yedeklenmesidir.

Her tam yedekleme işleminde verilerin tamamı yeniden kopyalanır.

Örnek:

```text
01.07.2026 Tam Yedek
├── proje-dosyalari
├── veritabani
├── yapilandirma-dosyalari
└── kullanici-dosyalari
```

Daha sonra kaynak sistemde bir dosya silinse bile, eski tam yedek içerisinde bu dosya bulunmaya devam edebilir.

### Avantajları

* Bütün veriler tek bir yedekte bulunur.
* Geri yükleme işlemi kolaydır.
* Önceki tarihlerdeki verilere dönülebilir.
* Başka yedeklere bağımlı değildir.

### Dezavantajları

* Fazla depolama alanı kullanır.
* Yedekleme işlemi uzun sürebilir.
* Her işlemde bütün veriler tekrar kopyalanır.

---

## 1.2. Ayna Yedekleme Nedir?

Ayna yedekleme, kaynak klasörün veya diskin hedef konumda birebir kopyasının tutulmasıdır.

Kaynak sistemde yapılan değişiklikler hedef sisteme de aktarılır.

Örnek kaynak klasör:

```text
proje/
├── index.php
├── config.php
└── bilgiler.txt
```

Ayna yedekleme sonrasında hedef klasör:

```text
yedek/
├── index.php
├── config.php
└── bilgiler.txt
```

Kaynak klasörde `bilgiler.txt` dosyası silinir ve tekrar senkronizasyon yapılırsa, hedefteki dosya da silinebilir.

### Avantajları

* Kaynak ve hedef aynı dosya yapısına sahiptir.
* Dosyalara doğrudan erişilebilir.
* Geri yükleme işlemi hızlıdır.
* Güncel bir kopya oluşturur.

### Dezavantajları

* Yanlışlıkla silinen dosyalar yedekten de silinebilir.
* Eski dosya sürümleri genellikle saklanmaz.
* Fidye yazılımı tarafından şifrelenen dosyalar aynaya da aktarılabilir.
* Tek başına güvenli bir geçmiş yedekleme yöntemi değildir.

---

## 1.3. Ayna Yedekleme ile Tam Yedekleme Arasındaki Farklar

| Özellik                  | Tam Yedekleme                                      | Ayna Yedekleme                            |
| ------------------------ | -------------------------------------------------- | ----------------------------------------- |
| Temel amaç               | Verilerin belirli bir tarihteki kopyasını saklamak | Kaynağın güncel birebir kopyasını tutmak  |
| Silinen dosyalar         | Önceki yedekte kalabilir                           | Hedef sistemden de silinebilir            |
| Eski sürümlere dönüş     | Mümkündür                                          | Genellikle mümkün değildir                |
| Dosya biçimi             | Arşiv veya özel backup formatı olabilir            | Normal klasör yapısındadır                |
| Depolama kullanımı       | Genellikle yüksektir                               | Kaynak veri boyutuna yakındır             |
| Geri yükleme             | Yedek dosyasının açılması gerekebilir              | Dosyalar doğrudan kullanılabilir          |
| Zararlı değişiklik riski | Eski yedekler korunabilir                          | Zararlı değişiklikler aynaya yansıyabilir |

## Temel Fark

> Tam yedekleme, verilerin belirli bir tarihteki durumunu korur. Ayna yedekleme ise kaynağın en güncel durumunu hedefte birebir tutar.

Ayna yedekleme, klasik backup yönteminden çok senkronizasyon işlemine benzer.

Bu nedenle yalnızca ayna yedekleme kullanmak yeterli değildir. Ayna yedeklemenin yanında eski sürümlerin saklandığı tam veya artımlı yedekler de kullanılmalıdır.

---

# 2. Disk İmajı ve Anlık Görüntü

## 2.1. Disk İmajı Nedir?

Disk imajı, bir diskin veya disk bölümünün tamamının tek bir dosya halinde kopyalanmasıdır.

Disk imajı aşağıdaki verileri içerebilir:

* İşletim sistemi
* Disk bölümleri
* Açılış kayıtları
* Kurulu programlar
* Sistem ayarları
* Kullanıcı dosyaları
* Dosya sistemi bilgileri

Örnek:

```text
Sunucu Diski
      ↓
server-disk-image.img
```

Disk arızalandığında bu imaj yeni bir diske geri yüklenebilir.

### Avantajları

* Sistemin tamamı geri yüklenebilir.
* Yeni bir diske aktarılabilir.
* İşletim sistemini yeniden kurma ihtiyacını azaltır.
* Kaynak sistemden bağımsız bir konumda saklanabilir.
* Felaket kurtarma işlemlerinde kullanılabilir.

### Dezavantajları

* Yedek dosyası büyük olabilir.
* Oluşturulması uzun sürebilir.
* Çok fazla depolama alanı kullanabilir.
* Tek bir dosyayı geri yüklemek bazı araçlarda zor olabilir.

---

## 2.2. Anlık Görüntü Nedir?

Anlık görüntü veya snapshot, bir sistemin belirli bir andaki durumunun kaydedilmesidir.

Snapshot özellikle şu sistemlerde kullanılır:

* Sanal makineler
* VPS sunucular
* Bulut sunucular
* Sanallaştırma platformları
* Geliştirme ve test ortamları

Örnek kullanım:

```text
Güncelleme öncesi snapshot alınır
                 ↓
Sistem güncellenir
                 ↓
Sorun oluşursa snapshot'a geri dönülür
```

Snapshot genellikle bütün diski yeniden kopyalamaz. İlk snapshot oluşturulduktan sonra sistemde meydana gelen değişiklikleri takip eder.

Bu nedenle snapshot oluşturma işlemi oldukça hızlıdır.

### Avantajları

* Hızlı oluşturulur.
* Sistemi kısa sürede önceki durumuna döndürür.
* Güncelleme öncesinde güvenli bir geri dönüş noktası sağlar.
* Test ve geliştirme ortamları için uygundur.
* İlk oluşturulduğunda az depolama alanı kullanabilir.

### Dezavantajları

* Genellikle kaynak sisteme bağımlıdır.
* Ana disk bozulursa snapshot da kullanılamayabilir.
* Başka bir sunucuya taşınması zor olabilir.
* Uzun süreli backup yöntemi olarak tek başına yeterli değildir.
* Snapshot sayısı arttıkça sistem performansı etkilenebilir.

---

## 2.3. Disk İmajı ile Anlık Görüntü Arasındaki Farklar

| Özellik             | Disk İmajı                                 | Anlık Görüntü                             |
| ------------------- | ------------------------------------------ | ----------------------------------------- |
| Kapsam              | Diskin veya disk bölümünün tamamı          | Sistemin belirli bir andaki durumu        |
| Oluşturma süresi    | Genellikle uzundur                         | Genellikle çok hızlıdır                   |
| Bağımsızlık         | Bağımsız bir dosya olarak saklanabilir     | Genellikle kaynak sisteme bağlıdır        |
| Taşınabilirlik      | Başka bir diske veya sisteme aktarılabilir | Platforma veya sağlayıcıya bağlı olabilir |
| Depolama alanı      | Genellikle yüksektir                       | İlk aşamada daha düşüktür                 |
| Kullanım amacı      | Tam sistem kurtarma                        | Hızlı geri dönüş                          |
| Uzun süreli saklama | Uygundur                                   | Tek başına uygun değildir                 |
| Kaynak disk arızası | Başka yerde saklanıyorsa kullanılabilir    | Kaynak diske bağlıysa kaybolabilir        |

## Temel Fark

> Disk imajı, diskin tamamının bağımsız bir kopyasıdır. Snapshot ise mevcut sistem için oluşturulan hızlı bir geri dönüş noktasıdır.

Disk imajı genellikle uzun süreli sistem yedekleme ve felaket kurtarma amacıyla kullanılır.

Snapshot ise güncelleme, test veya yapılandırma değişikliği öncesinde kısa süreli güvenlik sağlamak için kullanılır.

---

# 3. Kısa Özet

| Backup yöntemi | Kısa açıklama                                              |
| -------------- | ---------------------------------------------------------- |
| Tam yedekleme  | Bütün verilerin belirli bir tarihte eksiksiz kopyalanması  |
| Ayna yedekleme | Kaynağın güncel durumunun hedefte birebir tutulması        |
| Disk imajı     | Diskin tamamının bağımsız bir dosya olarak kopyalanması    |
| Anlık görüntü  | Sistemin belirli bir andaki durumunun hızlıca kaydedilmesi |

---

# 4. Hangi Durumda Hangisi Kullanılmalıdır?

## Tam Yedekleme

Şu durumlarda tercih edilebilir:

* Eski dosyalara geri dönülmek isteniyorsa
* Bütün verilerin düzenli olarak korunması gerekiyorsa
* Kolay geri yükleme isteniyorsa

## Ayna Yedekleme

Şu durumlarda tercih edilebilir:

* Dosyaların ikinci bir konumda sürekli güncel tutulması gerekiyorsa
* Dosyalara hızlı erişim isteniyorsa
* İki sistem arasında senkronizasyon yapılacaksa

Ayna yedekleme tek başına kullanılmamalıdır.

## Disk İmajı

Şu durumlarda tercih edilebilir:

* İşletim sistemi dahil bütün sistem korunacaksa
* Disk değiştirilecekse
* Felaket durumunda sistem tamamen geri yüklenecekse
* Sunucunun veya bilgisayarın tam kopyası gerekiyorsa

## Anlık Görüntü

Şu durumlarda tercih edilebilir:

* Sistem güncellemesi yapılacaksa
* Yeni bir yapılandırma denenecekse
* Kısa süreli hızlı geri dönüş noktası gerekiyorsa
* Sanal makine veya VPS üzerinde test yapılacaksa

---

# 5. Sonuç

Tam yedekleme ve disk imajı, uzun süreli veri koruma için daha uygun yöntemlerdir.

Ayna yedekleme ve snapshot ise hızlı erişim ve hızlı geri dönüş sağlasa da tek başlarına güvenli bir backup sistemi oluşturmaz.

Güvenilir bir yedekleme sisteminde bu yöntemler birlikte kullanılabilir.

Örnek bir backup planı:

```text
Her gün: Ayna veya artımlı yedek
Her hafta: Tam yedek
Önemli güncellemelerden önce: Snapshot
Belirli aralıklarla: Disk imajı
Yedeklerin bir kopyası: Farklı sunucu veya bulut depolama
```

En önemli nokta, yedeklerin yalnızca oluşturulması değil, düzenli olarak geri yükleme testlerinin de yapılmasıdır.
