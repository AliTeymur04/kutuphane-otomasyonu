<style>
  h1, h2, h3, h4 { page-break-after: avoid; page-break-inside: avoid; }
  p, li { orphans: 3; widows: 3; }
  .section { page-break-inside: avoid; margin-bottom: 20px; }
  table { page-break-inside: avoid; }
</style>

# Kütüphane Yönetim Sistemi - Proje Raporu

**Proje Yürütücüleri:**  
Muhammed Ali Teymur - 242511303  
Ali Furkan Keman - 232511031

<div class="section">

## 1. Proje Özeti ve Amacı

Kütüphane Yönetim Sistemi, kütüphanelerin sahip olduğu kitap envanterinin, üye kayıtlarının ve ödünç verme süreçlerinin dijital bir ortamda, entegre ve güvenli bir biçimde yönetilmesini sağlamak amacıyla geliştirilmiş kapsamlı bir otomasyon yazılımıdır. Geleneksel kayıt tutma yöntemlerinin getirdiği zaman kaybı, veri tutarsızlığı ve hata risklerini en aza indirmeyi hedefleyen bu sistem, hem kütüphane personeline (adminler) hem de kütüphaneyi kullanan üyelere özel arayüzler sunmaktadır.

Projenin temel amacı, kitapların durumunun (rafta, ödünç verilmiş vb.) anlık olarak takip edilmesi, üye işlemlerinin hızlıca gerçekleştirilebilmesi ve kütüphane verimliliğini artıracak istatistiksel verilerin üretilebilmesidir. Aynı zamanda modern yazılım mimarisi prensipleri gözetilerek geliştirilen bu uygulama, sürdürülebilir ve ölçeklenebilir bir yapıya sahiptir.

</div>

<div class="section">

## 2. Kullanılan Teknolojiler ve Geliştirme Ortamı

Proje, modern web geliştirme standartlarına (Web 2.0) uygun olarak tasarlanmış ve tam yığın (full-stack) geliştirme yaklaşımı benimsenerek hayata geçirilmiştir.

