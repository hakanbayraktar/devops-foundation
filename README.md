# DevOps Foundation

DevOps temellerini öğrenmek ve tekrar etmek için PDF, PowerPoint sunumları ve Türkçe HTML eğitim dokümanını bir araya getiren kaynak deposu.

## Eğitim dokümanları

Tüm eğitim dosyaları [`docs/`](docs/) klasöründedir. Dosyaları aşağıdaki bağlantılardan açabilir veya indirebilirsiniz.

| Doküman | Format |
| --- | --- |
| [DevOps kapsamlı eğitim dokümanı](docs/devops.html) | HTML / Türkçe |
| [DevOps Foundation](docs/DevOps_Foundation.pdf) | PDF |
| [DevOps Foundation sunumu](docs/DevOps_Foundation_Sunum.pptx) | PowerPoint |
| [Soru cevaplı özet](docs/Soru_Cevapli__Ozet.pptx) | PowerPoint |
| [DevOps 1](docs/devops-1.pdf) | PDF |
| [DevOps Essential 2](docs/DevOps-Essential-2.pdf) | PDF |
| [DevOps Foundation slaytları](docs/slides%2BDevOps%2BFoundation.pdf) | PDF |
| [DevOps Foundation Latest — dosya adı](docs/923136623-DevOps-Foundation-Latest.pptx) | PowerPoint |
| [DevOps Foundation Student Binder V3.0](docs/DevOps-Foundation-STUDENT-BINDER-V3-0-pdf.pdf) | PDF |
| [DASA DevOps Fundamentals eBook](docs/DASA-DevOps-Fundamentals-FR-1-3-0-eBook-English-en-US.pdf) | PDF / İngilizce |
| [DOFD v3.3 Exam Study Guide — 1 Mart 2021](docs/DOFD-v3.3-English-Exam-Study-Guide_01Mar2021.pdf) | PDF / İngilizce |
| [Faydalı bağlantılar](docs/Faydali_Baglantilar.pdf) | PDF |

**HTML dokümanını görüntüleme:** GitHub HTML dosyasını kaynak kod olarak gösterebilir. Depoyu indirdikten sonra `docs/devops.html` dosyasını tarayıcınızda açabilirsiniz. PDF ve PowerPoint önizlemesi açılmazsa dosyayı indirip ilgili uygulamada görüntüleyebilirsiniz.

Dosya adlarındaki sürüm ve “Latest” ifadeleri kaynak dosyalara aittir; içeriklerin güncelliğini garanti etmez. Özellikle sınav hazırlığında, tarihli dokümanları kullandığınız sınavın güncel müfredatıyla karşılaştırın.

## DevOps Foundation özeti

### DevOps nedir?

DevOps; geliştirme, operasyon ve diğer paydaşların ortak sorumluluk, iş birliği, otomasyon ve sürekli geri bildirimle kullanıcıya değer sunmasını amaçlayan bir çalışma yaklaşımıdır. Hedef, yazılım değişikliklerini güvenilir biçimde ve sürdürülebilir bir akışla kullanıcıya ulaştırmaktır.

### CALMS yaklaşımı

| Boyut | Anlamı | Uygulama örneği |
| --- | --- | --- |
| Culture — Kültür | Ortak hedefler, güven ve paylaşılan sorumluluk | Geliştirme ve operasyonun hizmet kalitesini birlikte sahiplenmesi |
| Automation — Otomasyon | Tekrarlanan işlerin tutarlı biçimde yürütülmesi | Derleme, test ve dağıtım adımlarının otomatik çalışması |
| Lean — Yalınlık | İsrafı ve beklemeyi azaltmak, küçük partilerle çalışmak | Büyük sürümleri küçük ve izlenebilir değişikliklere bölmek |
| Measurement — Ölçüm | Kararları verilerle desteklemek | Teslimat süresini ve değişiklik sonrası hataları izlemek |
| Sharing — Paylaşım | Bilgiyi ve öğrenilen dersleri erişilebilir kılmak | Çalıştırma rehberleri ve olay değerlendirmeleri paylaşmak |

### Akış, geri bildirim ve sürekli öğrenme

