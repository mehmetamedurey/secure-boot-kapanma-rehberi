# Secure Boot’u açtıktan sonra bilgisayar kendiliğinden kapanıyorsa

Secure Boot’u etkinleştirdikten sonra bilgisayarınız Windows’a giriyor ama birkaç dakika içinde kapanıyorsa, aşağıdaki adımlarla kapanmanın hangi koşulda tekrarlandığını kontrol edebilirsiniz. Rehber dizüstü ve masaüstü bilgisayarlar için geçerlidir. BIOS menülerinin adları modele göre değişebilir.

> [!WARNING]
> Bilgisayar BIOS ekranında da kendiliğinden kapanıyorsa veya adaptör takılıyken güç ışıkları aniden sönüyorsa **BIOS güncellemesi başlatmayın**. Güncelleme sırasında güç kesilirse bilgisayar açılmayabilir. Önce güç bağlantısını ve donanımı teknik serviste kontrol ettirin.

## 1. BIOS’a girin ve hiçbir ayarı değiştirmeden bekleyin

Dizüstü kullanıyorsanız adaptörü takın. Bilgisayarı açarken aşağıdaki tabloda belirtilen tuşla BIOS’a girin. İlk testte **Secure Boot açık kalsın**.

| Bilgisayar | BIOS’a giriş | Secure Boot menüsü genellikle nerede? |
|---|---|---|
| ASUS dizüstü | Açarken `F2` tuşunu basılı tutun | Gerekirse `F7` → `Security` → `Secure Boot` |
| Dell | Dell logosunda `F2` tuşuna birkaç kez basın | `Boot Configuration` → `Secure Boot` |
| HP | Açarken `Esc`, ardından `F10` | `Boot Options` veya `Security` → `Secure Boot Configuration` |
| Lenovo ThinkPad | Lenovo logosunda `F1` | `Security` → `Secure Boot` |
| Lenovo IdeaPad | `F2` veya `Fn + F2` | Modele göre `Security` veya `Boot` |
| Acer | Dizüstünde `F2`, masaüstünde genellikle `Delete` | `Boot` veya `Security` → `Secure Boot` |
| MSI anakartlı toplama PC | `Delete` | Bazı modellerde `Settings` → `Advanced` → `Windows OS Configuration` |
| Gigabyte anakartlı toplama PC | `Delete` | Genellikle `Advanced Mode` → `Boot` → `Secure Boot` |

**Markanız listede yoksa** ve Windows açık kalıyorsa Windows 11’de `Ayarlar → Sistem → Kurtarma → Gelişmiş başlangıç → Şimdi yeniden başlat` yolunu kullanın. Sonraki ekranda `Sorun Gider → Gelişmiş seçenekler → UEFI Üretici Yazılımı Ayarları` seçeneğini açın.

BIOS’un ana ekranında **yaklaşık 10 dakika bekleyin**.

- **Bilgisayar burada kapanırsa** Windows henüz yüklenmeden belirti tekrarlanmış demektir. Testi burada durdurun. Özellikle güç kesiliyorsa BIOS güncellemesi denemeyin.
- **Bilgisayar açık kalırsa** ikinci adıma geçin. Bu gözlem, Windows açıldıktan sonraki davranışla karşılaştırma yapmanızı sağlar.

## 2. Yalnızca Secure Boot’u geçici olarak kapatın

