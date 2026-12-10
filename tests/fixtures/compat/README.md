# Geriye dönük uyumluluk regresyon kümesi

Bu kaynak fikstürleri, LeoMiniGames v0.5.x ve v0.6.x sürümlerinin sunduğu paket/API yüzeylerini modeller. `v0_5_canonical`, `v0_5_legacy_prefix` ve `v0_6_services` kabul edilmeye devam etmelidir; `v0_7_modern` açık API uzlaşmasını sınar; `malicious_legacy_namespace` ise `/mods/<id>` ad alanının dışına çıktığı için reddedilmelidir.

Statik doğrulayıcı Qt olmadan çalışır. Qt etkin bir derleme makinesinde `tools/build_compat_fixtures.sh`, olumlu fikstürleri RCC biçiminde derleyebilir; çalışma zamanı testleri de bunları `RccPackageInspector` üzerinden bağlayabilir.