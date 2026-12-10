# LeoMiniGames

[![CI](https://github.com/YoungLionOrganization/LeoMiniGames/actions/workflows/ci.yml/badge.svg)](https://github.com/YoungLionOrganization/LeoMiniGames/actions/workflows/ci.yml)
[![Qt](https://img.shields.io/badge/Qt-6.8%2B-41CD52?logo=qt&logoColor=white)](https://www.qt.io/)
[![Lisans](https://img.shields.io/badge/license-Source--Available%20SAPEL--1.0-orange)](LICENSE)
[![Sürüm](https://img.shields.io/badge/development-0.7.5-B8860B)](RELEASES.md)
[![Platformlar](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20iOS%20%7C%20macOS-informational)](#platform-ve-mimari-matrisi)

**LeoMiniGames**, Qt 6 / Qt Quick ile geliştirilmiş modüler, çok platformlu bir mini oyun başlatıcısı, çalışma ortamı ve içerik ekosistemidir. Oyunlar, modlar ve temalar; tema, kayıt, yerelleştirme, ses, dokunsal geri bildirim, giriş, yaşam döngüsü, istatistik, başarımlar, paket yönetimi ve geliştirici araçları için ortak bir hizmet katmanını kullanırken ana uygulamadan mümkün olduğunca bağımsız kalacak şekilde tasarlanmıştır.

**En son sürüm: [v0.7.4](https://github.com/YoungLionOrganization/LeoMiniGames/releases/tag/v0.7.4).** Bu sürüm, güncelleme denetimlerini ve daha yeni durumu silebilen giriş geri çağrılarını düzeltir, mod indirmelerini katalogla karşılaştırarak doğrular ve kurulum seçeneklerini görünür tutar. Paket kapsamı ve sonraki geliştirme değişiklikleri için [sürüm kılavuzuna](RELEASES.md#v074--published-31-october-2026) bakın.

**v0.7.3**, Android TLS bağımlılıklarını düzeltir, Windows çalışma zamanı bileşenlerini paketler ve kayıt kurtarma, oturum sonlandırma ve paket kurulumunu iyileştirir. v0.7.0 uyumluluk/güvenlik sözleşmesini korur: desteklenen v0.5/v0.6 RCC oyunları, mevcut API uzlaşma modelinden önce yayımlanmış oldukları gerekçesiyle reddedilmek yerine uyumluluk bağdaştırıcıları üzerinden çalışmaya devam eder.

> **Proje kuralı:** Güvenilirlik ve geriye dönük uyumluluk, eski içeriği zorla taşımaktan önce gelir. Yeni güvenlik sınırları, eski genel API'leri silerek değil; kapsamı belirlenmiş bağdaştırıcılar, doğrulama ve güven kaynağı bilgisi üzerinden sunulur.

## İçindekiler

- [Kurulum ve belgeler](#kurulum-ve-belgeler)
- [v0.7.3 değişiklikleri](#v073-degisiklikleri)
- [v0.7.2 öne çıkanlar](#v072-one-cikanlar)
- [v0.7.0 uyumluluk temeli](#v070-uyumluluk-temeli)
- [Yerleşik oyunlar](#yerlesik-oyunlar)
- [Mimari](#mimari)
- [Çalışma zamanı ve içerik türleri](#calisma-zamani-ve-icerik-turleri)
- [Platform ve mimari matrisi](#platform-ve-mimari-matrisi)
- [Geriye dönük uyumluluk](#geriye-donuk-uyumluluk)
- [Ana uygulama hizmet API'si](#ana-uygulama-hizmet-apisi)
- [RCC paket sözleşmesi](#rcc-paket-sozlesmesi)
- [Geliştirici Modu ve Geliştirici Laboratuvarı](#gelistirici-modu-ve-gelistirici-laboratuvari)
- [Yayıncı güven modeli](#yayinci-guven-modeli)
- [Tema sistemi](#tema-sistemi)
- [Yerelleştirme](#yerellestirme)
- [Kayıt ve yaşam döngüsü](#kayit-ve-yasam-dongusu)
- [Ses, dokunsal geri bildirim ve giriş](#ses-dokunsal-geri-bildirim-ve-giris)
- [Güvenlik modeli](#guvenlik-modeli)
- [Derleme](#derleme)
- [Sürüm paketleri](#surum-paketleri)
- [GitHub Actions](#github-actions)
- [GitHub Actions üzerinde Android imzalama](#github-actions-uzerinde-android-imzalama)
- [Kaynak kodu erişilebilir dağıtım](#kaynak-kodu-erisilebilir-dagitim)
- [Doğrulama ve kalite güvencesi](#dogrulama-ve-kalite-guvencesi)
- [Depo yapısı](#depo-yapisi)
- [Katkıda bulunma ve lisanslama](#katkida-bulunma-ve-lisanslama)

## v0.7.3 değişiklikleri

Kaynak kodu; atomik kayıt/oturum/paket düzeltmelerini, yerleşik altı oyunun durum anlık görüntülerini, Android OpenSSL/eklenti keşfini ve paket denetimlerini, ayrıca modern/eski API'ler için ortak efekt/medya ses geri dönüşünü uygular. Temalar artık göreli varlık yollarını çözümler ve kısmi yüzey alanı alanlarını devralır. Güncellenen [SDK](docs/sdk/OVERVIEW.md), API 0.7 örneklerini, farklı bir asgari temayı, yerel ABI derleme örneğini, ortak RCC oluşturucusunu ve CI içinde denetlenen başlık dosyasından üretilmiş bir başvuru kaynağını içerir.

Yayımlama sürecinde doğrulanmış GitHub derleme/paket testleri kullanılır ve fiziksel cihaz kapsamındaki boşluklar açıkça belirtilir. İsteğe bağlı elle QA, tam olarak aynı sürüm adayına ve paket özetlerine karşılık gelmelidir; yerel/ekran dışı testler fiziksel cihaz sonuçlarını kanıtlamaz. Kaynak kodu uygulama kayıtları [docs/releases](docs/releases/V073_IMPLEMENTATION.md) altındadır.

## Kurulum ve belgeler

Yayımlanmış bir paketi [Releases](https://github.com/YoungLionOrganization/LeoMiniGames/releases) sayfasından indirin. Windows Setup/ZIP, Linux yerel/taşınabilir/Flatpak, Android APK ve macOS paketlerinin ayrı mimari seçenekleri vardır.

**[Kurulum kılavuzu](docs/INSTALLATION.md)** kurulum, yükseltme, kaldırma ve kayıtların korunmasını açıklar. **[Belge dizini](docs/README.md)** kullanıcı, derleme ve SDK kılavuzlarına bağlantılar sunar.

Arch derlemeleri yerel bir `.pkg.tar.zst` paketi ve x86_64 Flatpak paketi içerir. Flatpak için ayrıca aarch64 derlemesi de vardır; Debian DEB, Fedora RPM, AppImage, taşınabilir tar.gz ve kullanıcı düzeyindeki `Setup.run` da Linux matrisine dâhildir. [Linux paket seçeneklerine](docs/LINUX_PACKAGES.md) bakın. AUR/Flathub mağazalarında yayımlandığı iddia edilmez.

Birincil sürüm paketi Qt 6.10.2 kullanmaya devam eder. Ayrı bir [Qt 6.12 uyumluluk iş akışı](.github/workflows/qt-next.yml), GitHub çalıştırıcıları üzerinde derleme ve test yapar. [HarmonyOS hazırlıkları](docs/roadmap/HARMONYOS.md) daha sonraki bir yama sürümü için takip edilmektedir; v0.7.4 bir HarmonyOS paketi içermez.

## v0.7.2 öne çıkanlar

Windows Setup, dolu hedef dizin denetiminden önce mevcut bir kurulumun Güncelle, Değiştir ve Kaldır işlemlerini Bakım Aracı'na yönlendirir; gerekli bileşen ve kurulum özeti gösterilir. Geliştirici Laboratuvarı kimlik bilgilerinin saklanması isteğe bağlıdır ve sistem anahtar zincirini kullanır. Kayıt yuvası oluşturma işlemi üzerine yazmayı önler, ağ yanıtlarına boyut ve süre sınırları uygulanır ve Android sürüm paketlemesi imzalama ile yerel kitaplıkları denetler. [v0.7.2 sürüm notlarına](release/notes/v0.7.2.md) ve [sürüm doğrulamasına](V072_VALIDATION.md) bakın.

`updates` dalı yalnızca **Windows QtIFW Bakım Aracı paketlerini** taşır. Linux, macOS, Android ve taşınabilir Windows derlemeleri, QtIFW yerinde güncellemesi yapmaz; uygulama içi arka uç güncelleme denetimini kullanarak paket indirme sayfasını veya sürüm sayfasını açar. [Güncelleme dağıtımına](docs/UPDATES.md) bakın.

### Sürüm mühendisliği

- `Build Release Artifacts`, mevcut `main` commit'inin tam kaynak kodu için tüm platformların sürüm paketlerini derler.
- Doğrulanmış bir `release-assets` birleştirme adımı, açıkça izin verilen dosya listesinden herkese açık GitHub Release içeriğini oluşturur.
- `Publish Release` yalnızca elle çalıştırılır ve ayrı `validate` ile `publish` kiplerine sahiptir. Yayımlama kipi; tam SHA için başarılı CI/derleme çalıştırmaları, yetkili bir yayıncı, mevcut olmayan bir etiket/sürüm ve korumalı `release` Environment gerektirir.
- Yayımlama işlemi işlemsel olarak yürütülür: taslak oluştur → tam dosya kümesini yükle ve doğrula → QtIFW güncelleme deposunu yayımla → GitHub Release'i herkese açık yap.

### Kurulum aracı ve uygulama güncellemeleri

- Windows QtIFW paketleri güncelleme, onarma/değiştirme ve kaldırma işlemleri için `LeoMiniGamesMaintenance` kullanır.
- Kurulu Windows derlemeleri `updates` dalında yayımlanan QtIFW deposunu kullanır; taşınabilir ve diğer derlemeler sürüm indirmelerini bulmak için arka uç güncelleme ağ geçidini kullanır.
- Stable ve Preview kanalları `alpha`, `beta` ve `rc` ön sürümleri dâhil SemVer kurallarını dikkate alır.
- Güncelleme üstverileri yalnızca HTTPS kullanır; boyutla sınırlandırılmıştır ve LeoMiniGames arka uç ana makinesiyle kısıtlanmıştır.

### Uyumluluk

- v0.7.1 tarafından yeni bir oyun/mod API'si zorunlu kılınmaz.
- v0.5/v0.6/v0.7 RCC uyumluluğu sürüm sözleşmesinin parçası olmaya devam eder.
- Kayıt Aktarımı / taşınabilir `.lmgsave` çalışması bilinçli olarak v0.8.0 serisine ertelenmiştir.

## v0.7.0 uyumluluk temeli

### Çalışma zamanı ve uyumluluk

- Modern paketler için API sürümü uzlaşması ve yetenek keşfi.
- `api_version` alanının bulunmaması geçerli bir eski paket göstergesi olmaya devam eder.
- Kanonik RCC düzeni (`prefix /`, ana makine bağlama yolu `/mods/<id>`) ve geçmişte kullanılan `/mods/<id>` RCC önekleri için sınırları korunan destek.
- Eski bağlam/hizmet adları, oyuna özel bağdaştırıcılar üzerinden kullanılabilir durumda kalır.
- Mevcut ayarlar, oynanış/kayıt biçimleri yeniden yazılmadan okuma sırasında ad alanlı depolamaya taşınabilir.
- Yerel manifest dosyalarındaki Native/L3 istekleri tek başına yetki vermez.

### Güvenilirlik

- Arka plana geçiş/kapanış yollarında zorunlu yaşam döngüsü kayıtları.
- Tembel ve sınırlandırılmış ses kaynakları.
- Paket kurma/güncelleme/kaldırma modelindeki değişiklik yarışlarına karşı güçlendirme.
- Boş oyun durumu/istatistik yolu işlemlerinin sağlamlaştırılması.
- Yerleşik kart takımlarının Unicode kart gliflerinin yazı tipi kapsamına bağlı olmadan görüntülenmesi.
- Platformlar arası paket betiklerinin beklenen dosyaların gerçekten mevcut olduğunu doğrulaması.

### Geliştirici ekosistemi

- Yerel RCC doğrulaması ve yalnızca oturum süresince kullanılan test bağlamaları için Geliştirici Laboratuvarı.
- Dosya/satır/önem derecesi bilgileriyle tanılama dışa aktarımı.
- Cihaz profili önizlemeleri ve paket yeteneği incelemesi.
- `docs/sdk/` altında genişletilmiş SDK belgeleri.
- Qt mevcut olduğunda gerçek RCC bağlama testleri için uyumluluk fikstürleri ve CTest entegrasyonu.

### Güvenlik

- Harici QML ayrı bir motor üzerinde çalışır ve kapsamı belirlenmiş hizmet arayüzleri alır.
- Özel kataloglar YoungLion Official/Verified/Native-L3 güven düzeyini oluşturamaz.
- Bağlama öncesinde RCC ad alanı, giriş yolu, boyut ve kimlik doğrulaması yapılır.
- Oyuna özel Settings/Audio/Logger arayüzleri, eski kolaylık API'lerinin sınırsız ana makine erişimine dönüşmesini önler.
- Yerel eklenti yüklemesi inceleme/özet denetimine bağlıdır ve uygun durumlarda mobil cihazlarda devre dışıdır.

## Yerleşik oyunlar

| Oyun | Tür | Temel etkileşim | Kalıcılık |
|---|---|---|---|
| XOX | Tahta | Fare/dokunma | Tahta, sıra ve istatistikler |
| Blackjack | Kart | Fare/dokunma | Deste, eller ve istatistikler |
| Minesweeper | Bulmaca | Fare/dokunma/bayrak | Mayın haritası, bayraklar, etkin süre ve istatistikler |
| 2048 | Bulmaca | Klavye/kaydırma | Tahta, puan ve hamleler |
| Memory Match | Bulmaca | Fare/dokunma | Kart düzeni, seçili kart, etkin süre ve istatistikler |
| Reaction Tap | Refleks | Fare/dokunma | Sonuçlar ve istatistikler; etkin zamanlama turları yeniden başlar |

Yerleşik oyunlar derlenmiş Qt eklentileridir. Mağazadan/indirilmiş oyunlar normalde RCC/QML paketleridir ve yerel eklentilere dönüştürülmek yerine harici çalışma ortamını kullanır.

## Mimari

```text
                           LeoMiniGames Kabuğu
                                  |
             +--------------------+--------------------+
             |                    |                    |
       Yerleşik eklentiler   Kurulu RCC          Geliştirici RCC
             |                    |                yalnızca oturum
             |              doğrulanmış bağlama        |
             +--------------------+--------------------+
                                  |
                      Oyun Ana Makinesi / Çalışma Zamanı
                                  |
    +----------------------------------------------------------------+
    | Tema | I18n | Kayıt | Ses | Dokunsal | Giriş | Yaşam döngüsü  |
    | İstatistik | Başarımlar | Olaylar | Rastgele | Kaynaklar | Tanılama |
    +----------------------------------------------------------------+
                                  |
                         Oyuna özel arayüzler
                                  |
                         Harici QQmlEngine
```

Ana uygulama paket kurulumunu, güvenilir yayıncı üstverilerini, dosya sistemi konumlarını ve genel ayarları yönetir. Harici oyun QML'i bu değiştirilebilir dahili yapılara doğrudan erişmez.

## Çalışma zamanı ve içerik türleri

| İçerik | Tipik biçim | Çalışma zamanı güveni | Notlar |
|---|---|---|---|
| Yerleşik oyun | C++/Qt eklentisi | Ana uygulamayla birlikte gelir | Uygulamayla derlenir |
| RCC oyunu/modu | `.rcc` | Korumalı alan/kapsam sınırlı | İndirilmesi önerilen biçim |
| Tema | Tema paketi/RCC | Veriye dayalı | Ana uygulama tema belirteçlerini uygular |
| Geliştirici RCC | Yerel `.rcc` | Yalnızca oturum süresince | Native/L3 yetki yükseltmesi yok |
| Native/L3 | İncelenmiş yerel modül | Açık sunucu/yerel güveni | Daha yüksek riskli, ayrıca yetkilendirilir |

## Platform ve mimari matrisi

Uygulamanın hedef platformları Windows, Linux, Android, iOS ve macOS olmaya devam eder. GitHub CI, asgari sürüm kümesinden bilerek daha fazla işletim sistemi/araç zinciri/CPU birleşimini test eder.

| Platform | Mimari/araç zinciri | CI rolü | Sürüm paketi |
|---|---|---|---|
| Windows | x86_64 temel / MSVC 2022 | derleme + CTest | taşınabilir ZIP + QtIFW EXE |
| Windows | x86_64 AVX2 / MSVC 2022 | sürüm derlemesi + CTest | optimize taşınabilir ZIP + QtIFW EXE |
| Windows | x86_64 / LLVM-MinGW | derleme + CTest | uyumluluk hattı |
| Windows | ARM64 / MSVC çapraz derleme | derleme | taşınabilir ZIP + QtIFW EXE |
| Linux | Ubuntu 22.04 x86_64 | derleme + CTest | uyumluluk hattı |
| Linux | Ubuntu 24.04 x86_64 | derleme + CTest | tar.gz + AppImage |
| Linux | Ubuntu 24.04 ARM64 | derleme + CTest | tar.gz + AppImage |
| Linux | Debian 13 x86_64 / ARM64 | derleme, CTest, kurulum/yeniden kurulum/kaldırma + Xvfb başlatma | DEB + yerel tar.gz |
| Linux | Fedora 43 x86_64 / ARM64 | derleme, CTest, kurulum/yeniden kurulum/kaldırma + Xvfb başlatma | RPM + yerel tar.gz |
| Linux | Arch x86_64 | derleme, CTest, kurulum/yeniden kurulum/kaldırma + Xvfb başlatma | pkg.tar.zst + yerel tar.gz |
| Linux | KDE Flatpak x86_64 / aarch64 | korumalı alan derlemesi, kurulum/yeniden kurulum/kaldırma + Xvfb başlatma | Flatpak paketi |
| macOS | Apple Silicon arm64 | derleme + CTest | ZIP + DMG |
| macOS | Intel x86_64 | derleme + CTest | ZIP + DMG |
| Android | arm64-v8a | APK derlemesi | imzalı APK + AAB hattı |
| Android | armeabi-v7a | APK derlemesi | imzalı APK |
| Android | x86_64 | APK derlemesi | imzalı APK |
| Android | x86 | APK derlemesi | imzalı APK |
| iOS cihazı | arm64 | imzasız derleme | test ZIP'i |
| iOS Simülatörü | x86_64 | imzasız derleme | test ZIP'i |

Yapılandırılmış bir matris, fiziksel cihaz doğrulamasıyla aynı şey değildir. Donanım QA çalışmaları ayrı olarak `GAMER_AUDIT.md` ve `BUILD_MATRIX.md` içinde takip edilir.

## Geriye dönük uyumluluk

### Paket nesilleri

| Nesil | Tanımlama | Çalışma zamanı davranışı |
|---|---|---|
| v0.5 eski | modern API üstverisi yok | uyumluluk bağdaştırıcıları |
| v0.6 eski | eski yetenek/hizmet kuralları | uyumluluk bağdaştırıcıları |
| v0.7 modern | `api_version` / `required_capabilities` | uzlaştırılmış yetenekler |

Bir paket yalnızca `api_version` bulunmadığı için **reddedilmez**. Eski genel `capabilities` alanları geriye dönük olarak katı v0.7 gereksinimleri şeklinde yorumlanmaz.

### Eski RCC öneki

Yeni paketler RCC iç öneki olarak `/` kullanmalıdır. Ana uygulama bunları `/mods/<game_id>` altına bağlar.

RCC içine önceden `/mods/<game_id>` yolunu yerleştirmiş geçmiş paketler, yalnızca her kaynak aynı ad alanı içinde kaldığında desteklenmeye devam eder. `/themes` veya `/i18n` gibi ana uygulama yollarına kaynak eklemeye çalışan eski bir paket reddedilir.

### Eski hizmetler

`Settings`, `Lang`, `Audio`, `App` ve `Lifecycle` gibi uyumluluk amaçlı adlar kullanılabilir durumda kalır. Bunlar ham ana uygulama nesneleri yerine kapsamı belirlenmiş bağdaştırıcılar olarak uygulanır. Böylece yaygın eski çağrılar korunurken bir oyunun başka bir oyunun durumunu veya uygulama genelindeki güvenlik ayarlarını değiştirmesi önlenir.

[docs/sdk/COMPATIBILITY.md](docs/sdk/COMPATIBILITY.md) ve [COMPATIBILITY_REPORT.md](COMPATIBILITY_REPORT.md) dosyalarına bakın.

## Ana uygulama hizmet API'si

[SDK genel bakışı](docs/sdk/OVERVIEW.md), [Hızlı başlangıç](docs/sdk/QUICKSTART.md) ve [oluşturulmuş API başvuru belgesi](docs/sdk/API_REFERENCE.md) ile başlayın. Mod/tema RCC örnekleri ve yalnızca derleme amaçlı yerel ABI örneği sağlanır. SDK derleme/kaynak denetimleri, üretim paketi/cihaz QA çalışmalarından ayrıdır.

| Hizmet | Amaç | Kalıcılık/güvenlik notu |
|---|---|---|
| `GameTheme` | anlamsal tema belirteçleri | etkin tema ana uygulama tarafından yönetilir |
| `GameI18n` | yerelleştirilmiş metin/geri dönüş/çoğul biçimler | normalleştirilmiş yerel ayar yolları |
| `GameSave` | oyun durumu yuvaları | atomik/zorunlu yaşam döngüsü kaydı |
| `GameAudio` | adlandırılmış/paketlenmiş ses | oyuna özel URL politikası |
| `Haptics` | dokunsal geri bildirim | yetenek/başarısızlık durumlarına güvenli yaklaşım |
| `GameInput` | mantıksal/fiziksel giriş | klavye düzenini dikkate alan WASD |
| `GameLifecycle` | duraklat/devam et/kaydet | ana uygulama yaşam döngüsü köprüsü |
| `GameStats` | sınırlandırılmış istatistikler | oyun başına depolama |
| `Achievements` | başarımlar/ilerleme | oyun başına depolama |
| `GameResources` | kaynak arama | paket ad alanını dikkate alır |
| `GameLogger` | tanılama | harici oyunlar için kapsamı belirlenmiş arayüz |

Modern paketler, ana uygulamanın QObject dahili yapılarını dinamik olarak keşfetmek yerine belgelenmiş SDK arayüzünü kullanmalıdır.

## RCC paket sözleşmesi

Kanonik düzen:

```text
RCC iç öneki: /
manifest.json
Main.qml
assets/
i18n/
```

Çalışma zamanında bir `example_game` paketi şu hâle gelir:

```text
qrc:/mods/example_game/manifest.json
qrc:/mods/example_game/Main.qml
qrc:/mods/example_game/assets/...
qrc:/mods/example_game/i18n/...
```

Yeni oluşturulan RCC paketlerine `/mods/<id>` yolunu **yerleştirmeyin**. Bu, modern içerik oluşturma sözleşmesi değil, geriye dönük uyumluluk yoludur.

Modern bir manifest API gereksinimlerini bildirebilir; ancak yayıncı doğrulaması/yerel kod yetkisi hiçbir zaman manifestin kendi beyan ettiği işaretlerden gelmez.

## Geliştirici Modu ve Geliştirici Laboratuvarı

Geliştirici Laboratuvarı, her derlemeyi yayımlamadan yerel paket üzerinde yinelemeli çalışmayı sağlar. Oturum bağlaması öncesinde paket kimliğini/sürümünü/API'sini, giriş noktasını, yetenekleri, bağlama kipini, yerel ayar/kayıt bildirimlerini ve yayıncı/yerel kod isteklerini inceleyebilir.

Yerel RCC dosyaları oturum önbelleğine kopyalanır, normal kurulu içerik veritabanına eklenmez ve yeniden başlatma sonrasında otomatik olarak yeniden bağlanmaz. Aynı kimliğe sahip kurulu içerik, yerel bir geliştirici paketi tarafından sessizce gölgelenemez.

Mevcut üretim entegrasyonu, oturum süresince kullanılan geri dönüş yöntemi olarak kapsamı belirlenmiş `lmg_...` geliştirici kimlik bilgilerini destekler. Ham geliştirici kimlik bilgileri QSettings/diske bilerek kaydedilmez. Tarayıcıdan yerel uygulamaya tam OAuth geri çağrısı, ayrı bir arka uç entegrasyonu konusu olmaya devam eder.

## Yayıncı güven modeli

Yayıncı durumu bir manifest tercihi değil, **güven özelliğidir**.

| Rozet | Anlamı |
|---|---|
| Gold / Resmî | YoungLion tarafından yetkilendirilmiş resmî yayın |
| Green / Doğrulanmış Native/L3 | açıkça daha yüksek yerel kod iznine sahip doğrulanmış yayıncı |
| Blue / Doğrulanmış | doğrulanmış yayıncı |
| Doğrulanmamış | yetkili doğrulama yok |

Modern yayıncı üstverisinden önceki eski, yalnızca yönetici yetkili kanonik katalog satırları uyumluluk amacıyla Resmî olarak eşlenir. Bu geri dönüş yalnızca kanonik YoungLion katalog sınırıyla kısıtlıdır; özel/üçüncü taraf bir katalog eski yanıt alanlarını kopyalayarak Gold rozeti alamaz.

## Tema sistemi

Ana uygulama tek bir etkin temaya sahiptir. Oyunlar ikinci bir tema motoru tutmak yerine arka plan, yüzey, metin, kenarlık, vurgu, durum, düğme ve oynanış rolleri gibi anlamsal takma adları kullanır. v0.7, eski takma adları korurken standart boşluk, köşe yarıçapı, dokunma hedefi, simge boyutu, tipografi, animasyon ve efekt belirteçleri ekler.

Oyun ana uygulama arayüzünü doğru kullandığında çalışma zamanındaki tema değişiklikleri oyunu yeniden başlatmaya gerek kalmadan aktarılmalıdır.

## Yerelleştirme

Ana uygulama yerel ayar değerlerini normalleştirir, belirleyici geri dönüşü destekler ve çalışma zamanındaki dil değişikliklerini aktarır. İngilizce kaynak dizeleri kanonik geri dönüş dilidir. Eksik çeviriler sahte çevrilmiş metinlerle doldurulmak yerine raporlanır.

Ekosistemin asgari hedef dilleri İngilizce, Türkçe, Azerbaycanca, Rusça, Almanca, Fransızca, İspanyolca, Portekizce, Çince ve Japoncayı içerir; gerçek dize bazlı kapsam doğrulayıcı tarafından raporlanır.

```bash
python3 tools/validate_i18n.py
```

## Kayıt ve yaşam döngüsü

Yerleşik oyunlar, arka plana geçiş, kapatma ve yeniden başlatma sonrasında tamamlanmamış tahtaları/elleri geri yüklemek için mevcut yaşam döngüsünü ve atomik GameSave hizmetini kullanır. Oyuncu eylemleri birleştirilmiş kontrol noktaları oluşturur. Mevcut istatistikler ve kayıtlar korunur. Bekleyen bir Memory eşleşmezliği geri yükleme sırasında sonuçlandırılır; Reaction Tap ise ölçümlerin adil kalması için etkin zamanlama turlarını geçersiz kılar. Geçersiz/geleceğe ait yerleşik anlık görüntüler üzerine yazılmak yerine korunur. Harici oyunlar kendi durumlarını GameSave üzerinden saklar. Oyun durumu ve uygulama ayarları bilerek farklı konulardır. Ayarlar ana uygulamanın ayar depolamasını kullanabilir; oyun kayıt verileri ise GameSave ve atomik kalıcılık yollarından geçer.

Normal bir değişiklik denetimi optimizasyonunun az önce tamamlanmış bir eylemi kaybettirebileceği durumlarda yaşam döngüsü olayları zorunlu kayıt yollarını kullanır. Bu nedenle arka plana geçiş/kapatma davranışı, görsel bir geri çağrı değil dayanıklılık sınırı olarak ele alınır.

## Ses, dokunsal geri bildirim ve giriş

Normal ve sürüm derlemeleri Qt Multimedia gerektirir. Bilerek başsız hazırlanan derlemeler `LEOMINIGAMES_ENABLE_AUDIO=OFF` ile bunu devre dışı bırakabilir; bu durumda ana uygulama sesin kullanılamadığını bildirir. Dinamik efektler gerektiğinde oluşturulur ve sınırlandırılır.

Android dokunsal geri bildirimi Qt Android bağlamını kullanır ve titreşim yeteneği kullanılamadığında güvenli biçimde başarısız olur.

Klavye girişi, AZ/TR/DE/RU klavye düzenlerinin kendi yinelenen tarama kodu mantığını sabit kodlamasını gerektirmemek için fiziksel WASD işlemesini merkezîleştirir. Ok tuşları mantıksal geri dönüş seçeneği olmaya devam eder. Mobil oyunlar türlerine uygun dokunma/kaydırma/sürükleme denetimleri sunmalıdır.

## Güvenlik modeli

Güvenlik sınırları şunları içerir:

- kanonik kaynak üzerinden yayıncı güveni;
- RCC kimliği/giriş/yol/boyut/özet doğrulaması;
- eski ad alanlarının sınırlandırılması;
- yalıtılmış harici QML motoru;
- kapsamı belirlenmiş Settings/Audio/Logger hizmet arayüzleri;
- yalnızca oturum süresince kullanılan Geliştirici RCC bağlamaları;
- yerel manifestten Native/L3 yetkisi verilmemesi;
- sınırlandırılmış istatistik/başarım/kayıt dosyaları;
- yerel eklenti inceleme/özet denetimleri;
- mobil yerel kod yükleme kısıtlamaları;
- modern harici paketler için açık ağ yeteneği.

Uyumluluk, sınırsız ham ana uygulama QObject erişimini geri getirerek sağlanmaz.

[SECURITY.md](SECURITY.md) ve [BUG_HUNTER_AUDIT.md](BUG_HUNTER_AUDIT.md) dosyalarına bakın.

## Derleme

### Gereksinimler

- CMake 3.21+
- C++20 derleyicisi
- En az Qt 6.8
- Qt Core, Gui, Qml, Quick, QuickControls2, Network ve Svg
- Qt Multimedia isteğe bağlı
- Desteklendiği yerlerde Ninja önerilir

Yerel geliştirme şu anda Qt 6.11.1 ile başarıyla yürütülmektedir. GitHub Actions, mevcut `install-qt-action`/aqt yolunun bu genel ikili dosya deposunda daha güvenilir olması nedeniyle bilerek Qt 6.10.2 kullanır. **Bu bir CI araç tercihi olup LeoMiniGames'in Qt 6.11 desteğinin düşürüldüğü anlamına gelmez.**

### Masaüstü için hızlı derleme

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=ON
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

Platforma özgü ayrıntılar [BUILDING.md](BUILDING.md), [docs/BUILDING.md](docs/BUILDING.md) ve [BUILD_MATRIX.md](BUILD_MATRIX.md) dosyalarında belgelenmiştir.

### Windows kurulum aracı davranışı

QtIFW Setup, Modern başlık logosu ile sayfa listesi görselini üst üste koymak yerine tek bir koyu Classic tarzı sihirbaz kullanır. Mevcut kurulumlar hedef dizin adımından önce tespit edilir ve **Güncelle**, **Onar / Yeniden Kur**, **Değiştir** ve **Kaldır** işlemleri sunulur. Yeni kurulumlarda Masaüstü, Başlat Menüsü ve Bakım Aracı kısayolları ayrı ayrı seçilebilir; Hazır sayfası kurulacak bileşeni/derlemeyi açıkça belirtir.

Windows x86_64, Intel ve AMD işlemciler için ortak bir 64 bit komut kümesi mimarisidir; bu nedenle temel paket her iki üreticiyi de destekler. Daha yeni Intel/AMD CPU'lar için ikinci bir x86_64 AVX2 paketi üretilir; ARM64 ayrı kalır. Qt 6 Windows ana uygulaması, bu yapılandırma resmî olarak desteklenen bir Qt 6 Windows hedefi olmadığı için 32 bit x86 paketi yayımlamaz.

## Güncelleme hizmeti sınırı

Uygulama güncelleme keşfi ve indirmeleri doğrudan GitHub üzerinden değil, `https://leominigames.younglion.xyz` üzerinden çözülür. Arka uç şu anda upstream sağlayıcısı olarak YoungLionOrganization/LeoMiniGames GitHub deposunu kullanır; ancak istemciler sürümlenmiş `leominigames-update-v1` sözleşmesini ve arka uç üzerinden yönlendirilen paket/QtIFW URL'lerini kullanır. Bu yaklaşım, gelecekte R2'ye veya başka bir dağıtım arka ucuna geçişin sunucu tarafında yapılmasını sağlar. [docs/UPDATES.md](docs/UPDATES.md) dosyasına bakın.

## Sürüm paketleri

**Build Release Artifacts**, elle çalıştırılan bir derleme iş akışıdır. Tek başına GitHub Release yayımlamaz; bunun yerine platform paketlerini ve iki dahili birleştirme paketini üretir:

- `release-assets` — doğrulanmış herkese açık Release içeriği;
- `update-repositories` — Bakım Aracı tarafından kullanılan Windows QtIFW depoları.

v0.7.4 herkese açık paket izin listesi 39 dosya içerir: kaynak ZIP'i; altı Windows ZIP/Setup dosyası; üç Linux taşınabilir tarball, üç AppImage, üç Setup.run kurucusu, beş yerel tarball, iki DEB, iki RPM, bir Arch paketi ve iki Flatpak paketi; altı macOS ZIP/DMG dosyası ve beş Android APK'sı. [Linux paket seçeneklerine](docs/LINUX_PACKAGES.md) bakın. AAB'ler, imzasız Apple test paketleri, sağlama toplamı/yasal yan dosyaları ve QtIFW depo dahili dosyaları herkese açık paketlerin dışında tutulur.

Windows paketleme, taşınabilir arşiv oluşturulmadan önce `windeployqt` çalıştırır. QtIFW, kurulu Bakım Aracı'nın daha sonra yayımlanmış güncelleme deposunu kullanabilmesi için hibrit kurucular üretir.

## GitHub Actions

Üç iş akışı sürüm hattını oluşturur:

1. `ci.yml` — otomatik push/PR doğrulaması ve platformlar arası derleme/test kapsamı.
2. `build-artifacts.yml` — tam kaynak kodundan elle paket üretimi; sürümü CMake ve `release/release.json` ile karşılaştırılır.
3. `publish-release.yml` — `validate` ve `publish` kiplerine sahip elle çalıştırılan sürüm kapısı.

Güvenli operatör akışı şöyledir: `main` dalını yeşil duruma getir → `main` üzerinden **Build Release Artifacts** çalıştır → `mode=validate` ile **Publish Release** çalıştır → `mode=publish` ile yeniden çalıştır → GitHub onay isterse `release` Environment dağıtımını onayla. Bir `validate` çalıştırmasının **Publish approved release** adımını **Skipped** göstermesi bilerek böyledir; bu, iş akışının takıldığı anlamına gelmez.

Ön kontrol ile Environment onayı arasında `main` değişirse yayımlama güvenli biçimde durur ve yeni tam SHA üzerinden yeniden başlatılmalıdır.

Tam talimatlar ve sorun giderme [docs/GITHUB_RELEASES.md](docs/GITHUB_RELEASES.md) dosyasındadır. Güncelleme mimarisi [docs/UPDATES.md](docs/UPDATES.md) içinde belgelenmiştir.

## GitHub Actions üzerinde Android imzalama

`.jks`/`.keystore` dosyasını asla depoya commit etmeyin. Şu GitHub Actions depo sırlarını yapılandırın:

```text
ANDROID_KEYSTORE_BASE64
ANDROID_KEY_ALIAS
ANDROID_KEYSTORE_PASSWORD
ANDROID_KEY_PASSWORD
```

İş akışı anahtar deposunu kısıtlı izinlerle çalıştırıcının geçici dizinine çözer, Qt imzalama değişkenlerini dışa aktarır, paketi derler ve ardından geçici çalıştırıcıyı sonlandırır.

Uygulama güncelleme uyumluluğu imza sürekliliği gerektirdiğinde aynı yükleme/dağıtım anahtarını koruyun.

## Kaynak kodu erişilebilir dağıtım

LeoMiniGames ana uygulaması/çekirdeği, [LICENSE](LICENSE) içindeki LeoMiniGames Source-Available Publisher Ecosystem License 1.0 olan **`LicenseRef-LMG-SAPEL-1.0`** kapsamında lisanslanmıştır. Kaynak kodu erişilebilirdir; ancak **OSI Açık Kaynak veya Özgür Yazılım değildir**. Yeniden dağıtım, aynalar, yeniden markalanmış derlemeler ve resmî olmayan sürümler lisans tarafından kısıtlanır.

Depo, izleyici içermeyen/gizlilik odaklı bir Android derleme profilini korur; ancak bu profil resmî bir F-Droid derlemesi değildir. Kaynak kodu erişilebilir mevcut sürümler, resmî F-Droid ana deposuna uygun değildir. [docs/F_DROID_TRANSITION.md](docs/F_DROID_TRANSITION.md) dosyasına bakın.

GPL koşulları altında geçerli biçimde dağıtılmış önceki herkese açık kopyalar, bu kopyalar için daha önce verilmiş hakları korur; yeni lisans bu hakları geriye dönük olarak iptal etmez. [LICENSE_HISTORY.md](LICENSE_HISTORY.md) ve [MIGRATION_FROM_GPL.md](MIGRATION_FROM_GPL.md) dosyalarına bakın.

## Doğrulama ve kalite güvencesi

Statik doğrulayıcılar:

```bash
python3 tools/source_guard.py
python3 tools/validate_project.py
python3 tools/sanity_check.py
python3 tools/security_audit.py
python3 tools/validate_i18n.py
python3 tools/validate_distribution.py
python3 tools/audit_prebuilt_binaries.py
python3 tools/validate_v071.py
```

Qt etkin CTest, RCC uyumluluk fikstürleri dâhil derlenmiş/çalışma zamanı odaklı denetimler ekler. Statik PASS sonucu fiziksel cihaz doğrulaması olarak sunulmaz. Oyuncu/QA raporları kod incelemesini, CI yapılandırmasını ve gerçek donanım testlerini açıkça birbirinden ayırır.

## Depo yapısı

```text
.github/              Actions, issue/PR şablonları, CODEOWNERS
android/              Android paket şablonu/kaynakları
docs/                 mimari/derleme/SDK belgeleri
fastlane/             Android mağaza üstverileri ve görselleri
installer/            Qt Installer Framework yapılandırması
licenses/              SDK ve Yayıncı Paketi lisans materyalleri
mod-sdk/               RCC mod/oyun örnekleri ve SDK kaynakları
plugins/builtin/       yerleşik yerel oyunlar
qml/                   uygulama ve yeniden kullanılabilir QML bileşenleri
resources/             uygulama kaynakları/markalama/ses
src/core/              ana uygulama çalışma zamanı/hizmetleri
src/sdk/               genel yerel SDK sınırı
tests/                 CTest ve uyumluluk fikstürleri
theme-sdk/             tema oluşturma kaynakları
tools/                 doğrulayıcılar ve paketleme araçları
```

## Katkıda bulunma ve lisanslama

LeoMiniGames ana uygulaması/çekirdeği **`LicenseRef-LMG-SAPEL-1.0`** kullanır. Yalnızca açıkça **`LicenseRef-YoungLion-LMG-SDK-1.0`** olarak işaretlenmiş dosyalar ayrı geliştirici SDK lisansını alır. Uygun bağımsız Yayıncı Paketleri kendi kabul edilen lisanslarını, tanınmış bir açık kaynak lisansını veya geçerli olduğu durumlarda **`LicenseRef-YoungLion-Publisher-Package-1.0`** lisansını kullanabilir.

Yayıncı güveni, Resmî/Doğrulanmış durumu ve Native/L3 izni telif hakkı lisansından ayrıdır ve arka uç tarafından yetkilendirilir; paket üstverileri bu izinleri kendiliğinden veremez. YoungLion üzerinden yayımlama ayrıca [docs/YOUNGLION_DEVELOPER_PUBLISHER_TERMS_1.0.md](docs/YOUNGLION_DEVELOPER_PUBLISHER_TERMS_1.0.md) hükümlerine tabidir; Native/L3 için ayrı ek koşullar kullanılır.

Katkılar [CONTRIBUTING.md](CONTRIBUTING.md) ve [CONTRIBUTOR_LICENSE_AGREEMENT.md](CONTRIBUTOR_LICENSE_AGREEMENT.md) belgelerine uygun olmalıdır. Üçüncü taraf/Qt yükümlülükleri ayrıdır; [docs/THIRD_PARTY_NOTICES.md](docs/THIRD_PARTY_NOTICES.md) ve [docs/QT_LGPL_COMPLIANCE.md](docs/QT_LGPL_COMPLIANCE.md) dosyalarına bakın. Güvenlik açısından hassas sorunlar [SECURITY.md](SECURITY.md) yönergelerine göre bildirilmelidir.

## Proje bağlantıları

- Web sitesi: <https://leominigames.younglion.xyz>
- Kaynak kodu: <https://github.com/YoungLionOrganization/LeoMiniGames>
- Sorunlar: <https://github.com/YoungLionOrganization/LeoMiniGames/issues>
- Sürüm belgeleri: [`RELEASES.md`](RELEASES.md)
- Uyumluluk raporu: [`COMPATIBILITY_REPORT.md`](COMPATIBILITY_REPORT.md)

---

LeoMiniGames yalnızca derleme yapan bir başlatıcıdan fazlası olmayı hedefler: amaç, masaüstü ve mobil platformlarda kararlı, modüler, geriye dönük uyumlu ve gerçekten oynanabilir bir ekosistem sunmaktır.

## Lisanslama mimarisi

- **Ana uygulama/çekirdek:** `LicenseRef-LMG-SAPEL-1.0` (`LICENSE`)
- **Açıkça belirtilmiş SDK dosyaları:** `LicenseRef-YoungLion-LMG-SDK-1.0`
- **İsteğe bağlı özel Yayıncı Paketi lisansı:** `LicenseRef-YoungLion-Publisher-Package-1.0`
- **Yayıncı hizmet koşulları:** `docs/YOUNGLION_DEVELOPER_PUBLISHER_TERMS_1.0.md`
- **Native/L3:** `docs/NATIVE_L3_PUBLISHER_ADDENDUM_1.0.md`
- **Geçmiş lisans hakları:** `LICENSE_HISTORY.md` içinde belgelenmiştir; daha önce geçerli biçimde verilmiş GPL hakları geriye dönük olarak iptal edilmez.

Qt ve diğer üçüncü taraf bileşenler kendi lisanslarına tabi olmaya devam eder.
