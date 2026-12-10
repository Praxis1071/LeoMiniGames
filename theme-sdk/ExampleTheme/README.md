# ExampleTheme 1.2.0

Tema API'si 1'i kullanan, 0.7.3 çalışma zamanı için hazırlanmış minimal bir Graphite Gold teması. Küçük belirteç katmanı, yerleşik değerlerin çoğunu bilerek devralır. Kısmi kart gradyanı ve göreli SVG dokusu, geri dönüş davranışını ve paket varlık köklerini gösterir.

Depo kök dizininden `python3 tools/sdk/build_package.py theme-sdk/ExampleTheme --rcc /path/to/Qt6/rcc --output build-sdk/example-theme.rcc` komutunu kullanın veya herhangi bir dizinden build_theme.sh/.bat dosyasını çalıştırın. Bu örnek dizininde çalıştırıldığında yalın Qt komutu da kullanılabilir: `rcc --binary --compress-algo zlib theme.qrc -o ExampleTheme.rcc`.

Tema Market veya yerel ana uygulama entegrasyonu üzerinden kurun; bu paket bir oyun/yerel eklenti değildir. [Tema SDK kılavuzuna](../README.md), [tema biçimine](../../docs/THEMING.md) ve [geliştirici lisanslamasına](../../docs/DEVELOPER_LICENSING.md) bakın. Bu örneği kopyalamak yeni bir lisans hakkı veya güven onayı sağlamaz.