**Her yerde Gömülü ve sürekli 7/24 çalışması için tasarlanan bu varyant; chrome 150'nin bloat featurelarını, bellek israflarını, cpu cycle israflarını, gereksiz soyutlamalarını ve daha nicelerini kaldırarak; hızlı ve ultra düşük bellek tüketmeyi hedefler**

**UY protokolünü kullanır.**<br>
**Protokolün başlıca çekirdek özellikleri;**
- Önceden tanımlanmış 3 çalışma modu (XLR8 modu | Nanomech modu | Feedback modu ) + arzuya göre tamamen kişiselleştirilebilir gerçek zamanlı mod ekleme/düzenleme/çalıştırma (Mod = Hızı, CPU cycleını ve belleği yönetebilmenizi ve ayarlayabilmenize olanak tanır)<br>
  **Örneğin, speedometer 3.1 hızını 20 den 30'a çıkmasını ayarlayabilir, bellek tüketimini 400mb'dan 200mb tüketmesini sağlayabilirsin.**
- Yerleşik ML'si, Ai sağlayıcısı ekleme ve yerel llm ekleme destekleriyle beraber; her türlü otomasyon scriptleri yaratmanıza olanak sağlar. (Yerleşik ML, SÜRÜM 1'de eklenecektir.)<br>
  Bunu yapmanın yanı sıra bunu gerçek zamanlı bir şekilde 'Tanımladığınız' modlar arasında geçiş yapma yeteneğine de sahiptir.
- Davranış/Anomali tabanlı bot dedektörleri ve captchaların tamamını %100 başarıyla geçer
- İnteraktif (bulmacalı, görsel seçmeli) CAPTCHA'ları otomatik tespit eder ve ayar aktifse otomatik çözer. Yerel model/API key/Abonelik OAUTH/Direkt Harness bağlama (atıyorum agy harnessını direkt binary olarak çağırıp öyle bağlıyoruz, banlanmıyorsunuz) ile çözümü gerçekleştirir.
- İnsan fare kullanım anatomisi desteği. Bu sayede bot dedektörleri,captchalar ve sizi fare hareketinize göre yargılayan her türlü yerde bot olarak tanımlanılmaktan kaçınırsınız. (Bezier eğrisi veya humancursor vs değildir. Tamamen kendi fare kullanımlarım sonucunda ortaya çıkan durum güdümlü ve istatistiksel olarak olaya göre kendisi otomatik seçen bi algoritma tarifi ile yapılan kendi tarifimiz)
- Yazılımsız, tamamen gerçek donanımsal yerleşik istediğiniz GPU'yu seçme ve onun şekline bürünme desteği [donanım listesi için kahin repomuzda ki voidchrome dizininde ki json'ı okuyun] (O donanımın kaynaklarını kullanmak isteyen bir aktör, sizin gerçek donanımınız neyse max o kadar kullanabilir. Üstünü kullanmak istediğin de out of memory hatası dönecektir)
- Oldukça çok sayıda paralel imleç desteği. (Bu sayede örneğin 10 paralel otomasyon yapıyorsunzu diyelim, 10 otomasyonuzun 10'nunda da ayrı ayrı aynanda imlecinizi kontrol ederek tam otonom emülasyon yapabilirsiniz)
- Yerleşik canlı yayın servis etme yeteneği (Frame-frame servis etmez, direkt canlı yayın olarak servis eder.

**3 çalışma modu;**<br>

**Mod XLR8:** Cycle ve bellek tüketim lagalugalarını bırakıp, bütün kaynakları, optimizeleri ve hileleri tamamen hıza yani performansa kanalize eder.<br>

**Mod Nanomech:** Hız ve bellek tüketim lagalugalarını bırakıp, bütün kaynakları, optimizeleri ve hileleri tamamen CPU cycle'ına yani cycle sayısının azlığına kanalize eder.<br>

**Mod Feedback:** Hız ve Cycle lagalugalarını bırakıp, bütün kaynakları, optimizeleri ve hileleri tamamen Bellek tüketimininin yani bellek kullanımını agresif şekilde minimize etmeye kanalize eder.

> [!CAUTION]
> **Not: Tehdit aktörleri (Savunmacılar), chrome 150'yi tehdit,eski, botların kullandığı sürüm olarak tanımlamadıkça yeni chrome sürümüne geçilmeyecektir yükseltilme yapılmayacaktır.
> Bunu tespit etcek otomatik bi sistemimiz yok, bu yüzden manuel farkedince veya geri bildirimde bulunursanız o zaman değerlendirilecektir.**
