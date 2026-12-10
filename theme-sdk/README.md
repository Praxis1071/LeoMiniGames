# Tema SDK'sı — tema API'si 1 / uygulama 0.7.3

Temalar, oyunlardan ayrı veri içeren RCC paketleridir. [ExampleTheme](ExampleTheme/README.md) 1.2.0, paletin/köşe yarıçapının ve kart yüzeyinin bir bölümünü değiştiren, kalan varsayılanları devralan ve SVG dokusu paketleyen küçük bir Graphite Gold katmanıdır.

```sh
python3 tools/sdk/build_package.py theme-sdk/ExampleTheme --check
python3 tools/sdk/build_package.py theme-sdk/ExampleTheme --rcc /path/to/Qt6/rcc --output build-sdk/example-theme.rcc
```

build_theme.sh/.bat sarmalayıcıları isteğe bağlı Qt 6 rcc yolunu kabul eder ve herhangi bir dizinden çalışır. Paylaşılan yardımcı araç/kaynak doğrulayıcısı depo içindeki tools/sdk dizinindedir; kopyalanmış bağımsız projelerde yolunu kullanın. Çıktı SHA-256 içerir; güven/yayımlama işlemi gerçekleştirilmez.

RCC, `/theme/theme.json` ve isteğe bağlı `/theme/assets/...` yollarını içermelidir. `/theme` qresource önekiyle theme.json/assets/... takma adlarını veya theme/theme.json takma adlarını üreten `/` önekiyle bu düzen sağlanabilir. Tüm varlıkları ekleyin. QML/JS/yerel ikili dosyalar tema değildir. Biçim belgeleri: [THEMING](../docs/THEMING.md); içerik oluşturma şeması: [theme-manifest](../schemas/theme-manifest.schema.json).

Tema Market, katalog paketlerini zaten ana uygulamanın ThemeRuntime bileşeni üzerinden kurar. Yerel entegrasyon `ThemeRuntime.installThemeRcc(path, sha256)`, `applyTheme(id)`, `removeTheme(id)` kullanabilir; bu SDK özel bir yerel içe aktarma düğüdüğünü vaat etmez. Harici bir oyun, kapsamı belirlenmiş GameTheme/ThemeRuntime arayüzü alır ve tema kuramaz/kaldıramaz.

Benzersiz id/name/version, `theme_api_version:1` ve `tokens:{}` kullanın; takma adlar/yüzeyler isteğe bağlıdır. Göreli varlıklar sahibi olan RCC'ye göre çözülür; iç içe kısmi yüzeyler varsayılanları devralır. Korunan metric.unit/ratio/data ilkellerini veya oynanış kurallarını geçersiz kılmayın. Değiştirme öncesinde döngüler/türler/sürümler denetlenir. Yazı tipleri veri olarak kullanılabilir; ancak otomatik yazı tipi kaydı gelecekteki bir çalışmadır.

Hedeflerde uygulama/değiştirme/kaldırma, geri dönüş okunabilirliği, canlı bağlamalar, varlık çözümleme ve uzun/büyük metinleri test edin. Gerçek örnek sdk_examples CTest içinde kurulur/uygulanır. Bu, fiziksel cihazlar için eksiksiz bir kabul testi değildir. [Lisanslama](../LICENSING.md) değişmez: işaretlenmemiş örnek verileri depo koşullarına tabidir; yalnızca açıkça işaretlenmiş SDK dosyaları özel lisans hakkını alır. Bağımsız yayıncı temanız için kabul edilen bir lisans seçin.

v0.7.4 uyumluluk okuyucusu, tanınan eski `/themes/<id>` paketlerindeki doğrudan JSON renklerini/köşe yarıçaplarını uyarlayabilir. Bu paketlerin QML eşlikçilerini hiçbir zaman çalıştırmaz. Yeni paketler kanonik, yalnızca veri içeren düzeni korumalıdır; [uyumluluk sınırlarına](../docs/THEMING.md) bakın.