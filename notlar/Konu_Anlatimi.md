# Sistem Yöneticiliği · Konu anlatımı

## SY 1 · Sunucu Sistemlerine Giriş

### Slayt 1 · Sunucu sistemlerine giriş

Tarayıcın bir sayfa istediğinde isteği alan bilgisayar sunucu görevindedir. Bu bölümde makineyi yaptığı işe göre adlandıracağız.

**Soru** · Bir web sitesini açarken istemci kimdir?

**Cevap** · İsteği gönderen tarayıcıdır.

### Slayt 2 · Sistem yöneticisinin işi

Bir kullanıcı ortak klasörü açamıyorsa yönetici bağlantıyı ve erişim izinlerini kontrol eder. Görevi gereği görebildiği özel verileri de korur.

**Soru** · Sistem yöneticisinin iki görevini yaz.

**Cevap** · Hizmetlerin çalışmasını sağlamak ve kullanıcı yetkilerini yönetmek.

### Slayt 3 · Not hesabı

Slayttaki plana göre iki görev ve vize önce yıl içi notunu oluşturur. Sonra yıl içi ve final eşit ağırlıkla birleştirilir. Bu, sunumdaki örnek plandır.

**Soru** · Yıl içi 70, final 90 ise sonuç kaç?

**Cevap** · 70 × 0,5 + 90 × 0,5 = 80.

### Slayt 4 · Sunucu nedir?

Sunucu, ağ üzerinden başka cihazların isteklerini karşılayan sistemdir. Örneğin bir dosya sunucusu sınıftaki tüm bilgisayarlara ders belgesi sağlayabilir.

**Soru** · Bir bilgisayarı sunucu yapan nedir?

**Cevap** · Ağ üzerinden istemcilere hizmet vermesi.

### Slayt 5 · İstek ve yanıt

Şemada okları takip et. İstemci bir kaynağı ister, sunucu isteği işler ve sonucu geri yollar. Birden çok istemci aynı sunucudan hizmet alabilir.

**Soru** · Bir telefon site açarken hangi roldedir?

**Cevap** · Telefon istemci, sayfayı gönderen sistem web sunucusudur.

### Slayt 6 · Sunucu türlerini ayır

Ortak klasör için dosya sunucusu, öğrenci kayıtları için veritabanı, sayfa sunmak için web sunucusu gerekir. Proxy aracı olur, DNS isim çözer.

**Soru** · Üç sunucu türünü görevleriyle yaz.

**Cevap** · Dosya sunucusu dosya paylaşır. Web sunucusu sayfa sunar. DNS sunucusu alan adlarını IP adresleriyle eşleştirir.

### Slayt 7 · Sunucu işletim sistemi

Birçok kullanıcı aynı anda kaynak ister. Sunucu işletim sistemi ağ hizmetlerini, kullanıcı hesaplarını ve paylaşılan kaynakları yönetir.

**Soru** · Bir klasöre kimlerin yazabileceği nasıl belirlenir?

**Cevap** · Kullanıcı ve gruplara erişim izinleri verilerek.

### Slayt 8 · İşletim sistemi aileleri

Windows Server ile Linux dağıtımları farklı işletim sistemi seçenekleridir. Aynı hizmeti farklı işletim sistemlerinde sunmak mümkündür.

**Soru** · Windows Server ve Linux neye örnektir?

**Cevap** · Sunucularda kullanılabilen işletim sistemlerine.

### Slayt 9 · Windows Server 2008

Bu tarihî sürümde slaytın odaklandığı nokta önyükleme süreci. Makine açılırken hangi işletim sisteminin başlatılacağını önyükleme yöneticisi belirler.

**Soru** · Slaytta hangi önyükleme yöneticisi geçiyor?

**Cevap** · Windows Boot Manager.

### Slayt 10 · Server Core

Tam masaüstü yerine daha az grafik bileşeni kurulur. Böylece yönetici birçok işi komutlarla veya uzaktan yapar.

**Soru** · Core kurulumunun bir avantajı nedir?

**Cevap** · Daha az bileşen sayesinde kaynak ve bakım ihtiyacı azalabilir.

### Slayt 11 · Core ekranını tanı

Ekranın sade görünmesi kurulumun başarısız olduğu anlamına gelmez. Core ortamında komut satırı temel yönetim aracıdır.

**Soru** · Masaüstü olmadan sunucu yönetilebilir mi?

**Cevap** · Evet. Komut satırı ve uzaktan yönetim araçları kullanılabilir.

### Slayt 12 · Hyper-V ne yapar?

Fiziksel sunucunun işlemci, bellek ve disk kaynakları birden çok sanal makineye ayrılır. Her makine kendi işletim sistemini çalıştırabilir.

**Soru** · Hyper-V hangi firmanın çözümüdür?

**Cevap** · Microsoft’un sunucu sanallaştırma çözümüdür.

### Slayt 13 · Fiziksel ve sanal makine

Bir fiziksel bilgisayarda iki sanal makine çalıştığını düşün. Birinin yeniden başlatılması diğerinin de yeniden başlamasını gerektirmez. Fiziksel cihazın arızası ise ikisini de etkileyebilir.

**Soru** · Sanal makineler hangi kaynakları paylaşır?

**Cevap** · Fiziksel işlemci, bellek, depolama ve ağ kapasitesini.

### Slayt 14 · Ağ erişim koruması

NAP, eski Windows ortamlarında ağa katılacak cihazın kurumun sağlık koşullarına uyup uymadığını kontrol ederdi. Örneğin güncellemesi eksik bir cihazın erişimi sınırlandırılabilirdi.

**Soru** · NAP neyi değerlendirir?

**Cevap** · İstemci cihazın belirlenen ağ sağlığı kurallarına uygunluğunu.

### Slayt 15 · Destek süresi

Slayttaki tarih Windows Server 2008’in genişletilmiş desteğinin sonunu anlatır. Bir sistem açılmaya devam etse bile düzenli güncelleme desteği sona erebilir.

**Soru** · Desteğin bitmesi neden önemlidir?

**Cevap** · Yeni güvenlik sorunları için olağan düzeltmeler gelmeyebilir.

### Slayt 16 · 2016 sürümlerini eşleştir

Slaytta yoğun sanallaştırma için Datacenter, daha az sanallaştırma için Standard, küçük işletme için Essentials öne çıkıyor.

**Soru** · Çok sayıda sanal makine çalıştıran firma hangi sürümle eşleşir?

**Cevap** · Datacenter.

### Slayt 17 · 2019 sürüm seçimi

Tabloyu okurken önce kurumun büyüklüğüne, ardından sanal makine ihtiyacına bak. Sürüm seçimi kullanım senaryosuna bağlıdır.

**Soru** · Küçük işletme için hangi sürüm öne çıkar?

**Cevap** · Essentials.

### Slayt 18 · Donanım gereksinimleri

Grafik arayüz daha fazla bellek ister. Slayttaki Server 2019 alt sınırları Core için 512 MB, grafik arayüz için 2 GB RAM ve depolama için 32 GB’tır.

**Soru** · Hangisi daha çok RAM ister?

**Cevap** · Grafik arayüzlü kurulum. Bunlar slayttaki asgari değerlerdir.

### Slayt 19 · Bölüm tekrarı

Bu sayfa kaynakçadır. Şu zinciri kurabiliyorsan bölümün ana fikrini öğrendin. Kullanıcı isteği gönderir, sunucu karşılar, işletim sistemi kaynakları yönetir.

**Soru** · Tek bilgisayarda iki sunucu işletim sistemi nasıl çalışır?

**Cevap** · Hyper-V gibi bir araçla iki sanal makine oluşturularak.

## SY 2 · Sanallaştırma ve Disk Yapıları

### Slayt 1 · Sanallaştırma ve disk yapıları

Birinci konu tek makineyi birden fazla ortam olarak kullanmak. İkinci konu birden çok fiziksel diski birlikte kullanmak.

**Soru** · Hyper-V ile RAID hangi işlere yarar?

**Cevap** · Hyper-V sanal makineleri, RAID diskleri birlikte yönetmeyi sağlar.

### Slayt 2 · Sanallaştırma nedir?

Bir fiziksel makinenin kaynaklarını mantıksal ortamlara ayırırsın. Örneğin bir sunucuda hem deneme hem üretim ortamı çalışabilir.

**Soru** · Sanallaştırmaya örnek ver.

**Cevap** · Aynı fiziksel sunucuda bir Windows ve bir Linux sanal makinesi çalıştırmak.

### Slayt 3 · Kapasiteyi değerlendirmek

Üç sunucu çoğu zaman boşta bekliyorsa işlerini yeterli kapasitedeki tek fiziksel sunucuda ayrı sanal makinelerde toplayabilirsin.

**Soru** · Sanallaştırmanın üç avantajını say.

**Cevap** · Kaynakları daha verimli kullanma, donanım maliyetini azaltma ve enerji tasarrufu.

### Slayt 4 · Merkezi yönetim

Farklı makineleri tek yönetim ekranından izlemek kolaylık sağlar. Hazır bir şablondan yeni makine açmak da her defasında sıfırdan kurulum süresini azaltır.

**Soru** · Hazır sanal makine şablonu ne kazandırır?

**Cevap** · Benzer sistemleri kısa sürede ve tutarlı biçimde kurmayı sağlar.

### Slayt 5 · Beş sanallaştırma türü

Neyi soyutladığını düşün. Bilgisayarın tamamı, disk alanı, ağ, kullanıcının masaüstü veya yalnızca bir uygulama olabilir.

**Soru** · Beş türü sıralayabilir misin?

**Cevap** · Sunucu, depolama, ağ, masaüstü ve dizüstü, uygulama sanallaştırması.

### Slayt 6 · Sanallaştırma yazılımları

Yazılım fiziksel kaynakları sanal makinelere sunar. Örneğin Hyper-V’de bir sanal makineye 4 GB bellek ayırabilirsin.

**Soru** · Sanal makineleri yöneten yazılım katmanına ne denir?

**Cevap** · Hipervizör. Hyper-V ve VMware ESXi örnek verilebilir.

### Slayt 7 · Microsoft Hyper-V

Hyper-V sanal işlemci, disk ve ağ bağdaştırıcısı gibi donanımlar sunar. Sanal makine bunları kendi donanımı gibi görür.

**Soru** · Konuk işletim sistemi nerede çalışır?

**Cevap** · Sanal makinenin içinde.

### Slayt 8 · Hyper-V kurulumuna giriş

Sonraki ekranlarda iki işi ayır. Önce Windows Server’a Hyper-V rolü eklenir. Ardından bu rol kullanılarak sanal makine oluşturulur.

**Soru** · Rolü kurmak tek başına konuk sistemi kurar mı?

**Cevap** · Hayır. Sanal makine ve konuk işletim sistemi ayrıca hazırlanır.

### Slayt 9 · Rol seçimi

Sihirbazda Hyper-V rolü seçilir. Bu adımla fiziksel sunucuya sanal makineleri çalıştırma yeteneği kazandırılır.

**Soru** · Bu ekranın amacı nedir?

**Cevap** · Sunucuya eklenecek rolü seçmek.

### Slayt 10 · Hyper-V Manager

Soldan fiziksel sunucuyu seçince ortada o sunucuya ait sanal makineler, sağda yapılabilecek işlemler görünür.