### 2.1 Backend (Sunucu Tarafı) ve Core Teknolojiler
- **Node.js:** Projenin çekirdek çalışma zamanı ortamı olarak Node.js tercih edilmiştir. Bu sayede asenkron ve olay güdümlü (event-driven) yapısı ile yüksek eşzamanlı istekler hızlı bir şekilde işlenebilmektedir.
- **Express.js:** Web sunucusunun ayaklandırılması, HTTP isteklerinin karşılanması (Routing, Middleware yapıları) için standart haline gelmiş olan Express framework'ü kullanılmıştır.
- **MySQL2 (\`mysql2/promise\`):** Veritabanı işlemleri için standart `mysql` paketi yerine, modern JavaScript asenkron yapılarıyla (async/await) tam uyumlu çalışan `mysql2` kütüphanesi tercih edilmiştir. Connection pool mantığı ile veritabanı bağlantı performansından en yüksek verim alınmıştır.
- **EJS (Embedded JavaScript):** İstemciye dinamik HTML sayfaları sunabilmek adına sunucu taraflı render (Server-Side Rendering) işlemi için EJS şablon motoru seçilmiştir. Bu sayede veritabanından alınan veriler anında HTML içine gömülerek hızlı yüklenme (fast load) elde edilmiştir.

### 2.2 Frontend (İstemci Tarafı)
- **HTML5 & CSS3:** Klasik ve sade bir tasarım dili hedeflenerek, herhangi bir ağır frontend framework (React, Vue vb.) yerine doğrudan DOM manipülasyonu sağlayan saf teknolojiler kullanılmıştır. Tasarım `style.css` içerisinde özelleştirilmiş sınıflarla şekillendirilmiştir.
- **Vanilla JavaScript:** Kullanıcı tarafındaki dinamik kontroller (form doğrulama, modal pencere işlemleri, AJAX/Fetch istekleri) herhangi bir dış kütüphane (jQuery vb.) olmadan, yalın JavaScript ile kodlanmış ve `script.js` dosyasında modüler hale getirilmiştir.
- **EJS Partials:** Tekrarlayan kod blokları (sidebar, navigasyon menüsü, footer) `views/partials` dizininde modüler parçalar (partials) halinde saklanarak DRY (Don't Repeat Yourself) prensibi uygulanmıştır.

</div>

<div class="section">

## 3. Sistem Mimarisi ve Modüler Yapı (Routing)

Express.js ile oluşturulan sunucu yapısı, işlevsel bazda farklı modüllere ayrılmış ve kodun okunabilirliği üst düzeye çıkarılmıştır. Tüm API uç noktaları `routes` dizini altında organize edilmiştir:

- **Auth Modülleri (`auth.js` ve `uye-auth.js`):** Yöneticilerin ve normal üyelerin sisteme güvenli giriş/çıkış işlemlerini yönetir. Şifre hash'leme ve oturum (session/cookie) doğrulama kontrolleri burada gerçekleştirilir.
- **Kitap Yönetim Modülü (`kitaplar.js`):** Envantere yeni kitap ekleme, mevcut kitapların bilgilerini (sayfa sayısı, yazar, basım yılı) güncelleme ve silme (CRUD) işlemlerinden sorumludur.
- **Üye Yönetim Modülü (`uyeler.js`):** Sistemi kullanacak kişilerin kayıt işlemleri, sistem dışı bırakılmaları veya bilgilerinin güncellenmesi işlemlerini barındırır.
- **Ödünç İşlemleri Modülü (`odunc.js`):** Kütüphanenin en kritik modüllerinden biridir. Kitapların kullanıcılara verilmesi, beklenen iade tarihlerinin hesaplanması, gecikme durumları ve kitap teslim alma fonksiyonlarını yürütür.
- **Kategori Modülü (`kategoriler.js`):** Kitapların belirli türlere (Roman, Bilim Kurgu, Tarih, Akademik vb.) ayrılarak daha kolay listelenmesi/filtrelenmesini sağlayan sınıflandırma uç noktalarıdır.
- **İstatistik Modülü (`istatistikler.js`):** Kütüphanenin güncel doluluk durumu, en çok okunan kitaplar, kayıtlı toplam üye sayısı gibi metrikleri dashboard paneline besler.

</div>

<div class="section">

## 4. Veritabanı (MySQL) Mimarisi ve Tablo İlişkileri

Sistemin veri bütünlüğünü sağlamak adına detaylı bir ilişkisel veritabanı modeli kurgulanmıştır. Temel tablolar ve sütun özellikleri şu şekildedir:

### 4.1 adminler Tablosu
Sistem yöneticilerinin tutulduğu bu tablo; `admin_id` (Primary Key), `kullanici_adi`, `sifre` (SHA-256 vb. hash metotlarıyla güvenlik altına alınmış), `ad_soyad` ve iletişim bilgilerini içerir. Son giriş tarihleri (log) sistem güvenliği açısından kayıt altındadır.

### 4.2 uyeler Tablosu
Kütüphaneden aktif yararlanacak kullanıcıların bulunduğu tablodur. `uye_id` birincil anahtarı etrafında kullanıcının adı, soyadı, telefon, e-posta iletişim bilgileri ve sisteme dahil olma tarihi saklanmaktadır. Aynı zamanda üyenin onay durumu (beklemede, onaylandı, reddedildi) bu tablo üzerinden yönetilir.

### 4.3 kitaplar Tablosu
Kitap envanterini oluşturan ana merkezdir. `kitap_id` haricinde her kitabın eşsiz uluslararası numarası olan `isbn` değeri de indekslenmiştir. Tabloda kitabın durumu (Rafta, Ödünç Verildi, Kayıp vb.) anlık olarak güncellenir. Bu tablo aynı zamanda `kategori_id` üzerinden `kategoriler` tablosuna bağlıdır (Foreign Key).

### 4.4 oduncislemleri Tablosu
Kitap alışveriş sürecinin doğrudan kaydedildiği iş akışı tablosudur. Ortasında yer alan (Junction Table) yapısıyla; `kitap_id` ve `uye_id` yabancı anahtarlarını barındırır. Kitabın ne zaman teslim alındığı, ne zaman iade edilmesi gerektiği (teslimTarihi) ve gerçekte ne zaman iade edildiği (iadeTarihi) kayıt altındadır.

### 4.5 Destekleyici Tablolar
- **kitap_talepleri:** Üyelerin, henüz rafta olan kitapları kendilerine ayırtmaları (rezervasyon) sürecini tutar.
- **uzatma_talepleri:** Ödünç alınan ancak henüz okuması bitirilemeyen kitaplar için sistem üzerinden ek süre talep edilmesini sağlar.
- **hareketler:** Sistemin genel log (kayıt) merkezidir. Yönetici kitap eklediğinde veya üye sildiğinde `islem`, `tarih` ve ilgili ID'lerle beraber kimin ne işlem yaptığı bu tabloya kazınır. Bu yapı, veri kaybı veya usulsüz işlem gibi durumlarda geriye dönük inceleme (audit) yapılmasına imkân tanır.

</div>

<div class="section">

## 5. Sistem Güvenliği ve Altyapı İzolasyonu

Günümüz web uygulamaları için kritik öneme sahip olan güvenlik ilkeleri, projenin en başından itibaren uygulanmıştır. 

- **Environment Yalıtımı (`dotenv`):** Veritabanı kullanıcı adları, şifreler, port numaraları ve kritik API anahtarları kaynak kod (source code) içerisine asla doğrudan (hard-coded) yazılmamıştır. Tüm bu bilgiler sunucu ortamında (Environment) çalışan `.env` dosyası üzerinden okunmaktadır.
- **Esnek Connection Pool (Bağlantı Havuzu):** Veritabanı bağlantı dosyası olan `db.js`, projenin o an yerel (localhost) ortamda mı yoksa uzak sunucuda (Railway vb. cloud) mı çalıştığını tespit eder ve veritabanı stringini dinamik oluşturur. Bağlantılar Pool mantığıyla sıraya alınır (queueLimit), böylece ani trafik veya yoğun istek altında sunucunun kilitlenmesi önlenir.
- **CORS Politikaları:** `cors` middleware entegrasyonu ile API uç noktalarına sadece yetkili ve belirli kökenlerden (origins) gelen isteklerin kabul edilmesi sağlanmıştır. Olası siber saldırıların (Cross Site Scripting - XSS) önüne geçilmesi, veri doğrulama mantığı ile desteklenmiştir.
- **Güvenli Dışa Aktarım (Export):** İstatistik raporlarının veya üye listelerinin fiziksel arşivlenebilmesi için `xlsx` kütüphanesi sisteme entegre edilmiştir. Yöneticiler tek tıkla verileri Excel formatında güvenli bir şekilde bilgisayarlarına indirebilir.

</div>

<div class="section">

## 6. Ara Yüz (UI) ve Kullanıcı Deneyimi (UX)

Sistemin çok geniş bir kullanıcı kitlesi (öğrenciler, kütüphane ofis çalışanları, akademisyenler) profiline hitap ettiği düşünülerek arayüz geliştirilmiştir. Arayüzün barındırdığı temel kriterler şunlardır:

1. **Responsiveness (Duyarlılık):** Uygulama arayüzü, masaüstü monitörler ile mobil cihaz ekranları arasında kusursuz bir geçiş yapabilecek ızgara (grid/flex) yapıları üzerinde oturtulmuştur.
2. **AJAX ve Kesintisiz Kullanım:** Form gönderimleri (Ör: yeni kitap ekleme, uye girişi yapma) sayfanın tamamını yenilemek (page-reload) yerine Fetch API ile asenkron yürütülür. Doğrulama mesajları veya hatalar, dinamik pop-up veya alert bileşenleri aracılığıyla kullanıcıya anında bildirilir.
3. **Sezgisel Kontrol Paneli (Dashboard):** Yöneticiler sisteme giriş yaptıklarında karşılarında özet bir bakış açısı sunan istatistik verilerini (Toplam Kitap, Günü Geçen Teslimatlar) kart formatında ve kolayca algılanabilir renk temaları ile görüntüleyebilirler.

</div>

<div class="section">

## 7. Sonuç ve Gelecek Geliştirmeler

Bu proje, güçlü bir relational veritabanı (MySQL) üzerinde yükselen tam donanımlı Node.js mimarisi ile temel kütüphane otomasyon eksiklerini fazlasıyla kapatmaktadır. MVC (Model-View-Controller) benzeri bir tasarım prensibi ile Routes, Views(EJS) ve veritabanı mantığının ayrı tutulması sayesinde projenin gelecekte yeni sürüm ve özelliklere uyarlanması (Scale up) oldukça kolaylaşmıştır.

Gelecek versiyonlarda projeye entegre edilebilecek özellikler arasında; Barkod ve QR kod okuyucu mekanizmaları ile fiziksel envanter takibi, AI (Yapay zeka) temelli kitap tavsiye sistemleri ve gecikmelere bağlı e-posta/SMS bildirim otomasyonları öngörülmektedir. 

Sonuç itibarıyla, "Kütüphane Yönetim Sistemi" verileri güvenle saklayan, izlenebilir ve akıcı bir idari otomasyon yazılımı olma hedefine başarıyla ulaşmıştır.

</div>
