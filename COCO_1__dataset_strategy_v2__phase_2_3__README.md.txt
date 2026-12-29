# Phase 2.3 — Yerel veri edinimi

Bu sürüm küçük, kontrollü bir edinim hattıdır. Eğitim başlatmaz. İlk parti Wikimedia metinleriyle sınırlıdır. Kaynak koşullarının incelenmesi belge bazında eğitim ve yeniden dağıtım onayı anlamına gelmez.

## Dizinler

- `sources.json` kaynak adreslerini, belge başlıklarını, kaynak kotalarını ve lisans dayanaklarını tutar.
- `state/` ham API yanıtlarını, sürüm adreslerini, SHA256 yan dosyalarını ve aktarılan yanıt gövdesi bayt günlüğünü tutar.
- `batches/batch_005/` son çevrimdışı işlem sonuçlarını içerir. Önceki partiler korunur. İlk partide diyalog çıkarımı eksikti.
- Her partide `processed`, `quarantine`, `license_verified`, `approved_train`, `approved_evaluation`, `rejections` JSONL dosyaları ayrı tutulur. İşlenmiş metin eğitim onayı değildir.

## Çalıştırma

Proje üst dizininde PowerShell ile çalıştırın. Parti numarası daha önce kullanılmamış olmalıdır.

```powershell
& .\COCO_1\.venv\Scripts\python.exe -B -m unittest discover -s .\COCO_1\dataset_strategy_v2\phase_2_3 -p 'test_*.py' -v
& .\COCO_1\.venv\Scripts\python.exe -B .\COCO_1\dataset_strategy_v2\phase_2_3\acquire.py process --batch batch_006
```

`process` ağ kullanmaz. `acquire --batch batch_007 --source KAYNAK_KIMLIGI` yalnızca kayıtlı ve belgeye özgü indirme incelemesi bulunan kaynakları çağırır. `--source` verilmezse tüm kayıtlı kaynaklar değerlendirilir. Yeni indirmeden önce ilgili belgenin `download_review` alanına `approved: true`, `reviewer`, `evidence`, `training_basis` ve `redistribution_basis` girilmelidir. Bunlar gerçek incelemeye dayanmalıdır. İlk parti kaynak koşulları incelenerek alındı, belge düzeyindeki inceleme tamamlanmadığı için karantinadadır. Yeni indirmeler daha sıkı kapıdan geçer.

İncelenmiş metinleri yeniden işlemek için `process --batch batch_008 --reviews inceleme.json` kullanın. JSON nesnesinin anahtarları `doc_id` değerleridir. Her kayıtta `text_sha256`, `reviewer`, `evidence`, `license_verified`, `attribution_checked`, `exceptions_checked` gerekir. Eğitim/değerlendirme onayı ayrıca `decision: "approve"`, `training_allowed: true`, `redistribution_allowed: true`, `privacy_checked: true`, `split: "train"` veya `"evaluation"`, `work_group` ve `source_group` gerektirir. Boş veya tahmini inceleme kayıtları kullanmayın. Aynı eser, kaynak veya bilinen yazar iki bölüme atanamaz. Metin değişirse SHA eşleşmez ve onay geçersiz olur.

## Ölçüm ve sınırlar

Resmî HF tokenizer dosyası SHA256 ile doğrulanır. Özel token eklenmeden sayım yapılır. Metin HTML paragraf ve diyalog öğelerinden çıkarılır. Bu işlem başlık, tablo ve dipnotları dışarıda bırakır. Sayılar kaynak sayfanın tamamını temsil etmez.

Tam kopya kontrolü Phase 2.2 ve release_v6 eğitim, sıkı kaynak-ayrık değerlendirme ve Tatoeba dosyalarına uygulanır. Yakın kopya kontrolü aynı arşivler ve parti üzerinde NFC ve boşluk normalizasyonu sonrası beş sözcüklü Jaccard eşiği 0,85 ile yapılır. Bu yöntem çeviri ve eser eşleşmelerini tek başına bulamaz. İncelemede eser, yazar ve kaynak gruplarını ayrıca belirleyin.

Dil tanıma Türkçe/İngilizce işlev sözcükleriyle sınırlı bir sezgiseldir. Kişisel veri kontrolü de sınırlıdır. Her iki kontrolün yerine kapsamlı belge incelemesi gerekir. CC BY-SA atıf ve paylaşım koşulları ile üçüncü taraf alıntıları ayrı değerlendirilmelidir. Kaynak politikası ve yasal metinler `sources.json` içinde bağlantılıdır.

İndirme sınırı çağrı başına 6 MB, kaynak başına toplam 2 MB, yanıt başına 2 MB'dir. Tamamlanan önbellek yeniden kullanılabilir. Kısmi yanıt yalnızca sunucu doğru HTTP Range yanıtını verirse sürdürülür. Sunucu desteklemiyorsa dosya korunur ve işlem durur. Bayt günlüğü HTTP yanıt gövdelerini sayar, ağ protokolü ek yükünü saymaz. SHA256 yerel bütünlüğü denetler.

90 GB bütçenin 10 GB bölümü ayrılmıştır. Faz dizini için 80 GB kalıcı üst sınır ve diskte 10 GB boş alan denetlenir. Eski proje dosyaları bu fazın kullanımına dahil değildir. İşlenmiş dosyalar ve parti kopyaları da faz kullanımına dahildir.

Bu küçük pilot tüm 150 milyar tokenın sağlanabildiğini göstermez. Hattın bellekte çalışan aday ve çıktı listeleri büyük ölçek için uygun değildir. Büyük kaynaklar eklenmeden önce akışlı işleme, kalıcı dedup dizini, kapsamlı dil ve kişisel veri denetimi, kaynak bazında lisans incelemesi ve depolama dayanıklılık testleri gerekir.