**Soru** · Bir sanal makinenin durumunu nereden izlersin?

**Cevap** · Hyper-V Manager içindeki sanal makine listesinden.

### Slayt 11 · Yeni sanal makine

New menüsünden Virtual Machine seçilince sihirbaz açılır. Bellek, ağ bağlantısı ve sanal disk gibi kaynaklar belirlenir.

**Soru** · Yeni sanal makine için üç kaynak say.

**Cevap** · İşlemci, RAM ve sanal disk.

### Slayt 12 · Konuk ekranı

Pencere içinde çalışan masaüstü sanal makineye aittir. Bağlantı penceresini kapatmakla konuk işletim sistemini kapatmak farklı işlemlerdir.

**Soru** · Bağlantı penceresi kapanınca sanal makine mutlaka durur mu?

**Cevap** · Hayır. Arka planda çalışmaya devam edebilir.

### Slayt 13 · RAID nedir?

Birden fazla fiziksel diski mantıksal bir düzen içinde kullanma yöntemidir. Verinin nasıl dağıtılacağını seçilen RAID seviyesi belirler.

**Soru** · Her RAID düzeyi disk arızasına dayanır mı?

**Cevap** · Hayır. RAID 0 yedeklilik sağlamaz.

### Slayt 14 · RAID neden kullanılır?

Seviyeye göre amaç hız, hata toleransı veya ikisinin dengesi olabilir. Yanlışlıkla silinen bir dosya aynadaki kopyadan da silinebilir.

**Soru** · RAID neden yedek yerine geçmez?

**Cevap** · Silinme gibi mantıksal hatalar tüm kopyalara yansıyabilir. Ayrı bir yedek gerekir.

### Slayt 15 · Yazılımsal RAID

Disklere hangi verinin yazılacağını işletim sistemi yönetir. Gerekli hesaplamalarda ana işlemcinin kaynakları kullanılır.

**Soru** · Özel RAID kartı zorunlu mu?

**Cevap** · Yazılımsal RAID için gerekmez.

### Slayt 16 · Donanımsal RAID

Diskleri özel bir denetleyici yönetir. İşletim sistemi çoğu zaman bu disk grubunu tek mantıksal disk olarak görür.

**Soru** · Yazılımsal RAID ile temel farkı ne?

**Cevap** · Disk dizisini yönetme işini özel RAID denetleyicisi üstlenir.

### Slayt 17 · RAID düzeyleri

Önce üç kelimeyi öğren. Şeritleme veriyi böler, yansıtma kopyalar, eşlik ise kayıp parçayı hesaplamak için ek bilgi saklar.

**Soru** · RAID 0, 1 ve 5’i eşleştir.

**Cevap** · 0 şeritleme, 1 yansıtma, 5 dağıtılmış eşlikli şeritleme.

### Slayt 18 · RAID 0

İki diske farklı veri parçaları aynı anda yazılabilir. Bir disk giderse dosyanın bir kısmı kaybolur ve dizi bozulur.

**Soru** · İki adet 1 TB disk ile kapasite ve hata toleransı nedir?

**Cevap** · Yaklaşık 2 TB kullanılabilir alan vardır. Hiçbir disk arızasını tolere etmez.

### Slayt 19 · RAID 1

İki diskli aynada aynı veri her iki diske yazılır. Bir disk arızalanırsa sağlam diskten okumaya devam edebilirsin.

**Soru** · İki adet 1 TB disk aynalanırsa ne kadar alan kalır?

**Cevap** · 1 TB. İkinci disk aynı veriyi saklar.

### Slayt 20 · Yansıtmanın bedeli

İki diskli aynada kapasitenin yarısını kopyaya ayırırsın. Bu sayede bir disk bozulduğunda hizmet devam edebilir.

**Soru** · İki adet 2 TB diskte RAID 0 ve 1 kapasitesi kaçtır?

**Cevap** · RAID 0 yaklaşık 4 TB, RAID 1 yaklaşık 2 TB.

### Slayt 21 · RAID 5

En az üç disk gerekir. Veri blokları ile eşlik bilgisi disklere dağıtılır. Bir disk arızalandığında eksik bloklar diğerlerinden hesaplanır.

**Soru** · RAID 5 kaç disk arızasına dayanır?

**Cevap** · Bir disk. Dizi onarılmadan ikinci bir diskin kaybı veri kaybına yol açabilir.

### Slayt 22 · RAID 5 kapasitesi

Eşit kapasiteli disklerde bir disk kadar toplam alan eşlik bilgisine gider. Bu bilgi tek bir diskte toplanmaz.

**Soru** · Dört adet 2 TB diskle RAID 5 kapasitesi nedir?

**Cevap** · (4 − 1) × 2 = 6 TB. Biçimlendirme giderleri hesaba katılmamıştır.

### Slayt 23 · RAID 5 performansı

Okuma işi disklere dağılabilir. Yazmada ise veriyle birlikte eşlik bilgisi de güncellenir. Bu yüzden okuma ve yazma maliyetleri farklıdır.

**Soru** · Yazmada hangi ek işlem vardır?

**Cevap** · Eşlik bilgisinin hesaplanması ve güncellenmesi.

### Slayt 24 · RAID seçim örneği

Bu sayfada video bağlantıları var. Senaryoyu kendin çöz. İki diskin var ve birinin bozulması hâlinde sistemin çalışması gerekiyor.

**Soru** · RAID 0, 1 ve 5 arasından hangisini seçersin?

**Cevap** · RAID 1. RAID 0 koruma sağlamaz, RAID 5 en az üç disk ister.

### Slayt 25 · Bölüm tekrarı

Kaynakça sayfasında kısa bir karşılaştırma yap. Bir tabloda her düzey için minimum disk, yöntem ve tolere edilen arıza sayısını yaz.

**Soru** · Üç düzeyin özetini söyle.

**Cevap** · RAID 0 en az 2 disk, şeritleme, 0 arıza. RAID 1 iki diskli aynada 1 arıza. RAID 5 en az 3 disk, dağıtılmış eşlik, 1 arıza.

## SY 3 · Web Sunucusu

### Slayt 1 · Web sunucusu

Tarayıcı bir adres ister. Web sunucusu isteği alır ve sayfayı ya doğrudan gönderir ya da bir uygulamanın ürettiği sonucu iletir.

**Soru** · Tarayıcı ile web sunucusu arasındaki fark ne?

**Cevap** · Tarayıcı ister ve gösterir. Web sunucusu isteği karşılar.

### Slayt 2 · Web sunucusu örnekleri

Aynı site farklı sunucu yazılımlarıyla yayınlanabilir. Derste üç isim öne çıkıyor.

**Soru** · Üç web sunucusu yazılımı say.

**Cevap** · Microsoft IIS, Apache HTTP Server ve Nginx.

### Slayt 3 · IIS ne işe yarar?

IIS, Microsoft’un web siteleri ve web uygulamalarını yayınlamak için sunduğu sunucu yazılımıdır. Windows Server üzerinde rol olarak eklenebilir.

**Soru** · IIS açılımı nedir?

**Cevap** · Internet Information Services.

### Slayt 4 · IIS sürümleri

Tablo Windows sürümleri ile birlikte gelen IIS sürümlerini eşleştiriyor. Satırı soldan sağa oku.

**Soru** · Tabloda IIS 5.0 hangi sistemle eşleşiyor?

**Cevap** · Windows 2000.

### Slayt 5 · IIS kurulumunun mantığı

Önce sunucuya web rolü kazandırılır. Ardından gerekli bileşenler seçilir ve tarayıcıdan sınanır.

**Soru** · IIS kurulumunu üç adımda özetle.

**Cevap** · Rolü seç, bileşenleri kur, localhost ile kontrol et.

### Slayt 6 · Server Manager

Add Roles and Features seçeneği sunucunun yapabildiği işleri genişletir. IIS kurulumu da bu sihirbazdan başlar.

**Soru** · Kuruluma nereden girilir?

**Cevap** · Server Manager içinden Add Roles and Features.

### Slayt 7 · Kurulum öncesi kontrol

Başlangıç ekranı adıma geçmeden önce sunucu yapılandırmasını gözden geçirmeni ister. Henüz herhangi bir rol yüklenmedi.

**Soru** · Bu ekranda Next ne yapar?

**Cevap** · Kurulum türü seçimine ilerler.

### Slayt 8 · Kurulum türü

Web sunucusu eklemek için Role-based or feature-based installation seçilir. Bu seçenek rol ve özellik kurmayı sağlar.

**Soru** · IIS için hangi kurulum türü seçilir?

**Cevap** · Rol veya özellik tabanlı kurulum.

### Slayt 9 · Hedef sunucu

Aynı yönetim ekranından farklı sunucular yönetilebilir. Listede seçtiğin bilgisayar IIS’in kurulacağı hedeftir.

**Soru** · Yanlış sunucuyu seçersen ne olur?

**Cevap** · Kurulum tamamlanırsa rol farklı bir makineye eklenir.

### Slayt 10 · Web Server rolü

Listede Web Server (IIS) işaretlenir. Sunucunun tarayıcılardan gelen web isteklerini karşılamasını sağlayan ana rol budur.

**Soru** · Rolün listedeki adı nedir?

**Cevap** · Web Server (IIS).

### Slayt 11 · Roller ve özellikler

Rol sunucunun temel görevini, özellik ise ek işlevi belirtir. Bu ekranda gerekli ek bileşenler seçilebilir.

**Soru** · IIS rol mü, özellik mi?

**Cevap** · Windows Server’da bir sunucu rolüdür.

### Slayt 12 · Rol hizmetleri

Aynı web sunucusu farklı işlevler sunabilir. Örneğin sabit bir HTML sayfası sunmak ile dinamik bir uygulama çalıştırmak farklı bileşenler gerektirebilir.

**Soru** · Rol hizmetleri neyi belirler?

**Cevap** · IIS’in hangi alt işlevlerinin kurulacağını.

### Slayt 13 · Uygulama geliştirme

Application Development bölümünde uygulamanın ihtiyaç duyacağı çalışma bileşenleri bulunur. Seçim sitenin kullandığı teknolojiye bağlıdır.

**Soru** · Her web sitesi aynı bileşenleri ister mi?

**Cevap** · Hayır. Örneğin ASP.NET uygulaması ilgili çalışma desteğini ister.

### Slayt 14 · Kurulum özeti

Onay ekranında hedefi ve seçilen bileşenleri son kez görürsün. Install düğmesi gerçek yüklemeyi başlatır.

**Soru** · Kurulum başlamadan neyi kontrol edersin?

**Cevap** · Hedef sunucuyu ve seçilen rol hizmetlerini.

### Slayt 15 · Kurulum ilerlemesi

İlerleme çubuğu yükleme durumunu gösterir. Başarı iletisi bileşenlerin kurulduğunu söyler. Hizmetin yanıtı ayrıca sınanır.

**Soru** · Yükleme bitince sırada ne var?

**Cevap** · Yerel tarayıcıdan web sunucusuna istek göndermek.

### Slayt 16 · localhost ne demek?

localhost her zaman isteği yapan bilgisayarın kendisini ifade eder. Bu nedenle denemeyi web sunucusunun üzerinde yaparsın.

**Soru** · Kendi dizüstünde localhost açarsan nereye gidersin?

