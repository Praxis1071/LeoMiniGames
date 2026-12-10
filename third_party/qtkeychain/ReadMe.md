QtKeychain
==========

QtKeychain, parolaları ve diğer gizli verileri güvenli biçimde saklamak için kullanılan bir Qt API'sidir. Verilerin nasıl saklandığı platforma bağlıdır:

 * **macOS:** Parolalar macOS Keychain içinde saklanır.

 * **Linux/Unix:** Çalışıyorsa GNOME Keyring kullanılır; aksi durumda QtKeychain, varsa KWallet'i (D-Bus üzerinden) kullanmayı dener. Libsecret (masaüstüne özgü çözümler için yaygın API) de desteklenir.

 * **Windows:** Varsayılan olarak Windows Credential Store kullanılır (Windows 7 veya daha yenisini gerektirir).
   Devre dışı bırakmak için cmake'e `-DUSE_CREDENTIAL_STORE=OFF` parametresini verin. Devre dışı bırakılırsa QtKeychain, parolayı kullanıcının oturum açma kimlik bilgileriyle şifrelemek için Windows API işlevi
   [CryptProtectData](http://msdn.microsoft.com/en-us/library/windows/desktop/aa380261%28v=vs.85%29.aspx "CryptProtectData function")
   kullanır. Şifrelenmiş veri daha sonra QSettings üzerinden kalıcı olarak saklanır.

 * **Android ve iOS:** Parolalar sırasıyla Android keystore sistemi ve iOS keychain içinde saklanır.

Desteklenmeyen ortamlarda QtKeychain hata bildirir. Açıkça istenmediği sürece (`setInsecureFallback( true )`) hiçbir veriyi şifrelenmemiş biçimde saklamaz.

Gereksinimler
------------

QtKeychain 0.12 ve daha yeni sürümler Qt 5 ve Qt 6'yı destekler ve C++11 desteği olan bir derleyici gerektirir. Daha eski sürümler Qt 4 ve Qt 5'i destekler.

Lisans
------

QtKeychain [Değiştirilmiş BSD Lisansı](http://www.gnu.org/licenses/license-list.html#ModifiedBSD) altında sunulur. Ayrıntılar için COPYING dosyasına bakın.