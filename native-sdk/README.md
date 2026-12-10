# Yerel SDK — ABI 1.0

Yerel C++ eklentileri, RCC/QML ana uygulama API'si 0.7'den ayrı olarak [IGamePlugin.h](../src/sdk/IGamePlugin.h) dosyasını kullanır. `info()` kimlik/API/giriş URL'si döndürür; `createGame(parent)`, yerel oyunun QML tarafına `App.currentGame` olarak sunulan ve sahipliği parent nesnesine ait bir QObject döndürür. IID değeri `xyz.younglion.leominigames.IGamePlugin/1.0`, `GamePluginInfo.apiVersion` ise 1'dir. Harici eklentileri özel ana uygulama `BuiltinGame` sınıfından türetmeyin veya genel SDK gibi `lmg_core` bağlantısı kurmayın.

`ExampleNativeGame`, bağımsız olarak derlenebilen bir derleme örneğidir; önceden onaylanmış, dağıtılabilir bir oyun değildir. Başlatıcıyla eşleşen Qt/derleyici/mimari paketini kullanın:

```sh
qt-cmake -S native-sdk/ExampleNativeGame -B build-native-example -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build-native-example
```

BUILD_TESTING=ON olan masaüstü derlemeleri de bu örneği CI içinde derler; ancak yüklemez veya güven yetkisi vermez.

Bu örnek başlatıcı 0.7.3 sürümünü hedefler (`GameSave.hasStoredSlot` ek yardımcısı dâhil). QObject modelini, Qt üstverisini, paketlenmiş QML'i ve kök düzeyindeki kalıcılık/yaşam döngüsü geri çağrılarını gösterir. Yayıncı güven anlık görüntüsü, üretim imzası, otomatik kurucu veya dinamik mobil dağıtım sağlamaz. Dağıtımdan önce [Native API](../docs/sdk/NATIVE_API.md) ve [Güvenilir yerel kod politikası](../docs/TRUSTED_NATIVE.md) belgelerine bakın.

Lisanslama, çalıştırma izninden ayrıdır. Yalnızca SDK lisansıyla açıkça işaretlenmiş dosyalar bu lisans hakkını alır; işaretlenmemiş yeni örnek kaynak kodu deponun [lisans politikasına](../LICENSING.md) tabidir. Bağımsız paketiniz için kabul edilen bir lisans seçip sağlayın. Bir örneği kopyalamak hiçbir zaman Resmî/Doğrulanmış/Native-L3 durumu vermez.