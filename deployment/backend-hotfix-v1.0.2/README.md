# LeoMiniGames Hub — cPanel arka ucu v1.0

LeoMiniGames v0.4.0 için yardımcı arka uç/ön yüz.

Hedef ana makine:

```text
https://leominigames.younglion.xyz
```

## cPanel üzerinde bulunanlar

- duyarlı herkese açık mod kataloğu ön yüzü
- özel yayıncı sayfası (`/admin`)
- PHP API'si (`/api/v1`)
- MySQL/MariaDB mod üstverileri
- R2 imzalı yükleme URL'si imzalayıcısı

## cPanel üzerinde BULUNMAYANLAR

Mod paketlerinin kendisi (`.rcc`). Yayıncı tarayıcısı bunları kısa ömürlü, imzalı bir PUT URL'si kullanarak doğrudan Cloudflare R2'ye yükler.

## Kimlik doğrulama modeli

Henüz kullanıcı hesapları yoktur. Herkese açık kullanıcılar salt okunur katalog/indirme bileti erişimine sahiptir. Mod yayımlamak ve devre dışı bırakmak için parola özeti `config/config.php` içinde saklanan tek bir özel Bearer yayıncı belirteci gerekir.

Mod geliştiricilerine yayıncı belirtecini vermeyin. Geliştiriciler SDK ile bir RCC paketi oluşturur; yayıncı ise paketi inceler ve yayımlar.

## API

Herkese açık:

```text
GET /api/v1/health
GET /api/v1/mods
GET /api/v1/mods/{id}
GET /api/v1/mods/{id}/download
```

Özel yayıncı:

```text
POST   /api/v1/admin/upload-url
POST   /api/v1/admin/mods
DELETE /api/v1/admin/mods/{id}
```

İstek/yanıt yükleri için `docs/API.md` dosyasına bakın.

## Gereksinimler

- PHP 8.1+
- PDO + PDO MySQL
- JSON
- OpenSSL
- cURL önerilir (yayımlanmış R2 nesnelerini doğrulamak için kullanılır)
- MySQL/MariaDB
- Apache rewrite desteği
- Cloudflare R2 bucket + S3 kimlik bilgileri

cPanel üzerinde Composer paketi veya Node.js gerekmez.

## Kurulum

`CPANEL_INSTALL.md` dosyasını baştan sona okuyun. `config/config.php` dosyasını oluşturduktan sonra şunu çalıştırın:

```bash
php tools/self_check.php
```

## v1.0.1 R2 tarayıcı yükleme düzeltmesi

İmzalı PUT URL'leri, R2'nin sanal ana makine biçimini kullanır: `https://<bucket>.<account>.r2.cloudflarestorage.com/<key>`. Bu biçim, tarayıcının OPTIONS ön kontrolü sırasında R2'nin bucket'ı çözümlemesini ve bucket CORS politikasını uygulamasını sağlar. Yayıncı açıkça `Content-Type: application/octet-stream` gönderir.