- **Akış:** İşin fikirden üretime kadar ilerlemesini görünür kılın; darboğazları, beklemeleri ve aynı anda yürüyen iş miktarını azaltın.
- **Geri bildirim:** Otomatik testler, kod incelemeleri, izleme ve kullanıcı geri bildirimiyle sorunları erken fark edin.
- **Sürekli öğrenme:** Küçük deneyler yapın, sonuçları değerlendirin ve olaylardan çıkan dersleri iyileştirmelere dönüştürün.

### CI/CD kavramları

| Kavram | Açıklama |
| --- | --- |
| Continuous Integration — Sürekli entegrasyon | Kod değişikliklerini sık birleştirmek ve her değişikliği otomatik derleme ve testlerle doğrulamak. |
| Continuous Delivery — Sürekli teslimat | Doğrulanan değişiklikleri üretime dağıtılabilecek durumda tutmak; üretime geçiş onayla başlatılabilir. |
| Continuous Deployment — Sürekli dağıtım | Gerekli kontrolleri geçen değişiklikleri otomatik olarak üretime dağıtmak. |

Örnek bir teslimat akışı:

```text
Kod değişikliği → Kod incelemesi → Derleme → Otomatik testler
→ Güvenlik kontrolleri → Sürüm paketi → Test ortamı → Üretim
→ İzleme ve kullanıcı geri bildirimi → Yeni iyileştirmeler
```

### Temel uygulamalar

- **Sürüm kontrolü:** Kod, yapılandırma ve altyapı tanımlarını değişiklik geçmişiyle yönetin.
- **Infrastructure as Code (IaC):** Altyapıyı incelenebilir, sürümlenebilir tanımlarla oluşturun ve yönetin.
- **Otomatik test:** Birim, entegrasyon ve uçtan uca testlerle değişiklikleri uygun katmanda doğrulayın.
- **Gözlemlenebilirlik:** Metrik, log ve izleri birlikte kullanarak sistemin davranışını ve sorunların nedenlerini anlayın.
- **DevSecOps:** Güvenlik kontrollerini geliştirme ve işletim akışına dahil edin; sırları kaynak kodundan ayrı yönetin.
- **Güvenilirlik:** Hizmet hedeflerini belirleyin; geri alma ve kurtarma süreçlerini uygulayarak doğrulayın.
- **Olaylardan öğrenme:** Kişileri suçlamadan, olayın koşullarını ve sistemde yapılabilecek iyileştirmeleri değerlendirin.

### Başarı nasıl değerlendirilir?

Değişikliklerin kullanıcıya ulaşma süresini, dağıtım sıklığını, başarısız değişiklikleri ve başarısız dağıtımlardan toparlanma süresini izleyin. Bunları hizmet güvenilirliği ve kullanıcıya sağlanan değerle birlikte değerlendirin. Ölçümleri ekiplerin kendi süreçlerini iyileştirmek için kullanın.

### Kısa tekrar soruları

1. **DevOps neden kültürle başlar?** Ortak sorumluluk ve güven, ekiplerin birlikte karar almasını ve sorunları çözmesini sağlar.
2. **Küçük değişiklikler neden yararlıdır?** İnceleme ve doğrulamayı kolaylaştırır; hata durumunda etkilenen değişikliği bulmayı kolaylaştırabilir.
3. **CI ve sürekli teslimat arasındaki fark nedir?** CI değişikliklerin birlikte çalışmasını doğrular; sürekli teslimat değişiklikleri üretime dağıtılabilir durumda tutar.
4. **Otomasyon tek başına yeterli midir?** Otomasyonun faydası ortak hedefler, uygun süreçler ve düzenli geri bildirimle artar.
5. **Bir olay sonrasında ne yapılır?** Hizmet toparlanır, nedenler ve katkıda bulunan koşullar incelenir, iyileştirmeler takip edilir.

## Çalışma önerisi

1. Türkçe HTML dokümanı veya temel sunumla kavramlara giriş yapın.
2. PDF kaynaklarıyla kültür, yalın çalışma, CI/CD ve geri bildirim konularını pekiştirin.
3. Soru cevaplı sunumla tekrar yapın ve eksik kalan konulara dönün.
4. Küçük bir örnek projede sürüm kontrolü, otomatik test, dağıtım ve izlemeyi bir araya getirin.