**Cevap** · Kendi dizüstüne. Uzak sunucuya ulaşmak için onun adresi gerekir.

### Slayt 17 · IIS karşılama sayfası

Varsayılan ekranın görünmesi yerel web isteğinin IIS tarafından karşılandığını gösterir. Dışarıdaki bir cihazın erişimi ayrıca değerlendirilir.

**Soru** · Bu görüntü internetten erişimi kanıtlar mı?

**Cevap** · Hayır. Yalnızca denenen yerel isteğin başarılı olduğunu gösterir.

### Slayt 18 · IIS kök dizini

Varsayılan web sitesinin dosyaları wwwroot içinde bulunur. Tarayıcıdaki adres ile diskteki klasör farklı gösterimlerdir.

**Soru** · Varsayılan IIS yayın dizini hangisidir?

**Cevap** · C:/inetpub/wwwroot.

### Slayt 19 · Site dosyaları

Gezgin penceresinde web içeriğinin fiziksel konumu görülür. Örneğin kök dizine ders.html yerleştirirsen tarayıcı bu adı isteyebilir.

**Soru** · Örnek dosyanın yerel adresi ne olur?

**Cevap** · http://localhost/ders.html

### Slayt 20 · IIS yönetimini açmak

Server Manager içindeki Tools menüsü kurulu yönetim araçlarına ulaşmayı sağlar. Site ayarları için IIS Manager seçilir.

**Soru** · Site yapılandırması hangi araçla yapılır?

**Cevap** · Internet Information Services (IIS) Manager.

### Slayt 21 · IIS Manager

Sol ağaçtan sunucu veya site seçilir. Orta alandaki simgeler seçilen düzeyin ayarlarını gösterir. Aynı ayar farklı kapsamları etkileyebilir.

**Soru** · Tek bir siteyi düzenlemek için önce ne seçilir?

**Cevap** · Sol taraftaki Sites altında ilgili site.

### Slayt 22 · Apache HTTP Server

Apache açık kaynaklı bir web sunucusudur. Windows ve Linux gibi farklı ortamlarda tarayıcı isteklerini karşılayabilir.

**Soru** · Apache ile IIS’in ortak görevi nedir?

**Cevap** · Web içeriğini istemcilere sunmak.

### Slayt 23 · Nginx

Nginx web sayfası sunabilir veya gelen isteği arkadaki uygulama sunucusuna iletebilir. İkinci kullanım ters vekil olarak adlandırılır.

**Soru** · Ters vekil ne yapar?

**Cevap** · İstemcinin isteğini alıp uygun arka uç sunucusuna iletir ve yanıtı geri döndürür.

### Slayt 24 · Windows üzerinde Apache

Bu örnekte Apache ayrı bir yazılım olarak hazırlanır. Kuruluş, hizmeti başlatma ve tarayıcıdan sınama üç ayrı adımdır.

**Soru** · IIS ve Apache aynı adres ve portu aynı anda dinleyebilir mi?

**Cevap** · Normal yapılandırmada çakışma olur. Farklı port veya adres gerekir.

### Slayt 25 · Apache hizmeti

Slayttaki örnekte gerekli çalışma kitaplığı hazırlanır. httpd.exe -k install hizmeti kaydeder. services.msc üzerinden başlatılır ve localhost ile kontrol edilir.

**Soru** · Hizmeti kaydetmek ile başlatmak aynı mı?

**Cevap** · Hayır. Kaydetme Windows’a hizmeti tanıtır, başlatma çalıştırır.

### Slayt 26 · Apache belge kökü

Örnek kurulumda tarayıcıya sunulan dosyalar htdocs içindedir. Ayar dosyaları ise conf altında bulunur.

**Soru** · Apache24 örneğinin yayın klasörü nedir?

**Cevap** · C:/Apache24/htdocs.

### Slayt 27 · PHP ne işe yarar?

Web sunucusu bir PHP sayfası istendiğinde kodu PHP yorumlayıcısına işletebilir. Tarayıcıya oluşan sonuç gönderilir.

**Soru** · PHP kodu nerede çalışır?

**Cevap** · Bu örnekte sunucu tarafında.

### Slayt 28 · PHP sürüm uyumu

Slayt eski PHP sürümlerini örnekliyor. Ana fikir, Apache ile yüklenen PHP modülünün sürüm ve mimari bakımından uyumlu olmasıdır.

**Soru** · Uyumsuz modül neye yol açabilir?

**Cevap** · Apache modülü yükleyemeyebilir ve PHP dosyaları işlenmeyebilir.

### Slayt 29 · Apache ile PHP bağlantısı

httpd.conf içindeki modül ve dosya türü ayarları Apache’ye PHP isteklerini nasıl işleyeceğini bildirir. Örnek satırlar PHP sürümüne göre değişir.

**Soru** · Apache yapılandırma dosyasının adı ne?

**Cevap** · httpd.conf.

### Slayt 30 · PHP test sayfası

phpinfo() çalışan PHP ortamının sürüm ve ayarlarını gösterir. Örnekte bu çıktı PHP’nin sunucuda işlendiğini doğrular.

**Soru** · Tarayıcıda PHP bilgi tablosu görünmesi ne demek?

**Cevap** · Web sunucusu PHP kodunu yorumlatıp sonucu gönderebilmiştir.

### Slayt 31 · MySQL ve phpMyAdmin

MySQL verileri saklar ve sorguları işler. phpMyAdmin ise tarayıcıdan bu veritabanını yönetmeye yarar.

**Soru** · Hangisi veritabanı yönetim sistemidir?

**Cevap** · MySQL. phpMyAdmin web tabanlı yönetim arayüzüdür.

### Slayt 32 · Bileşenleri bağlama

Veritabanı hizmeti ile web arayüzü ayrı bileşenlerdir. phpMyAdmin sayfası açılabilir ama MySQL kapalıysa veritabanı bağlantısı kurulamaz.

**Soru** · Arayüzün açılması MySQL’in çalıştığını kanıtlar mı?

**Cevap** · Hayır. Veritabanı bağlantısının da başarılı olması gerekir.

### Slayt 33 · phpMyAdmin denemesi

Tarayıcıda yönetim sayfasının görünmesi, uygulamanın web üzerinden sunulduğunu gösterir. Sonraki adım veritabanına bağlanmaktır.

**Soru** · phpMyAdmin hangi amaçla açılır?

**Cevap** · Veritabanları ve tabloları web arayüzünden yönetmek için.

### Slayt 34 · Varsayılan belge

Bir klasör adresi istendiğinde dosya adı verilmemiş olabilir. Web sunucusu bu durumda tanımlı başlangıç belgelerini sırayla arar.

**Soru** · IIS’te bu ayar hangi adla bulunur?

**Cevap** · Default Document, yani varsayılan belge.

### Slayt 35 · DirectoryIndex sırası

DirectoryIndex index.php index.html satırı Apache’nin önce index.php, onu bulamazsa index.html aramasını sağlar.

**Soru** · İki dosya da varsa hangisi açılır?

**Cevap** · Verilen sıraya göre index.php.

### Slayt 36 · XAMPP paketi

XAMPP yerel geliştirme için web sunucusu, veritabanı ve PHP gibi bileşenleri birlikte sunar. Her bileşenin ayrı bir görevi vardır.

**Soru** · XAMPP’nin kolaylığı nedir?

**Cevap** · Gerekli yazılımları tek paket ve kontrol paneli altında toplar.

### Slayt 37 · XAMPP kurulumu

İlk ekran sihirbazı başlatır. Kurulumun başlaması henüz Apache’nin istek kabul ettiği anlamına gelmez.

**Soru** · Web sayfası sunmak için hangi servis çalışmalı?

**Cevap** · Bu pakette Apache.

### Slayt 38 · Bileşen seçimi

Listede ihtiyacın olan yazılımları seçersin. Örneğin PHP ile veritabanı kullanan bir proje hem web hem veritabanı bileşeni ister.

**Soru** · Yalnızca sabit HTML için veritabanı şart mı?

**Cevap** · Hayır. Web sunucusu tek başına dosyayı sunabilir.

### Slayt 39 · Kurulumun bitişi

Finish sihirbazı kapatır. Kontrol paneli açılarak hangi servislerin çalıştığı görülebilir.

**Soru** · Bir bileşen kurulu ama durmuş olabilir mi?

**Cevap** · Evet. Kurulu olması ile çalışıyor olması farklı durumlardır.

### Slayt 40 · XAMPP kontrol paneli

Satırlar ayrı hizmetleri temsil eder. Start ilgili hizmeti çalıştırır. Çalışan hizmet için Stop seçeneği görünür.

**Soru** · PHP sayfası açılıyor ama veritabanı bağlantısı yoksa hangi satıra bakarsın?

**Cevap** · Önce MySQL satırının çalışma durumuna.

### Slayt 41 · Dosya yolu ve URL

C:/xampp/htdocs klasörünü sitenin başlangıcı gibi düşün. Tarayıcı adresinde htdocs sonrasındaki yolu kullanırsın.

**Soru** · htdocs içindeki dosya.php nasıl açılır?

**Cevap** · http://localhost/dosya.php adresiyle. Yönetim arayüzü için /phpmyadmin/ kullanılır.

### Slayt 42 · Web bölümü tekrarı

Bu sayfa kaynakçadır. Üç dizini birbirinden ayırmak için her dizini ilgili web sunucusunun adıyla birlikte söyle.

**Soru** · IIS, Apache24 ve XAMPP yayın dizinleri nedir?

**Cevap** · Sırasıyla C:/inetpub/wwwroot, C:/Apache24/htdocs ve C:/xampp/htdocs.

## SY 5 · DNS

### Slayt 1 · DNS nedir?

Alan adlarını hatırlamak sayısal adresleri hatırlamaktan kolaydır. DNS, bir adla ilgili kayıtları bulur. Web erişiminde genellikle IP adresi aranır.

**Soru** · DNS açılımı nedir?

**Cevap** · Domain Name System, Alan Adı Sistemi.

### Slayt 2 · İnternetin gelişimi

ARPANET gibi erken ağlarda sınırlı sayıda bilgisayar vardı. Ağ büyüdükçe bilgisayarları adlarıyla bulma ihtiyacı arttı.

**Soru** · Ağ büyüdükçe hangi bilgi zor yönetilir?

**Cevap** · Her bilgisayarın adıyla adresi arasındaki eşleştirme.

### Slayt 3 · Tek dosyadan DNS’e

Eskiden ad ve adresler ortak bir HOSTS.TXT dosyasında tutulabiliyordu. Her değişikliğin bütün makinelere dağıtılması zamanla zorlaştı.

**Soru** · Tek dosyanın iki sorunu nedir?

**Cevap** · Sürekli güncelleme ihtiyacı ve farklı makinelerde eski kopyaların kalması.

### Slayt 4 · Ad alanı

DNS adları bölümlere ayırır. Her kurum kendi bölümünü yönetebilir. Böylece iki farklı üniversite kendi alanında www adını kullanabilir.

**Soru** · www.a.edu.tr ile www.b.edu.tr aynı ad mı?

**Cevap** · Hayır. Tam alan adları farklıdır.

### Slayt 5 · Bir site nasıl bulunur?

Tarayıcı önce alan adının adresini öğrenir, ardından web sunucusuna bağlanır. Sayfanın içeriğini web sunucusu gönderir.

