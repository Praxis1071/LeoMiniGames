# Belgeler

## Kurulum ve kullanım

- [Kurulum kılavuzu](INSTALLATION.md): paket seçimi, Arch/Flatpak, yükseltme, kaldırma ve kullanıcı verileri.
- [Linux paketleri](LINUX_PACKAGES.md): yerel biçimler, taşınabilir kurucu ve yaşam döngüsü doğrulaması.
- [Uygulama güncellemeleri](UPDATES.md): indirme seçimi ve Windows Bakım Aracı.
- [Güncel derleme matrisi](../BUILD_MATRIX.md): araç zincirleri, paket biçimleri ve test sınırları.

## Derleme ve katkıda bulunma

- [Derleme](BUILDING.md), [katkıda bulunma](../CONTRIBUTING.md) ve [güvenlik bildirimleri](../SECURITY.md).
- [SDK genel bakışı](sdk/OVERVIEW.md), [hızlı başlangıç](sdk/QUICKSTART.md) ve [API başvurusu](sdk/API_REFERENCE.md).
- [Sürüm iş akışı](GITHUB_RELEASES.md), [yayımlanmış v0.7.4 notları](../release/notes/v0.7.4.md), [yayımlanmış v0.7.3 notları](../release/notes/v0.7.3.md) ve [uygulama geçmişi](releases/V073_IMPLEMENTATION.md).

- [v0.7.5 geliştirme notları](../release/notes/v0.7.5.md).
- [Linux çalışma zamanı incelemesi](releases/V074_LINUX_RUNTIME.md): tema zamanlaması, görsel codec'leri, temiz paket ortamları ve ses çıkışı.

## Sıradaki çalışmalar

- [Sonraki yama öncelikleri ve paket katmanı hazırlıkları](roadmap/NEXT_PATCHES.md).
- [Qt 6.12 ve HarmonyOS hazırlıkları](roadmap/HARMONYOS.md).
- [Pixel görsel/model biçimi hazırlıkları](roadmap/PIXEL_FORMATS.md).

`releases/` altındaki belgeler ve kök dizindeki denetim raporları, belirtilen tarih/commit anındaki durumu kaydeder. Önceki, tamamlanmamış planlar ve tarihsel hatalar güncel kaynak durumu değildir. Yayımlama kararlarında tam sürüm adayının Actions sonuçlarını, kaynak koduna bağlı paket kanıtlarını ve açıklanmış cihaz testi sınırlarını kullanın; elle QA isteğe bağlıdır ve sunulduğunda sıkı biçimde doğrulanmaya devam eder. `deployment/` klasörü geçmişe ait arka uç referans materyallerini içerir; etkin arka uç ayrı olarak sürdürülür.