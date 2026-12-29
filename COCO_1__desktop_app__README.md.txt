# COCO Desktop v0.1

COCO Desktop, Windows için yerel çalışan Türkçe bir masaüstü uygulamasıdır. Bu sürüm sohbeti, planları ve araç işlemlerini deneme sağlayıcılarıyla simüle eder. Gerçek dil modeli çıkarımı içermez. Tarayıcı veya bulut hizmeti gerekmez.

## Windows paketi

[COCO.exe](dist-v0.1/COCO/COCO.exe) dosyasını açın. Dağıtırken `dist-v0.1/COCO` klasörünün tamamını birlikte taşıyın. `_internal` klasörü uygulamanın çalışması için gereklidir. Önceki paketler ayrı dizinlerde korunur.

## Kaynaktan kurulum

Windows PowerShell üzerinde proje dizininde aşağıdaki komutları kullanın. Var olan `.venv` ortamınız hazırsa ortam oluşturma adımını atlayın.

```powershell
Set-Location 'C:\Users\pc\Documents\Coco-1\COCO_1'
py -3 -m venv .venv
& ./.venv/Scripts/python.exe -m pip install -r desktop_app/requirements.txt
Set-Location ./desktop_app
& ../.venv/Scripts/python.exe main.py
```

Kurulum komutu Python paketlerini edinmek için ağ bağlantısı gerektirebilir. Uygulamanın normal kullanımı model indirmez ve bulut hizmeti gerektirmez.

## Kullanım

- Yeni Sohbet ile konuşma başlatın. Sohbet Geçmişi bölümünde arama ve Markdown dışa aktarma bulunur. Son mesajı düzenleyebilir veya yanıtı yeniden üretebilirsiniz.
- Düşünme Modu örnek planı gösterir. Tam Erişim, Otonom Karar ve Her Adımda Onay seçenekleri simülasyonun onay akışını değiştirir. Gerçek kaynak erişimi veya izin denetimi sağlamazlar.
- Görevlerim bölümünde görevleri sıralayın, duraklatın, sürdürün veya iptal edin. Acil Durdur etkin ve bekleyen simülasyonları iptal eder. Kuyruk kullanıcı sürdürünce yeniden çalışır.
- Araç Merkezi bellek içi deneme araçlarını sunar. Model düğmesinden standart veya kısa deneme sağlayıcısını seçin.
- Dosya Merkezi üzerinden klasörleri listeleyin ve UTF-8 metinleri düzenleyin. Fark önizlemesi ve sürüm geri yükleme kullanıcı tarafından başlatılır. Dosyalar 2 MB ile sınırlıdır.
- Ayarlar bölümünde görünüm, bildirim, tepsi ve hafıza tercihlerini yönetin. Veriler yerel SQLite veritabanında tutulur. Gizli bilgi girmeyin.

## Doğrulama

```powershell
& ../.venv/Scripts/python.exe -B -m unittest discover -s tests -v
& ../.venv/Scripts/python.exe main.py --smoke-test
```

Tokenizer testlerini proje kökünden çalıştırmak için

```powershell
Set-Location ../tokenizer
& {
    $env:PYTHONDONTWRITEBYTECODE = "1"
    try {
        & ../.venv/Scripts/python.exe -B -m pytest tests -q -p no:cacheprovider
    } finally {
        Remove-Item Env:PYTHONDONTWRITEBYTECODE
    }
}
```

Testler küçük geçici tokenizer örnekleri oluşturur. Yayın doğrulamasında Python bayt kodu yazımı alt süreçlerde de kapatıldı.

## Yeni paket oluşturma

Masaüstü dizininde kullanılmayan çıktı ve derleme dizinleri seçin. Betik var olan dizinleri değiştirmez.

```powershell
./build.ps1 -OutputDirectory dist-v0.1-yeni -BuildDirectory build-v0.1-yeni
```

## Belgeler

- [Yayın ve test raporu](docs/release-v0.1.md)
- [Mimari](docs/architecture.md)
- [Model entegrasyonu](docs/model-integration.md)
- [Yol haritası](docs/roadmap.md)
- [Sohbet ekranı](docs/images/sohbet.png) ve [Araç Merkezi](docs/images/arac-merkezi.png)

## Bilinen sınırlar

Gerçek model çıkarımı, uzun süren görevler için ayrı çalışan ve ajan dosya işlemleri yoktur. İzin seçenekleri yalnızca simülasyondur. Klasör listesi gezinme kolaylığı sağlar ve erişim sınırı oluşturmaz. Projelerim ve Bilgi Kütüphanesi bilgilendirme ekranlarıdır. Windows oturum açılışında otomatik başlatma yapılandırılmaz. Hafıza kayıtları model yanıtlarını etkilemez.