**Soru** · DNS sayfanın içeriğini mi gönderir?

**Cevap** · DNS adres bilgisini verir. Sayfayı web sunucusu sunar.

### Slayt 6 · Dağıtık veritabanı

Her sunucu bütün internet kayıtlarını tutmaz. DNS’te yetki alt bölgelere dağıtılır ve sunucular gerektiğinde diğerlerine yönlendirir.

**Soru** · DNS neden dağıtık kabul edilir?

**Cevap** · Kayıtlar ve yönetim sorumluluğu birçok sunucuya bölünmüştür.

### Slayt 7 · DNS ağacı

Şemayı kökten dallara doğru oku. Alan adını yazarken bunun tersine en özel bölüm solda, en genel bölüm sağda yer alır.

**Soru** · www.ornek.com içinde üst düzey alan hangisi?

**Cevap** · .com. En sağda ayrıca gösterilmeyen kök nokta vardır.

### Slayt 8 · Üst düzey alanlar

TLD, kökün hemen altındaki düzeydir. .com ve .org genel örneklerdir. .tr ülke kodlu bir üst düzey alandır.

**Soru** · edu.tr içinde TLD hangisidir?

**Cevap** · .tr. edu onun altındaki etikettir.

### Slayt 9 · BIND nedir?

DNS bir adlandırma sistemidir. BIND bu sistemde ad sunucusu olarak çalışabilen yazılımlardan biridir.

**Soru** · BIND açılımı nedir?

**Cevap** · Berkeley Internet Name Domain.

### Slayt 10 · Alan adını parçala

sabis.sakarya.edu.tr adını sağdan sola oku. tr ülke, edu eğitim alanı, sakarya kurum, sabis ise kurum altındaki addır. Slayttaki idari bilgiler tarihîdir.

**Soru** · En özel etiket hangisidir?

**Cevap** · sabis.

### Slayt 11 · Yetki devri

Üst bölge, alt alanın kayıtlarını yönetme sorumluluğunu başka ad sunucularına verebilir. Üst bölgedeki NS kayıtları bu sunucuları gösterir.

**Soru** · Zone delegation ne demektir?

**Cevap** · Bir alt alanın DNS yönetiminin ilgili yetkili sunuculara devredilmesi.

### Slayt 12 · Zone örnekleri

Zone, aynı yetki altında yönetilen kayıtlar bölümüdür. Alt alan ayrı yönetime verilirse üst bölgenin içeriğinden ayrılır.

**Soru** · Her alt alan ayrı zone olmak zorunda mı?

**Cevap** · Hayır. Ayrı bir yetki devri yoksa aynı zone içinde kalabilir.

### Slayt 13 · İteratif çözümleme

Birine yol sorduğunu düşün. Tam adresi bilmiyorsa seni daha iyi bilen birine yönlendirir. Sonraki soruyu yine sen sorarsın.

**Soru** · İteratif sorguda yanıt ne olabilir?

**Cevap** · Doğrudan cevap veya başka bir ad sunucusuna yönlendirme.

### Slayt 14 · İteratif sorgu sırası

Önbellek boşsa çözümleyici kökten başlayabilir. Kök ilgili TLD’yi, TLD de alanın yetkili sunucusunu gösterir.

**Soru** · ornek.com için tipik sıra nedir?

**Cevap** · Kök, .com ad sunucusu, ornek.com yetkili ad sunucusu.

### Slayt 15 · Rekürsif çözümleme

Bilgisayarın çözümleyiciden nihai sonucu ister. Çözümleyici gerekiyorsa diğer sunuculara kendisi sorup sonucu veya hatayı döndürür.

**Soru** · Takip işini kim üstlenir?

**Cevap** · Rekürsif çözümleyici.

### Slayt 16 · İki yöntemin iş yükü

İteratif yöntemde yönlendirmeleri sorguyu yapan takip eder. Rekürsif yöntemde bu işi hizmeti veren çözümleyici üstlenir. Önbellek süreyi etkiler.

**Soru** · Hangisi her zaman daha hızlıdır?

**Cevap** · Tek bir cevap yoktur. Önbellek ve gereken sorgu sayısı önemlidir.

### Slayt 17 · İki yöntem birlikte

Bilgisayarın yerel DNS’e rekürsif istek gönderebilir. Aynı DNS sunucusu dışarıda iteratif sorgularla cevabı bulabilir.

**Soru** · Bir çözümlemede ikisi de kullanılabilir mi?

**Cevap** · Evet. İstemci sonucu ister, çözümleyici yönlendirmeleri izler.

### Slayt 18 · Kök ad sunucuları

A’dan M’ye 13 mantıksal sunucu kimliği vardır. Her kimliğe farklı konumlardaki birçok fiziksel sunucu hizmet verebilir.

**Soru** · 13 sayısı fiziksel makine sayısı mı?

**Cevap** · Hayır. Kök ad sunucusu kimliklerinin sayısıdır.

### Slayt 19 · Alan adı kayıt rolleri

Registry kayıt veritabanını işletir. Registrar kayıt işlemini yapar. Registrant alan adını kaydettiren kişi veya kurumdur.

**Soru** · Alan adını kendi adına alan öğrenci hangisidir?

**Cevap** · Registrant.

### Slayt 20 · Kayıt süreci

Bir alan adı satın aldığını düşün. Sen registrant, başvurduğun firma registrar, üst düzey kaydı yöneten kuruluş registry rolündedir.

**Soru** · Kayıt firması ile veritabanı işletmecisini ayır.

**Cevap** · Registrar başvuruyu işler, registry ana kayıt sistemini yürütür.

### Slayt 21 · Çözümlemeyi canlandır

Bu slayt bir video bağlantısı içeriyor. Videoyu açmadan süreci çiz. Bilgisayarından çözümleyiciye bir ok, oradan kök, TLD ve yetkili sunucuya ayrı oklar çiz.

**Soru** · Önbellekte geçerli yanıt varsa ne olur?

**Cevap** · Çözümleyici dış sorguları tekrarlamadan cevap verebilir.

### Slayt 22 · Ad sunucusu türleri

Yetkili sunucu kendi bölgesinin kayıtlarını sunar. Birincil sunucuda kayıt düzenlenir, ikincil sunucu kopyasını tutar. Önbellek sunucusu öğrendiği yanıtı geçici saklar.

**Soru** · İkincil sunucu da yetkili olabilir mi?

**Cevap** · Evet. Yetkili bölgenin kopyasını sunar. Önbellekle arasındaki temel fark budur.

### Slayt 23 · A kaydı

Bir adın IPv4 adresini verir. Örneğin web.ornek.test için 192.0.2.8 cevabı bir A kaydından gelebilir.

**Soru** · Alan adı → IPv4 hangi kayıt?

**Cevap** · A kaydı.

### Slayt 24 · CNAME kaydı

Bir adı başka bir ada takma ad olarak bağlar. Örneğin www.ornek.test, web.ornek.test adına işaret edebilir.

**Soru** · CNAME hedefi IP adresi midir?

**Cevap** · Hedef başka bir alan adıdır. Adres için A veya AAAA kaydına bakılır.

### Slayt 25 · NS kaydı

Belirli bir DNS bölgesinin yanıtlarından hangi ad sunucularının sorumlu olduğunu belirtir.

**Soru** · Yetkili ad sunucusunu hangi kayıt gösterir?

**Cevap** · NS, Name Server.

### Slayt 26 · MX kaydı

Bir alan adına e-posta gönderilirken postayı kabul edecek sunucu adı MX kaydından öğrenilir.

**Soru** · Posta sunucusu için hangi kayıt gerekir?

**Cevap** · MX, Mail Exchange.

### Slayt 27 · MX önceliği ve TTL

Örnekte 1, 5 ve 10 öncelikleri var. En küçük sayı önce denenir. TTL, yanıtın önbellekte ne kadar tutulabileceğini saniye olarak belirtir.

**Soru** · Öncelik 1 mi 10 mu önce gelir? 3600 saniye ne kadar?

**Cevap** · 1 önce gelir. 3600 saniye 1 saattir.

### Slayt 28 · PTR kaydı

Ters çözümlemede başlangıç noktası IP adresidir. Bu adresle ilişkili ad aranır. A kaydındaki yönün tersini düşün.

**Soru** · IP adresinden ada hangi kayıtla gidilir?

**Cevap** · PTR.

### Slayt 29 · AAAA kaydı

A ve AAAA adın adresini verir. AAAA, 128 bitlik IPv6 adresleri için kullanılır. Örnek adres 2001:db8::1 olabilir.

**Soru** · A ile AAAA farkı nedir?

**Cevap** · A IPv4, AAAA IPv6 adresi tutar.

### Slayt 30 · TXT kaydı

Alan adına metin bilgisi ekler. Örneğin bir hizmet alan adı sahipliğini doğrulamak için verdiği metni DNS’e eklemeni isteyebilir.

**Soru** · Metin tabanlı doğrulama bilgisi hangi kayda yazılır?

**Cevap** · TXT.

### Slayt 31 · DNS tekrar turu

Bu sayfa referans listesidir. Kayıtları tekrar ederken önce sorunun ne aradığını belirle. Adres, takma ad, yetki ve posta farklı cevaplardır.

**Soru** · Yedi DNS kaydını görevleriyle say.

**Cevap** · A IPv4, AAAA IPv6, CNAME takma ad, NS yetkili sunucu, MX posta, PTR ters çözümleme, TXT metin.

## SY 6 · DHCP

### Slayt 1 · DHCP nedir?

Kablosuz ağa bağlandığında çoğu zaman elle IP yazmazsın. DHCP uygun ağ ayarlarını cihazına otomatik verir.

**Soru** · DHCP açılımı nedir?

**Cevap** · Dynamic Host Configuration Protocol.

### Slayt 2 · Otomatik yapılandırma

Sunucu, tanımlanmış bir havuzdan istemciye adres kiralar. Alt ağ maskesi, ağ geçidi ve DNS adresini de bildirebilir.

**Soru** · IP dışında üç ayar söyle.

**Cevap** · Alt ağ maskesi, varsayılan ağ geçidi ve DNS sunucusu.

### Slayt 3 · Adres çakışması

Aynı ağdaki iki cihaz aynı IP’yi kullanırsa iletişim sorunu çıkabilir. Merkezi dağıtım hangi adresin kimde olduğunu izlemeyi kolaylaştırır.

**Soru** · Elle IP vermenin bir riski nedir?

**Cevap** · Aynı IP’nin yanlışlıkla birden fazla cihaza atanması.

### Slayt 4 · Otomatik IP seçimi

İstemci otomatik yapılandırmaya ayarlıysa ağda DHCP hizmeti arar. Adres, belirli bir kullanım süresi için verilir.

**Soru** · Dinamik IP her açılışta mutlaka değişir mi?

**Cevap** · Hayır. Önceki adres tekrar kiralanabilir.

### Slayt 5 · IP adresi neden değişir?

Başka bir ağa geçersen yeni ağın adres aralığından IP alırsın. Ağ kartının değişmesi de cihazın farklı bir istemci gibi tanınmasına yol açabilir.

**Soru** · Evden kampüse geçtiğinde IP neden değişebilir?

**Cevap** · İki ağın adres havuzları farklıdır.

### Slayt 6 · DHCP avantajları

