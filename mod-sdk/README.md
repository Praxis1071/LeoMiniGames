# Mod SDK — rcc-v1 / ana uygulama API'si 0.7 / uygulama 0.7.3

[Hızlı başlangıç](../docs/sdk/QUICKSTART.md), [API dizini](../docs/sdk/OVERVIEW.md) ve [oluşturulmuş imzalar](../docs/sdk/API_REFERENCE.md) ile başlayın.

- ExampleHelloMod 1.1.0, Audio çağrıları dâhil eski API/manifest davranışını korur.
- ExampleModernMod 1.1.0, API 0.7 / asgari uygulama 0.7.3 sürümünü hedefler. Yaşam döngüsü geçişini/kaydetmeyi, klavye/dokunma eşitliğini, ana uygulama sesini, isteğe bağlı dokunsal geri bildirimi, yerel istatistik/başarımları, canlı tema/dil değişimini ve kısa ekranlarda kaydırılabilir düzeni gösterir.

```sh
python3 tools/sdk/build_package.py mod-sdk/ExampleModernMod --check
python3 tools/sdk/build_package.py mod-sdk/ExampleModernMod --rcc /path/to/Qt6/rcc --output build-sdk/example-modern.rcc
```

Bu komutları depo kök dizininden çalıştırın veya mutlak yollar verin. Örnek sarmalayıcılar herhangi bir çalışma dizininden kendi projelerinin build/ klasörüne derleme yapar ve rcc çalıştırılabilir dosyasının yolunu kabul eder. Yardımcı araç bir RCC ve SHA-256 yan dosyası oluşturur; yayımlama/imzalama/güven yetkisi vermez. Qt 6 rcc kullanın; kanonik mod iç öneki `/` şeklindedir ve ana uygulama tarafından `qrc:/mods/<id>/` konumuna bağlanır.

Başvurulan simge, lisans ve yerel ayar dosyaları dâhil her kaynak `mod.qrc` içinde bulunmalıdır. Harici oyunlar Qt Quick ve bağlam hizmetlerini kullanır; özel LeoMiniGames modülünü içe aktarmaz. Mevcut v0.5/v0.6 RCC dosyalarının 0.7.3 üzerinde çalışması için yeniden paketlenmesi gerekmez. Manifest şeması: [plugin-manifest](../schemas/plugin-manifest.schema.json).

BUILD_TESTING=ON olduğunda ana derleme örnekleri derler ve `ctest --test-dir build -R sdk_examples --output-on-failure` bunları gerçek harici motorda çevrimdışı çalıştırır. Geliştirici Laboratuvarı'na elle içe aktarma, arka uç anahtar doğrulaması gerektirir ve ağ erişimi kapalı kalır. Fiziksel cihaz/codec/dokunma QA çalışmaları ayrıdır.

## Lisanslama

Paket lisansı, geliştirici güveninden/yeteneklerinden ayrıdır. LeoMiniGames ana uygulaması/çekirdeği `LicenseRef-LMG-SAPEL-1.0` kapsamında kaynak kodu erişilebilir olarak sunulur; bu durum bağımsız Yayıncı Paketi koduna otomatik olarak lisans vermez.

Açıkça `LicenseRef-YoungLion-LMG-SDK-1.0` taşıyan dosyalar, `../licenses/YOUNGLION_LMG_SDK_LICENSE_1.0.txt` içindeki özel SDK koşulları altında kullanılabilir. Uygun özel Yayıncı Paketleri `LicenseRef-YoungLion-Publisher-Package-1.0` (`../licenses/YOUNGLION_PACKAGE_LICENSE_1.0.txt`) veya Platform politikası tarafından kabul edilen başka bir paket lisansını kullanabilir.

YoungLion üzerinden yayımlama, ayrıca `../docs/YOUNGLION_DEVELOPER_PUBLISHER_TERMS_1.0.md` tarafından düzenlenir. Native/L3 erişimi ek olarak `../docs/NATIVE_L3_PUBLISHER_ADDENDUM_1.0.md` gerektirir; bir manifest veya telif hakkı lisansı kendi kendine Resmî/Doğrulanmış/Native durumu veremez.