# PIXORA — Android APK paketleme

Mevcut proje React/Vite değil; tek dosyalık (`index.html`) bir web uygulaması. Bu yüzden derleme aracı gerekmiyor: Capacitor doğrudan bu dosyayı Android WebView içine paketliyor. Tasarım ve özellikler değişmedi.

## Dosyalar
- `index.html` — PIXORA (Türkçe arayüz, Android için dosya kaydetme ve geri tuşu desteği eklendi)
- `package.json` — Capacitor bağımlılıkları
- `capacitor.config.json` — Uygulama adı PIXORA, paket kimliği com.pixora.editor
- `build-apk.yml` — Bulutta APK üreten iş akışı (GitHub’da `.github/workflows/build-apk.yml` yoluna konur)

## Yol A: Sadece telefonla (önerilen, PC gerekmez)
1. github.com’da ücretsiz hesap açın, yeni bir depo (repository) oluşturun.
2. Tarayıcıda “Masaüstü sitesi” seçeneğini açın. **Add file → Upload files** ile `index.html`, `package.json` ve `capacitor.config.json` dosyalarını yükleyin, **Commit** edin.
3. **Add file → Create new file** deyin, dosya adı alanına `.github/workflows/build-apk.yml` yazın (eğik çizgiler klasör oluşturur). `build-apk.yml` içeriğini yapıştırıp commit edin.
4. **Actions** sekmesinde “PIXORA APK” iş akışını açın, gerekirse **Run workflow** düğmesine basın. Yaklaşık 5–10 dakika sürer.
5. Bittiğinde çalıştırmanın sayfasında **Artifacts → PIXORA-APK** dosyasını indirin, zip’ten çıkarın (`app-debug.apk`).
6. APK’ya dokunup kurun. Android “bilinmeyen kaynaklar” izni isterse tarayıcı veya dosya yöneticisi için izin verin.

## Yol B: Bilgisayarda
Node 20 ve JDK 17, Android SDK gerekir.
```
npm install
npm run android:add
npm run android:sync
npm run android:apk
```
APK: `android/app/build/outputs/apk/debug/app-debug.apk`

## Android içinde davranış
- **Görsel içe aktarma:** WebView dosya seçicisi kullanılır, ek izin gerekmez.
- **Kaydetme/dışa aktarma:** Dışa Aktar → Hazırla → **Kaydet / Paylaş**. Dosya önbelleğe yazılır ve Android paylaşım sayfası açılır (Dosyalara kaydet, Drive, Galeri vb.). Tarayıcıdaki `download` bağlantısı WebView’da çalışmadığı için bu yol kullanıldı.
- **Projeler:** IndexedDB ile uygulama içinde saklanır; uygulama arka plana geçince otomatik kaydedilir.
- **Geri tuşu:** Önce diyalog/menü/panel kapanır, sonra ana sayfaya döner.
- Hata ayıklama (debug) APK’sı kendi hata ayıklama anahtarıyla imzalıdır; Play Store için ayrıca imzalı sürüm (release) gerekir.