Bir laboratuvardaki 50 bilgisayarın ayarlarını tek tek değiştirmek yerine sunucu üzerinden dağıtabilirsin.

**Soru** · Üç avantajını yaz.

**Cevap** · Merkezi yönetim, daha az adres çakışması ve daha az elle yapılandırma.

### Slayt 7 · Kapsam ve dışlama

Scope bir alt ağın dağıtım ayarlarıdır. SuperScope aynı fiziksel ağdaki birden çok kapsamı gruplar. Exclusion kapsamdan dağıtılmayacak adresleri ayırır.

**Soru** · Bir adresin otomatik dağıtılmasını nasıl engellersin?

**Cevap** · Adresi dışlama aralığına eklersin.

### Slayt 8 · Kira ve rezervasyon

Range dağıtım aralığı, lease kullanım süresidir. Reservation belirli istemciye aynı IP’yi ayırır. Options ek ayarları taşır. Relay farklı ağdaki sunucuya istek iletir.

**Soru** · Yazıcı hep aynı IP’yi alsın istiyorsan ne kullanırsın?

**Cevap** · Reservation. Slayttaki örnekte yazıcının MAC adresi bir IP ile eşleştirilir.

### Slayt 9 · Ek ağ ayarları

DHCP, istemciye hangi DNS sunucusunu kullanacağını söyleyebilir. Alan adını çözme işini daha sonra DNS yapar.

**Soru** · DHCP ile DNS’in görevlerini ayır.

**Cevap** · DHCP ağ yapılandırması dağıtır. DNS adlara karşılık gelen kayıtları bulur.

### Slayt 10 · DORA sırası

Yeni bir cihaz adres alırken dört mesajı sırayla düşün. Arama, teklif, seçim ve onay. İstemci ile sunucu sırayla konuşur.

**Soru** · Dört mesajı sırasıyla yaz.

**Cevap** · Discover, Offer, Request, ACK.

### Slayt 11 · Discover

İstemci henüz DHCP sunucusunu bilmediği için yerel ağa yayın yapar. “Bana adres verecek bir sunucu var mı?” diye sorar.

**Soru** · İlk mesajı kim gönderir?

**Cevap** · İstemci DHCP Discover gönderir.

### Slayt 12 · Offer

Sunucu uygun bir IP ve kira süresi önerir. Ağda birden fazla DHCP sunucusu varsa istemci birden çok teklif alabilir.

**Soru** · Teklif son onay mı?

**Cevap** · Hayır. İstemci önce teklifi seçmelidir.

### Slayt 13 · Request ve ACK

İstemci seçtiği adresi Request ile ister. Sunucu adresin kullanımını ACK ile onaylar. Böylece teklif ile kesin onayı ayırırsın.

**Soru** · Request ve ACK mesajlarını kim yollar?

**Cevap** · Request istemciden, ACK sunucudan gider.

### Slayt 14 · DORA örneği

İki sunucunun .20 ve .30 adreslerini önerdiğini düşün. İstemci .20’yi seçtiğini bildirir. İlgili sunucu onaylayınca adres kullanılır.

**Soru** · Seçim hangi mesajla duyurulur?

**Cevap** · DHCP Request.

### Slayt 15 · DHCP’ye ulaşılamazsa

Otomatik yapılandırılan Windows istemcisi uygun bir kira alamazsa kendine 169.254.x.x aralığından yerel bağlantı adresi verebilir. Bu mekanizmaya APIPA denir.

**Soru** · 169.254 ile başlayan adres ne düşündürür?

**Cevap** · İstemci geçerli bir DHCP yanıtı alamamış olabilir. Bu adres normal yönlendirilmiş ağ erişimi sağlamaz.

### Slayt 16 · Kurulum öncesi

Dağıtım hizmetini veren sunucunun adresi sabit tutulur. İstemcilerin dinamik adres almasıyla sunucunun sabit adres kullanması çelişmez.

**Soru** · Hangi makine için sabit IP hazırlanıyor?

**Cevap** · DHCP sunucusu.

### Slayt 17 · DHCP rolü

Server Manager içinden rol ekleme sihirbazını açıp DHCP Server seçersin. Bu seçim hizmetin kurulmasını hazırlar.

**Soru** · DHCP hangi bölümden eklenir?

**Cevap** · Add Roles and Features içindeki sunucu rolleri bölümünden.

### Slayt 18 · Kurulumu başlatma

Install seçilen rolün dosyalarını kurar. Henüz istemcilere hangi aralıktan adres verileceğini tanımlamadın.

**Soru** · Kurulum biter bitmez IP havuzu hazır mı?

**Cevap** · Hayır. Uygun bir kapsam yapılandırılmalıdır.

### Slayt 19 · Kurulum sonrası

Rol eklendikten sonra sihirbazdaki tamamlama adımları uygulanır. Etki alanı ortamında DHCP sunucusunun yetkilendirilmesi gerekebilir.

**Soru** · Rol kurulumu ile yetkilendirme farkı nedir?

**Cevap** · Kurulum hizmeti ekler. Yetkilendirme etki alanında hizmet vermesine izin verir.

### Slayt 20 · Yeni kapsam

Yönetim konsolunda IPv4 altında New Scope seçimiyle dağıtım alanı oluşturmaya başlanır.

**Soru** · Konsola nereden ulaşılır?

**Cevap** · Server Manager içinden Tools ve ardından DHCP.

### Slayt 21 · Kapsamı adlandırma

Laboratuvar veya Muhasebe gibi adlar yöneticinin kapsamları ayırmasına yardım eder. İsmi yazmak IP sınırlarını belirlemez.

**Soru** · Kapsam adı adres aralığını değiştirir mi?

**Cevap** · Hayır. Aralık sonraki adımda belirlenir.

### Slayt 22 · Başlangıç ve bitiş

Bu ekranda ilk ve son adresle birlikte alt ağ maskesi tanımlanır. Başlangıç ve bitiş adresleri de aralığa dahildir.

**Soru** · .10 ile .19 arasında kaç adres var?

**Cevap** · 19 − 10 + 1 = 10 adres.

### Slayt 23 · Adres sayısını hesapla

Slaytta son oktet 200’den 250’ye gidiyor. İki uç da dahil olduğu için farkı aldıktan sonra bir eklersin.

**Soru** · Dışlama öncesi havuzda kaç adres var?

**Cevap** · 250 − 200 + 1 = 51 adres.

### Slayt 24 · Dışlama aralığı

Örneğin elle adres verdiğin bir sunucunun IP’sini havuzdan çıkarırsın. DHCP o adresi başka istemciye teklif etmez.

**Soru** · Dışlama ile rezervasyon farkı ne?

**Cevap** · Dışlama otomatik dağıtımı engeller. Rezervasyon belirli istemciye adres ayırır.

### Slayt 25 · Kira süresi

Kira, istemcinin adresi ne kadar süre kullanabileceğini belirler. Cihaz süresi dolmadan kirayı yenileyebilir.

**Soru** · Slaytlardaki varsayılan kira süresi nedir?

**Cevap** · Bu Windows DHCP örneğinde 8 gün. Süre değiştirilebilir.

### Slayt 26 · Ek seçenekleri yapılandırma

Sihirbaz ağ geçidi ve DNS gibi seçenekleri şimdi mi daha sonra mı gireceğini sorar. Bunlar dağıtılan IP’yi tamamlar.

**Soru** · Hangi iki ayar özellikle önemlidir?

**Cevap** · Varsayılan ağ geçidi ile DNS sunucusu adresi.

### Slayt 27 · Router seçeneği

Bilgisayar kendi alt ağı dışındaki hedeflere paket göndermek için genellikle yönlendiricinin yerel IP’sini kullanır.

**Soru** · Varsayılan ağ geçidi ne işe yarar?

**Cevap** · Diğer ağlara giden trafiği yönlendiriciye iletmeyi sağlar.

### Slayt 28 · DNS sunucusu seçeneği

Bu alana istemcilerin ad çözümlemede kullanacağı sunucunun IP adresi girilir. İstemcilere dağıtılan kendi IP’leri farklıdır.

**Soru** · IP ile erişim var ama ad ile yoksa hangi ayar kontrol edilir?

**Cevap** · DNS sunucusu ayarı.

### Slayt 29 · WINS seçeneği

WINS eski Windows ağlarında NetBIOS adlarının çözümünde kullanılırdı. Böyle bir altyapı yoksa bu alan boş bırakılabilir.

**Soru** · WINS her ağda şart mı?

**Cevap** · Hayır. Yalnızca bu eski hizmeti kullanan ortamlar için gereklidir.

### Slayt 30 · Kapsamı etkinleştirme

Aralığı tanımlamak hazırlık adımıdır. Activate ile kapsam hizmete açılır. Pasif kapsamdan yeni adres dağıtımı yapılmaz.

**Soru** · Kapsam hazır ama pasifse ne yapılır?

**Cevap** · Activate ile etkinleştirilir.

### Slayt 31 · Scope Options

Bir laboratuvarın DNS veya ağ geçidi ayarlarını yalnızca o kapsamdaki istemcilere dağıtmak için kullanılır.

**Soru** · Ağ geçidini hangi bölümden değiştirirsin?

**Cevap** · İlgili kapsamın Scope Options bölümünden.

### Slayt 32 · Address Pool

Bu görünüm hangi adreslerin havuzda olduğunu ve hangi aralıkların dışlandığını anlamaya yarar. Aktif kiralar ayrı ekrandadır.

**Soru** · Dağıtıma ayrılmış aralık hangi bölümde?

**Cevap** · Address Pool.

### Slayt 33 · Address Leases

Kira listesi hangi istemcinin hangi IP’yi aldığını gösterir. Havuzda uygun olan her adresin kiralanmış olması gerekmez.

**Soru** · Şu anda adres verilen cihazları nerede görürsün?

**Cevap** · Address Leases.

### Slayt 34 · Reservations

Yazıcının adresi değişirse onu kullanan bilgisayarların ayarları bozulabilir. MAC adresiyle yapılan rezervasyon her istekte aynı IP’nin verilmesini sağlar.

**Soru** · Belirli cihaza sabit DHCP adresi hangi bölümden verilir?

**Cevap** · Reservations.

### Slayt 35 · Kapsam ve sunucu seçenekleri

Server Options genel ayar sağlar. Scope Options belirli kapsam içindir. Aynı seçenek iki düzeyde tanımlıysa kapsamın kendi değeri önceliklidir.

**Soru** · Yalnız laboratuvarın DNS’i farklı olacaksa ne seçilir?

**Cevap** · Laboratuvar kapsamındaki Scope Options.

### Slayt 36 · Dışlama hesabı

200–250 arasında 51 adres vardı. 220–230 arasındaki 11 adresi iki uç dahil çıkar. Başka kısıtlama olmadığını varsay.

**Soru** · Dağıtıma kaç adres kalır?

**Cevap** · 51 − 11 = 40 adres. Kalan aralıklar 200–219 ve 231–250.

### Slayt 37 · İstemcide sonucu gör

ipconfig ile alınan IPv4 adresini ve ağ geçidini görürsün. ipconfig /all daha ayrıntılı DHCP ve DNS bilgisi verir.

**Soru** · Dağıtılan adresi hangi komutla kontrol edersin?

**Cevap** · ipconfig. Sonucu kapsam ve dışlama aralığıyla karşılaştırırsın.