> [!IMPORTANT]
> BitLocker veya Cihaz Şifrelemesi açıksa BIOS ayarını değiştirmeden önce kurtarma anahtarınıza başka bir cihazdan erişebildiğinizi doğrulayın. Kişisel bilgisayar için [Microsoft kurtarma anahtarları sayfasını](https://aka.ms/myrecoverykey) kullanabilirsiniz. Anahtarınıza erişemiyorsanız ayarı değiştirmeden durun.

1. BIOS’ta `Secure Boot`, `Secure Boot Control` veya `Enable Secure Boot` seçeneğini bulun.
2. Ayarı `Disabled` ya da `Off` konumuna alın.
3. `Save & Exit` ile kaydedip çıkın. Bilgisayar yeniden başlayacaktır.

Bu karşılaştırmada başka bir ayarı değiştirmeyin. `Key Management` menüsündeki anahtarları silmeyin, fabrika anahtarlarını yüklemeyin, TPM’yi temizlemeyin ve `Legacy/CSM` ayarına dokunmayın. Secure Boot seçeneği griyse tam modelinizin kılavuzuna bakın.

**Mavi BitLocker ekranı çıkarsa** ekrandaki anahtar kimliğiyle eşleşen 48 haneli kurtarma anahtarını girin. Bu ekranın gelmesi, bilgisayarın daha önce neden aniden kapandığını açıklamaz.

## 3. Windows’ta 10 dakika bekleyip kapalı durumdan yeniden açın

1. Windows açıldığında `Win + R` tuşlarına basın, `msinfo32` yazın ve Enter’a basın.
2. **Güvenli Önyükleme Durumu** satırında **Kapalı** yazdığını doğrulayın.
3. Aynı adaptör bağlıyken masaüstünde **10 dakika bekleyin**. İlk denemede oyun veya stres testi açmayın. Daha önce kapanma genellikle 15–20 dakika sonra oluyorsa gözlemi o süreye uzatın.
4. Bilgisayar açık kaldıysa çalışmalarınızı kaydedin. Windows’tan **Kapat**’ı seçin. Tamamen kapandıktan sonra güç düğmesine bir kez basın ve önceki kapanmanın tekrar edip etmediğini gözlemleyin.

| Gözlem | Sonraki adım |
|---|---|
| Secure Boot açıkken her açılışta birkaç dakika içinde kapanıyordu. Kapalıyken aynı koşullarda açık kaldı. | Ayarla kapanma arasında bağlantı olabilir. Mevcut BIOS sürümünü ve üreticinin sürüm notlarını kontrol edin. Tek başarılı test kesin neden göstermez. |
| Secure Boot kapalıyken de kapandı. | Kapanma bu ayardan bağımsız olarak da gerçekleşebiliyor. BIOS güncellemesini erteleyin. Güç kaynağını, kapanma saatini ve varsa ekrandaki hata kodunu not edin. |
| Adaptörle açılıyor, yalnızca bataryadan ilk açılışta sorun çıkıyor. | Bu ayrıntıyı kaydedin. Adaptörle geçirilen 10 dakika, bataryadan açılıştaki sorunun düzeldiğini göstermez. Güç ışığı yeniden sönüyorsa denemeyi zorlamayın. |

Windows Olay Görüntüleyicisi’nde `Kernel-Power 41` görürseniz bunu tek başına arıza teşhisi olarak değerlendirmeyin. Bu kayıt, önceki oturumun düzgün kapanmadığını bildirir.

## 4. Gerekliyse modelinize uygun BIOS güncellemesini değerlendirin

`msinfo32` ekranında **Sistem Modeli** ve **BIOS Sürümü/Tarihi** satırlarını not edin. Hazır marka bilgisayarda cihazın tam modelini, toplama masaüstünde anakartın tam modelini ve varsa donanım revizyonunu esas alın.

| Marka | Resmî güncelleme yolu |
|---|---|
| ASUS dizüstü | [MyASUS veya ASUS destek sayfası](https://www.asus.com/support/faq/1008276/) |
| Dell | [SupportAssist veya Dell Drivers & Downloads](https://www.dell.com/support/kbdoc/en-us/000124211/dell-bios-updates) |
| HP | [HP Yazılım ve Sürücü İndirmeleri](https://support.hp.com/drivers) → ürün numarası → `BIOS` |
| Lenovo | Lenovo Vantage → `System Update` veya [Lenovo PC Support](https://pcsupport.lenovo.com/) |
| Acer | [Acer Drivers and Manuals](https://www.acer.com/support/drivers-and-manuals) → tam model → `BIOS/Firmware` |
| MSI anakart | Tam modele ait dosya ve [M-FLASH rehberi](https://www.msi.com/support/technical_details/MB_BIOS_Update) |
| Gigabyte anakart | [Gigabyte destek sayfası](https://www.gigabyte.com/Support) → anakart modeli ve revizyonu → `BIOS` → `Q-Flash` |
| ASRock anakart | Tam modele ait dosya ve [ASRock BIOS güncelleme rehberi](https://www.asrock.com/support/BIOSIG.asp?cat=BIOS) |

Sürüm notlarında açılış, güç yönetimi veya sistem kararlılığıyla ilgili bir düzeltme olup olmadığına bakın. **Daha yeni bir sürüm bulunması, kapanmayı kesin olarak çözeceği anlamına gelmez.**

Güncelleme yapacaksanız önemli dosyalarınızı yedekleyin, BitLocker kurtarma anahtarınızı hazır bulundurun ve üreticinin korumayı geçici olarak askıya alma talimatını izleyin. Dizüstünde adaptörü bağlı tutun. BIOS yazılırken güç düğmesine basmayın veya cihazın elektriğini kesmeyin. Cihaz yakın zamanda adaptör bağlıyken de güç kaybettiyse, 10 dakikalık testi geçmiş olsa bile güncellemeyi erteleyin.

## 5. Secure Boot’u yeniden açıp sonucu doğrulayın

Güncelleme yaptıysanız **önce Windows’un normal açıldığını** görün. `msinfo32` üzerinden yeni BIOS sürümünü ve Secure Boot durumunu kontrol edin. Secure Boot hâlâ kapalıysa ve bilgisayar kararlı çalışıyorsa BIOS’a girip yalnızca bu ayarı `Enabled` yapın. Kaydedip çıkın.

Windows açıldığında son kontrolü yapın:

- [ ] `msinfo32` ekranında **Güvenli Önyükleme Durumu → Açık** görünüyor.
- [ ] Bilgisayar, daha önce kapandığı süreyi aynı koşullarda kapanmadan geçirdi.
- [ ] Kapalı durumdan yeniden açılışta ilk belirti tekrarlanmadı.
- [ ] BitLocker geçici olarak askıya alındıysa koruma yeniden etkin.

Kapanma tekrarlanırsa aynı denemeyi defalarca yapmayın. Teknik desteğe **tam modeli, BIOS sürümünü, Secure Boot açık ve kapalıyken ne olduğunu, güç kaynağını ve kapanmaya kadar geçen süreyi** bildirin. “BIOS ekranında 10 dakika açık kalıyor, Windows’ta Secure Boot açıkken iki dakika içinde kapanıyor, kapalıyken aynı koşulda kapanmıyor” gibi bir gözlem, sorunun hangi aşamada araştırılması gerektiğini açıkça gösterir.
