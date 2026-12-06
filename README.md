# HDFilmCehennemi CloudStream Deposu

https://www.hdfilmcehennemi.nl için hazırlanmış **CloudStream 3** eklenti deposu.

## Kurulum (CloudStream 3 Uygulaması)

1. CloudStream 3 uygulamasını açın ve **Ayarlar > Eklentiler (Extensions) > Depo Ekle (Add Repository)** yolunu izleyin.
2. **Depo URL'si** alanına aşağıdaki bağlantıyı yapıştırın:
   `https://raw.githubusercontent.com/kullaniciadi/hdfilmcehennemi-cloudstream/builds/repo.json`
3. Eklenti listesinden **HDFilmCehennemi** sağlayıcısını yükleyin.

## GitHub Üzerinden Otomatik Derleme (`.cs3`)

1. Bu klasördeki tüm dosyaları `https://github.com/kullaniciadi/hdfilmcehennemi-cloudstream` deposunun `main` dalına gönderin.
2. GitHub deposunda **Settings > Actions > General > Workflow permissions** bölümünden **Read and write permissions** seçeneğini etkinleştirin.
3. **Actions** sekmesinden `CloudStream Eklenti Derleme` iş akışını çalıştırın; derlenen `HDFilmCehennemi.cs3`, `plugins.json` ve `repo.json` dosyaları otomatik olarak `builds` dalına yayınlanacaktır.

## Alan Adı Güncelleme

Site alan adı değiştiğinde `HDFilmCehennemi/src/main/kotlin/com/hdfilmcehennemi/HDFilmCehennemi.kt` dosyasındaki `mainUrl` satırını güncelleyip `HDFilmCehennemi/build.gradle.kts` dosyasındaki `version` numarasını artırın.