## SY 7 · VPN

### Slayt 1 · Sanal özel ağ

Evden üniversitenin yalnız kampüste erişilen bir hizmetine bağlanmak istediğini düşün. VPN, mevcut ağın üzerinden özel bir bağlantı kurmanı sağlar.

**Soru** · VPN açılımını yaz.

**Cevap** · Virtual Private Network, Sanal Özel Ağ.

### Slayt 2 · Geleneksel bağlantı

İki ofisi birbirine bağlamak için onlara ayrılmış özel bir hat kullanılabilir. VPN yaklaşımında aynı amaç için ortak internet altyapısı üzerinden mantıksal bağlantı kurulabilir.

**Soru** · VPN maliyeti neden azaltabilir?

**Cevap** · İki nokta için ayrıca özel hat kiralama ihtiyacını azaltabilir.

### Slayt 3 · VPN örneğini çiz

Bu sayfada video bağlantısı var. Konuyu hatırlamak için solda ev bilgisayarı, ortada internet, sağda kurumun VPN sunucusunu çiz.

**Soru** · Bu örnekte tünelin iki ucu neresi?

**Cevap** · Çalışanın VPN istemcisi ve kurumun VPN sunucusu.

### Slayt 4 · VPN tanımı

VPN, ortak bir ağ üzerinden özel ağa güvenli bağlantı sağlayan teknolojidir. Korumalı tünel, internet üzerinden taşınan verinin gizliliğini sağlayabilir.

**Soru** · VPN’in tercih edilme nedenlerinden ikisini yaz.

**Cevap** · Mevcut altyapıyla maliyeti azaltması ve uzak bağlantı kurmayı kolaylaştırması.

### Slayt 5 · Uzak ağın parçası olmak

İstemci önce internet bağlantısını kullanır. VPN sunucusuna bağlandığında özel ağ için bir adres alabilir ve izin verilen kurum kaynaklarına erişebilir.

**Soru** · VPN’e bağlanmak tüm dosyalara erişim sağlar mı?

**Cevap** · Hayır. Kullanıcının erişim yetkileri ayrıca belirlenir.

### Slayt 6 · Tünel protokollerini ayır

Slayttaki PPTP denetim bağlantısı TCP 1723, SSTP ise HTTPS üzerinden TCP 443 kullanır. L2TP, IPsec ile birlikte kullanılabilir. Küçük düzeltme, GRE için 47 bir IP protokol numarasıdır.

**Soru** · HTTPS kullanan seçenek hangisi?

**Cevap** · SSTP. GRE için verilen 47 bir TCP veya UDP portu değildir.

### Slayt 7 · Kullanıma göre üç VPN

İlk ipucu kimin bağlandığıdır. Tek kullanıcı Access, aynı kurumun şubeleri İntranet, başka bir kurumla kontrollü paylaşım Extranet örneğidir.

**Soru** · Üç VPN türünü say.

**Cevap** · Access VPN, İntranet VPN ve Extranet VPN.

### Slayt 8 · Tünel hangi noktada başlıyor?

Şemada kapsüllenmiş paketin nereden itibaren taşındığına bak. Tüneli kullanıcının cihazı veya aradaki ağ erişim sunucusu başlatabilir.

**Soru** · Tünel aradaki sunucudan başlarsa önceki bölüm otomatik korunur mu?

**Cevap** · Hayır. Tünel koruması kendi iki uç noktası arasındadır.

### Slayt 9 · Neden sanal, neden özel?

Sanal denmesinin nedeni fiziksel ağı başkalarıyla paylaşırken ayrı bir mantıksal bağlantı kurmaktır. Özel denmesi erişim ve veri korumasıyla ilgilidir.

**Soru** · Ortak internet üzerinden özel ağ kurulabilir mi?

**Cevap** · Evet. Yetkilendirme ve şifreli tünel sayesinde özel iletişim kurulabilir.

### Slayt 10 · Bağlantıya göre iki VPN

Remote Access tek bir kullanıcının kurum ağına erişmesini sağlar. Site-to-Site iki farklı konumdaki ağı birbirine bağlar.

**Soru** · Soruda iki temel bağlantı tipi istenirse ne yazılır?

**Cevap** · Remote Access ve Site-to-Site. Kullanım alanına göre sorulursa üçlü sınıflandırmayı yaz.

### Slayt 11 · Gönüllü tünel

Kullanıcı cihazındaki VPN yazılımı bağlantıyı kendisi başlatır. Bu nedenle voluntary tunnel olarak adlandırılır.

**Soru** · Gönüllü tüneli kim başlatır?

**Cevap** · Kullanıcının cihazındaki VPN istemcisi.

### Slayt 12 · Zorunlu tünel

Buradaki NAS ağ erişim sunucusudur. Kullanıcı adına tüneli NAS kurar. İstemci tüneli doğrudan yönetmediği için compulsory tunnel denir.

**Soru** · İki tünel türünü başlatana göre ayır.

**Cevap** · Gönüllü tüneli istemci, zorunlu tüneli ağ erişim sunucusu başlatır.

### Slayt 13 · Üç türü örnekle öğren

Evinden çalışan muhasebeci, aynı bankanın iki şubesi ve bankayla çalışan dış firma üç farklı kullanım biçimidir.

**Soru** · Örnekleri sırayla eşleştir.

**Cevap** · Muhasebeci Access, iki şube İntranet, dış firma Extranet.

### Slayt 14 · Access VPN

Bir çalışanın seyahatte dizüstünden kurum içindeki dosyalara ulaşması uzak erişim örneğidir. Burada bir cihaz ağa katılır.

**Soru** · Evinden şirkete bağlanan personel hangi türü kullanır?

**Cevap** · Access VPN, yani uzaktan erişim VPN’i.

### Slayt 15 · İntranet VPN

Ankara ve İstanbul ofisleri aynı şirkete aitse iki ağ arasında kurum içi bağlantı kurulur. Çalışanların tek tek tünel açması gerekmeyebilir.

**Soru** · İki şube bağlantısı iki sınıflandırmada nasıl adlandırılır?

**Cevap** · Bağlantıya göre Site-to-Site, kullanım alanına göre İntranet VPN.

### Slayt 16 · Extranet VPN

Bir üretici, tedarikçisine sadece sipariş uygulamasını açabilir. Farklı kuruluşlar belirli kaynakları kontrollü paylaşır.

**Soru** · Extranet ile intranetin farkı ne?

**Cevap** · Extranette dış iş ortağı vardır. İntranette aynı kurumun birimleri bağlanır.

### Slayt 17 · Tipik VPN bağlantısı

İstemci genel ağ üzerinden VPN sunucusuna ulaşır. Kimlik doğrulanıp bağlantı kurulduğunda izinli trafiği tünelden gönderir.

**Soru** · Özel kurum ağına geçişi hangi bileşen sağlar?

**Cevap** · Kurum tarafındaki VPN sunucusu veya ağ geçidi.

### Slayt 18 · VPN’in dört kritik işlevi

Kimlik doğrulama kim olduğunu, erişim kontrolü neye yetkin olduğunu belirler. Gizlilik içeriğin okunmasını önler. Bütünlük değişikliği fark ettirir.

**Soru** · Dört işlevi İngilizce karşılıklarıyla söyle.

**Cevap** · Authentication kimlik doğrulama, Access Control erişim kontrolü, Confidentiality gizlilik, Data Integrity veri bütünlüğü.

### Slayt 19 · Kimlik ve yetki farkı

Parolanın kabul edilmesi kimliğinin doğrulandığı anlamına gelir. Öğrenci olarak sisteme girebilmen, öğretim üyesinin not giriş ekranını açabileceğin anlamına gelmez.

**Soru** · Giriş başarılı ama bir klasör açılmıyor. Hangi işlev devrede?

**Cevap** · Erişim kontrolü. Kullanıcının o kaynağa yetkisi olmayabilir.

### Slayt 20 · Üç güvenlik tekniği

Kapsülleme paketi başka bir pakete yerleştirir. Kimlik sorgulaması tarafı doğrular. Şifreleme içeriği yetkisiz kişilere karşı gizler.

**Soru** · Kapsülleme ile şifreleme aynı mı?

**Cevap** · Hayır. Kapsülleme taşıma biçimini, şifreleme içeriğin gizliliğini ilgilendirir.

### Slayt 21 · Tünelleme nasıl çalışır?

Bir mektubu ikinci zarfa koyduğunu düşün. Dış zarf tünelin diğer ucuna gider. Orada çıkarılınca asıl paket kendi hedefine ilerler.

**Soru** · Enkapsülasyon nedir?

**Cevap** · Bir veri paketinin başka bir paketin içine yerleştirilmesidir.

### Slayt 22 · Tünelin iki aşaması

Slayt süreci ikiye ayırıyor. Önce istemci bağlantı ister ve kimlik doğrulanır. Sonra kurulan tünel üzerinden aktarım başlar.

**Soru** · İki aşamayı sırayla yaz.

**Cevap** · Bağlantı isteği ve kimlik doğrulama, ardından tünel içinden veri transferi.

### Slayt 23 · Üç protokol görevi

Taşıyıcı protokol dış paketi yönlendirir. Kapsülleme protokolü tünel yapısını oluşturur. İletim protokolü asıl taşınan veriyle ilgilidir.

**Soru** · Tünelleme protokollerinin üç kategorisi nedir?

**Cevap** · Taşıyıcı, enkapsüle ve iletim protokolleri. Kısaca dış taşıma, sarma ve iç veri.

## SY 8 · Windows Güvenlik

### Slayt 1 · Sunucu güvenliği

Bir okul sunucusunu düşün. Notlar yalnız yetkililerce görülmeli, izinsiz değişmemeli ve gerektiğinde erişilebilir olmalıdır.

**Soru** · Bu örnekteki üç amaç nedir?

**Cevap** · Gizlilik, bütünlük ve erişilebilirlik.

### Slayt 2 · Güvenlik neden önemli?

Sunucuda çok kişinin verisi ve ortak hizmetler bulunur. Bir kesinti aynı anda çok sayıda kullanıcıyı etkileyebilir.

**Soru** · Bir sunucu sorunu kuruma nasıl zarar verir?

**Cevap** · Veri kaybı, hizmet kesintisi ve iş kaybı oluşturabilir.

### Slayt 3 · Beş temel önlem

Güvenlik duvarı trafiği sınırlar. Güvenli protokoller iletişimi korur. Saldırı tespiti şüpheli olayları bildirir. Koruma yazılımı zararlı kodla mücadele eder. Güncellemeler bilinen hataları giderir.

**Soru** · Sunucu güvenliği için beş tedbir say.

**Cevap** · Güvenlik duvarı, güvenli iletişim protokolleri, saldırı tespiti, zararlı yazılım koruması ve güncel işletim sistemi.

### Slayt 4 · Uzak masaüstü

RDP uzaktaki Windows masaüstünü yönetmeyi sağlar. Slayttaki port ve IPv4 önerileri bağlama bağlıdır. Port değişikliği tek başına erişimi güvenli hâle getirmez.

**Soru** · RDP’nin varsayılan portu kaçtır?

**Cevap** · 3389. Uzak yönetim erişimi yetkili kullanıcılarla sınırlandırılmalıdır.

### Slayt 5 · İzleme neden gerekli?

Önlem almakla iş bitmez. Günlükleri takip etmek, beklenmeyen olayları fark etmeye ve müdahale gerekip gerekmediğini anlamaya yardımcı olur.

**Soru** · Günlüklere neden bakılır?

**Cevap** · Olayları zaman sırasıyla incelemek ve olağan dışı durumları fark etmek için.

### Slayt 6 · Güvenlik araçlarını tanı

Slaytta üç farklı araç adı geçiyor. Bunları ürün adı ve genel görev düzeyinde ayır. Sistem değerlendirmesi, ağ envanteri ve paket inceleme farklı işlerdir.

**Soru** · Slayttaki üç araç nedir?

**Cevap** · Nessus, Nmap ve Ethereal.

### Slayt 7 · Nessus

Slayt Nessus’u güvenlik değerlendirmesi ve raporlama yazılımı olarak tanıtır. Bir rapor, yöneticinin bakım işlerini öncelik sırasına koymasına yardımcı olur.

**Soru** · Nessus hangi genel kategoriye girer?

**Cevap** · Güvenlik değerlendirme yazılımı.

### Slayt 8 · Nmap

Bu sayfada adı geçen Nmap ağ envanteriyle ilişkilidir. Envanter, yönetilen ağdaki cihazların ve hizmetlerin kaydıdır.

**Soru** · Ağ envanteriyle ilişkilendirilen araç hangisi?

**Cevap** · Nmap.

### Slayt 9 · Ethereal

Ethereal ağdaki paketleri incelemek için kullanılan bir protokol çözümleyicisidir. Bu yazılım daha sonra Wireshark adını aldı.

**Soru** · Paketlerin iç yapısını inceleyen araç hangisi?

**Cevap** · Ethereal, bugünkü adıyla Wireshark.

### Slayt 10 · Server Core yönetimi

Server Core’da grafik masaüstü sınırlıdır. sconfig temel sunucu ayarlarını menüden yönetmeyi kolaylaştırır.

**Soru** · Temel yapılandırma menüsü hangi komutla açılır?

**Cevap** · sconfig.

### Slayt 11 · sconfig menüsü

Menüde yapılacak işlemin numarası seçilir. Bilgisayar adı, ağ ayarları ve güncelleme seçenekleri aynı yerden yönetilebilir.

**Soru** · sconfig ile iki işlem örneği ver.

**Cevap** · Bilgisayar adını değiştirmek ve ağ ayarlarını düzenlemek.

### Slayt 12 · Hizmetleri listeleme

Hizmet, genellikle arka planda çalışan bir sistem görevidir. Get-Service ile bir hizmetin çalıştığını veya durmuş olduğunu görebilirsin.

**Soru** · Yazdırma hizmetinin durumunu hangi komut gösterir?

**Cevap** · Get-Service.

### Slayt 13 · İşlemleri listeleme

İşlem, çalışan program örneğidir. Get-Process çıktısı işlem adını, kimliğini ve bellek gibi kaynak bilgilerini gösterir.

**Soru** · Bir programın çalışan örnekleri hangi komutla görülür?

**Cevap** · Get-Process.

### Slayt 14 · Roller ve özellikler

Get-WindowsFeature sunucudaki rollerin ve özelliklerin kurulu olup olmadığını gösterir. Rol kurulu olsa bile ilgili hizmet durmuş olabilir.

**Soru** · IIS rolü kurulu mu diye hangi komuta bakarsın?

**Cevap** · Get-WindowsFeature. Hizmetin çalışması için Get-Service çıktısına bakılır.

### Slayt 15 · Windows kontrol listesi

Desteklenen sürüm kullan, güncellemeleri uygula, kullanıcı yetkilerini belirle ve düzenli yedek al. BIOS ayarlarını korumak da açılış yapılandırmasının izinsiz değişmesini önlemeye yardımcı olur.

**Soru** · Güncelleme ile yedekleme hangi farklı ihtiyaçları karşılar?

**Cevap** · Güncelleme yazılım hatalarını giderir. Yedekleme kayıp sonrasında veriyi geri getirmeye yarar.

### Slayt 16 · Hesaplar ve günlükler

Güçlü ve benzersiz parolalar, başarısız denemeleri sınırlama ve düzenli günlük incelemesi birlikte düşünülür. Slayttaki süre ve sayı örnekleri kurum politikasına bağlıdır.

**Soru** · Başarısız giriş kayıtlarını neden izlersin?

**Cevap** · Tekrarlanan olağan dışı giriş olaylarını fark etmek için.

### Slayt 17 · Gereksiz erişimi azaltma

Sunucunun işiyle ilgisiz ağ hizmetlerini açık tutmak gereksiz erişime yol açar. Güvenlik duvarı yalnız ihtiyaç duyulan bağlantılara izin vermelidir.

**Soru** · Slayttan üç önlem yaz.

**Cevap** · Koruma yazılımını düzenli çalıştırmak, güvenlik duvarını etkin tutmak ve kullanılmayan portlara erişimi kapatmak.

### Slayt 18 · Uzak erişim ve paylaşımlar

Sunucuyu günlük kullanım bilgisayarı gibi kullanmak ek risk getirir. Gereksiz dosya ve yazıcı paylaşımları kapatılır. Uzak masaüstüne kontrollü VPN bağlantısı üzerinden erişilebilir.

**Soru** · Kullanılmayan paylaşımı kapatmanın yararı ne?

**Cevap** · İhtiyaç duyulmayan bir erişim yolunu ortadan kaldırır.

### Slayt 19 · TLS ve hizmet sürekliliği

TLS web iletişimini korur. İkinci bir DNS sunucusu ise biri devre dışı kaldığında isim çözümlemesinin sürmesine yardımcı olur.

**Soru** · TLS ile ikinci DNS aynı sorunu mu çözer?

**Cevap** · Hayır. TLS iletişimi korur. İkinci DNS hizmet sürekliliğine katkı sağlar.

### Slayt 20 · Dosya aktarımı ve hesaplar

SFTP dosyaları şifreli bağlantıyla aktarır. Kullanılmayan hesapları devre dışı bırakmak gereksiz yetkiyi azaltır. Kritik hizmetler yeniden açılışta otomatik başlayabilir.

**Soru** · Slaytta düz FTP yerine hangi protokol önerilir?

**Cevap** · SFTP. Dosya aktarımını SSH üzerinden gerçekleştirir.

### Slayt 21 · Sistem odasının fiziksel güvenliği

Slayttaki dört riski önlemle eşleştir. Yetkisiz giriş için kilitli oda, aşırı ısı için iklimlendirme, su baskını için kaçak sensörü, statik elektrik için uygun topraklama ve antistatik ekipman düşün.

**Soru** · Bir sistem odası için ek hangi önlemleri yazabilirsin?

**Cevap** · Ek örnekler olarak kamera ve giriş kaydı, UPS ve jeneratör, duman algılama ve uygun yangın söndürme sistemi yazılabilir.

### Slayt 22 · Linux sunucu güvenliği

Doğrudan root erişimini sınırlamak, kişisel hesaplarla çalışmak ve gereksiz servisleri kapatmak yönetimi kolaylaştırır. SSH anahtarları ve güvenlik duvarı slayttaki diğer örneklerdir.

**Soru** · Linux için dört önlem yaz.

**Cevap** · Doğrudan root girişini sınırla, SSH anahtarı kullan, güvenlik duvarı uygula ve gereksiz servisleri kapat.

### Slayt 23 · Gereksiz bileşenler

Uzun yazılım listesinin ana fikri ihtiyaca göre seçim yapmaktır. Örneğin yalnızca veritabanı sunan bir makinenin grafik masaüstüne ihtiyacı olmayabilir.

**Soru** · Listedeki her program her durumda kaldırılmalı mı?

**Cevap** · Hayır. Sunucunun görevleri ve yazılım bağımlılıkları değerlendirilir.

### Slayt 24 · Kullanıcı politikaları

Kişiye özel hesap kullanmak kimin hangi işlemi yaptığını izlemeyi kolaylaştırır. Parola kuralları ve erişim sınırları kurumun ihtiyacına göre belirlenir.

**Soru** · Ortak yönetici hesabı neden sorun yaratır?

**Cevap** · Bir işlemi gerçekte hangi kişinin yaptığını belirlemek zorlaşır.

### Slayt 25 · Güvenlik bölümü tekrarı

Kaynakça sayfasında iki farklı soruyu karşılaştır. Soru oda diyorsa çevresel risklerle, işletim sistemi diyorsa hesap ve hizmetlerle başla.

**Soru** · Her iki kategoriye ikişer örnek ver.

**Cevap** · Oda için kilitli giriş ve iklimlendirme. İşletim sistemi için güncelleme ve kullanıcı yetkilerini sınırlama.

## SY 9 · Docker

### Slayt 1 · Konteynırlara giriş

Uygulamanın senin bilgisayarında çalışıp arkadaşında hata verdiğini düşün. Eksik bir kütüphane buna neden olabilir. Konteynır yaklaşımı uygulamayı gereken dosyalarla paketler.

**Soru** · Docker hangi soruna yardımcı olur?

**Cevap** · Uygulamanın farklı ortamlarda bağımlılık farkları yüzünden tutarsız çalışmasına.

### Slayt 2 · Sanallaştırmayı hatırla

Bir fiziksel makinenin kaynaklarını birden çok ortam kullanabilir. Sanal makine donanım düzeyinde, konteynır ise işletim sistemi düzeyinde yalıtım sağlar.

**Soru** · İki yaklaşımın ortak amacı nedir?

**Cevap** · Fiziksel kaynakları farklı çalışma ortamları arasında paylaştırmak.

### Slayt 3 · Hipervizör şeması

Şemayı aşağıdan yukarı oku. En altta fiziksel donanım, ortada kaynakları dağıtan hipervizör, üstte ayrı sanal makineler bulunur.

**Soru** · Fiziksel kaynakları sanal makinelere kim sunar?

**Cevap** · Hipervizör.

### Slayt 4 · Geleneksel ve sanal mimari

Geleneksel tarafta işletim sistemi doğrudan donanımın üzerindedir. Sanal tarafta birden fazla konuk işletim sistemi aynı makineyi kullanır.

**Soru** · Sanal tarafta işletim sistemi sayısı neden artabilir?

**Cevap** · Her sanal makine kendi konuk sistemini çalıştırabilir.

### Slayt 5 · Konteynır tanımı

Konteynır, uygulamanın yalıtılmış çalıştığı ortamdır. Aynı ana sistemde iki uygulama farklı kütüphane sürümlerini birbirine karıştırmadan çalıştırabilir.

**Soru** · Konteynır neyi paylaşır, neyi ayırır?

**Cevap** · Ana sistemin çekirdeğini paylaşır. Uygulamanın süreçlerini ve dosya ortamını yalıtır.

### Slayt 6 · Dört avantaj

Bir uygulamayı imaj olarak hazırlarsan aynı paketi tekrar kullanabilirsin. Her örnekte tam işletim sistemi açılmadığı için başlatma genellikle hızlıdır.

**Soru** · Konteynırların dört avantajını say.

**Cevap** · Verimli kaynak kullanımı, kolay dağıtım, hızlı başlama ve durma, imajla standartlaştırma.

### Slayt 7 · Docker’ın ortaya çıkışı

Slayt Docker’ın 2013’te DotCloud bünyesinde ortaya çıkışını anlatıyor. Her konteynırın tek ana işe odaklanması tasarımı sadeleştirir.

**Soru** · Tek süreç ifadesi kesin bir zorunluluk mu?

**Cevap** · Hayır. Tek ana sorumluluğa odaklanma bir tasarım önerisidir.

### Slayt 8 · Docker nedir?

Docker, uygulamaları imaj olarak paketlemeye ve konteynır içinde çalıştırmaya yarayan araçlar sunar. Derste Linux konteynırları temel alınıyor.

**Soru** · Docker’ı bir cümleyle tanımla.

**Cevap** · Uygulamaların bağımlılıklarıyla paketlenmesini, dağıtılmasını ve yalıtılmış çalıştırılmasını sağlayan platformdur.

### Slayt 9 · Standart paketleme

İmaj içinde uygulama ve gereken kütüphaneler bulunur. Aynı imajı uyumlu bir başka sistemde kullanmak ortam farkını azaltır.

**Soru** · Neden yalnız uygulama dosyasını taşımak yetmeyebilir?

**Cevap** · Hedef makinede uygulamanın ihtiyaç duyduğu kütüphaneler eksik olabilir.

### Slayt 10 · Docker ekosistemi

Bu sayfa iş ortaklarını gösteriyor. Logoları ezberlemek yerine Docker’ın geliştirme, dağıtım ve barındırma araçlarıyla birlikte kullanılabildiğini hatırla.

**Soru** · Docker iş ortakları beş ana parçadan biri mi?

**Cevap** · Hayır. Beş ana parça 15. slaytta listeleniyor.

### Slayt 11 · Neden Docker?

Dizüstünde hazırlanan imaj test ve dağıtım ortamlarına taşınabilir. Böylece her ortamda bağımlılıkları ayrı ayrı kurmak gerekmez.

**Soru** · Taşınabilirlik ne kazandırır?

**Cevap** · Uyumlu ortamlarda aynı paketi kullanarak kurulumu hızlandırır ve sürüm farklarını azaltır.

### Slayt 12 · VM ve konteynır şeması

Solda her uygulamanın altında ayrı Guest OS katmanı var. Sağda uygulamalar bağımlılıklarıyla birlikte aynı ana çekirdeği kullanıyor. Ağırlık farkının nedeni burada.

**Soru** · Hangi tarafta her örnek için ayrı işletim sistemi var?

**Cevap** · Sanal makine tarafında.

### Slayt 13 · VM ile Docker karşılaştırması

Sanal makineler ayrı çekirdekleri sayesinde genellikle daha güçlü bir yalıtım sınırı sağlar. Konteynırlar daha hafif başlar ve imajları paylaşmak kolaydır. Tablodaki süreler yaklaşık örneklerdir.

**Soru** · Üç fark yaz.

**Cevap** · VM kendi çekirdeğini kullanır, genelde daha ağırdır ve daha geç açılır. Konteynır çekirdeği paylaşır, genelde daha hafiftir ve hızlı açılır.

### Slayt 14 · Hız ve tekrar kullanım

Bir uygulamanın yeni sürümünü ayrı imaj olarak saklayabilirsin. Önceki imaj eldeyse gerektiğinde eski uygulama sürümünden yeni konteynır oluşturabilirsin.

**Soru** · Hızlı açılmanın temel nedeni nedir?

**Cevap** · Her konteynır için ayrı bir işletim sistemi başlatılmaması.

### Slayt 15 · Docker’ın beş ana parçası

İstemci komut verir. Servis işlemi yapar. Kaynak imajı saklar. İmaj uygulamanın şablonudur. Konteynır o şablondan oluşturulan çalışma ortamıdır.

**Soru** · Beş parçayı slayttaki sırayla say.

**Cevap** · Docker Servisi, Docker İstemcisi, Docker İmajı, Docker Kaynağı ve Docker Konteynırı.

### Slayt 16 · Servis ve istemci

Servis konteynırları yönetir, ayarlarını yapar ve çalışma zamanı verilerini toplar. İstemci aynı veya farklı bir makineden RESTful API üzerinden servise komut iletir.

**Soru** · docker ps yazınca istemci ve servis ne yapar?

**Cevap** · İstemci listeyi ister. Servis çalışan konteynırların bilgilerini döndürür. İstemci sonucu gösterir.

### Slayt 17 · İmaj, kaynak ve konteynır

İmaj uygulama ve bağımlılıklarını içeren taşınabilir şablondur. Kaynak imajların push ile gönderilip pull ile alındığı depodur. Konteynır imajdan oluşturulan yalıtılmış çalışma ortamıdır.

**Soru** · Bir imajdan üç konteynır açarsan kaç farklı imaj gerekir?

**Cevap** · Bir imaj yeter. Aynı şablondan üç ayrı ortam oluşturulabilir.

### Slayt 18 · Komuttan konteynıra

Şemada kullanıcı soldan istemciye komut gönderir. Docker servisi yerel imajı kullanabilir veya depodan alabilir. Ardından konteynırı oluşturur.

**Soru** · İmaj deposunun görevi nedir?

**Cevap** · İmajları saklamak ve paylaşılabilir hâle getirmek.

### Slayt 19 · Docker mimarisi

Şemadaki web sunucusu ve veritabanı ayrı konteynırlardadır. Bir uygulama için birlikte çalışabilirler. İkisini de aynı Docker servisi yönetebilir.

**Soru** · Ayrı konteynır kullanmanın yararı nedir?

**Cevap** · Örneğin web sunucusunu veritabanı konteynırını yeniden oluşturmadan değiştirebilirsin.

### Slayt 20 · İmaj katmanları

Bir imajı üst üste duran dosya katmanları gibi düşün. Aynı tabanı kullanan iki imaj ortak katmanları yeniden kullanabilir.

**Soru** · Yalnız uygulama dosyaları değişirse ne kazanılır?

**Cevap** · Değişmeyen katmanlar tekrar kullanılabilir. Aktarılması gereken veri azalabilir.

### Slayt 21 · Değişiklik ve güncelleme

Şemada mevcut imajdan oluşturulan konteynırda değişiklik yapılıyor. Bu değişiklik yeni bir imaja alınırsa aynı düzen başka örneklerde de kullanılabilir.

**Soru** · Konteynırda yapılan her değişiklik asıl imaja yazılır mı?

**Cevap** · Hayır. Konteynırın yazılabilir katmanı temel imajdan ayrıdır.

### Slayt 22 · Dockerfile ve yaşam döngüsü

Dockerfile oluşturma tarifidir. build tarifi kullanıp imaj üretir. run imajdan konteynır oluşturup başlatır. Depoyla alışverişte push ve pull kullanılır.

**Soru** · Tarif, paket ve çalışan örneği sırala.

**Cevap** · Dockerfile → imaj → konteynır.

### Slayt 23 · Docker Kaynağı

Registry imajların paylaşıldığı depodur. Herkese açık bir hizmet kullanılabilir veya kurum kendi özel deposunu kurabilir.

**Soru** · push ve pull yönlerini yaz.

**Cevap** · push yerelden depoya gönderir. pull depodan yerel sisteme indirir.

### Slayt 24 · Docker Hub

Docker Hub hazır imajları bulup indirebildiğin ve yetkin olduğunda kendi imajlarını paylaşabildiğin bir registry hizmetidir.

**Soru** · Docker Hub beş parçadan hangisine örnek?

**Cevap** · Docker Kaynağı.

### Slayt 25 · Konteynırın içeriği

Konteynır imajın dosyalarıyla başlar. Üstüne eklenen dosyalar ve çalışmayla ilgili ayarlar bulunabilir. Slayttaki işletim sistemi ifadesini kullanıcı alanı dosyaları olarak düşün.

**Soru** · Her konteynır kendi çekirdeğini başlatır mı?

**Cevap** · Hayır. Aynı Linux ortamındaki konteynırlar ana çekirdeği paylaşır.

### Slayt 26 · Docker ağı

Slayttaki Linux kurulumunda docker0 sanal bir ağ köprüsüdür. Varsayılan köprü ağına bağlanan konteynırlar bu sanal bağlantıdan yararlanır.

**Soru** · docker0 nedir?

**Cevap** · Docker’ın geleneksel Linux kurulumundaki varsayılan sanal ağ köprüsüdür.

### Slayt 27 · Köprü şemasını oku

Üstteki konteynırları aynı sanal anahtara bağlı iki bilgisayar gibi düşün. Ortadaki köprü bağlantı noktalarını bir araya getirir.

**Soru** · Şemada iki konteynırın ortak ağ bileşeni nedir?

**Cevap** · Sanal köprü, yani bridge.

### Slayt 28 · Otomatik başlatma

Bir uygulama durduğunda veya sistem yeniden başladığında ne olacağını yeniden başlatma politikası belirler. Slayt iki yöntemden söz ediyor.

**Soru** · Otomatik başlatma için iki yol yaz.

**Cevap** · Bir süreç yönetim sistemi kullanmak veya Docker’ın --restart seçeneğiyle politika belirlemek.

### Slayt 29 · Docker proje analizi

Tablo geçmiş tarihlerdeki proje etkinliğini karşılaştırıyor. Aynı göstergenin farklı tarihlerdeki değerlerini karşılaştırmak gerekir. Bunlar güncel kullanım sayıları değildir.

**Soru** · Bu tablo neyi değerlendirmek için kullanılır?

**Cevap** · Docker projesinin verilen tarih aralığındaki gelişimini.

### Slayt 30 · Yardım ve sürüm komutları

docker --help komutları gösterir. docker stop --help yalnız durdurma komutunu açıklar. docker version sürüm ayrıntılarını, docker info sistem bilgilerini verir.

**Soru** · Yalnız stop komutunun kullanımını nasıl öğrenirsin?

**Cevap** · docker stop --help

### Slayt 31 · Registry adresleri

Slaytta eski hizmet adresleri yer alıyor. Hatırlaman gereken kavram registry’nin imaj deposu oluşu ve Docker Hub’ın bunun bir örneği olması.

**Soru** · İmajların saklandığı hizmete ne denir?

**Cevap** · Registry, yani Docker Kaynağı.

### Slayt 32 · İmaj indirme

docker pull wordpress komutu WordPress imajını depodan indirir. İndirme işlemi tek başına çalışan bir site oluşturmaz.

**Soru** · pull ile run arasındaki fark nedir?

**Cevap** · pull imajı indirir. run imajdan yeni bir konteynır oluşturup başlatır.

### Slayt 33 · Temel Docker komutları

docker search imaj arar. docker images yerel imajları listeler. docker rmi yerel imajı siler. docker run yeni konteynır başlatır. Silme komutunun uzun biçimi docker image rm şeklindedir.

**Soru** · docker images ile docker ps farkı nedir?

**Cevap** · docker images yerel imajları, docker ps çalışan konteynırları gösterir.

### Slayt 34 · Docker kapanış tekrarı

Bu kapanış sayfasında tüm süreci anlat. Bir imaj aradın, indirdin, yerel listede gördün ve bu imajdan yeni bir konteynır başlattın.

**Soru** · Dört işlemin komutlarını sırala.

**Cevap** · docker search, docker pull, docker images ve docker run. Yönetim komutlarını istemci servise iletir.
