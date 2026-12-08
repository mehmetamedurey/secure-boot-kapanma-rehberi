# Secure Boot’u açtıktan sonra bilgisayar kendiliğinden kapanıyorsa ne yapmalı?

“Secure Boot açınca bilgisayar kapanıyor” diyorsanız ve kapanma Windows masaüstü göründükten birkaç dakika sonra oluyorsa, ilk kontrolü Windows yüklenmeden yapın. Secure Boot (Güvenli Önyükleme), açılışta çalışacak yazılımın dijital imzasını denetler. Aşağıdaki adımlarla aynı güç kaynağında kapanmanın hangi koşullarda tekrarlandığını karşılaştırabilirsiniz.

## 1. Önce BIOS ekranında bekleyin

1. Dizüstünde adaptörü bağlayın ve test boyunca aynı güç kaynağını kullanın. Açık dosyalarınızı kaydedin.
2. Aşağıdaki tabloda modelinizin giriş tuşunu bulun. Bilgisayarı açarken bu tuşla BIOS ayarlarına girin. BIOS (yeni cihazlarda UEFI), donanımı başlatıp Windows’un yüklenmesini sağlayan yerleşik yazılımdır.
3. **Secure Boot açık kalsın.** Hiçbir ayarı değiştirmeden BIOS ana ekranında yaklaşık **10 dakika** bekleyin. Cihaz kapanırsa süreyi ve güç ışıklarının durumunu not edip testi durdurun.

> [!WARNING]
> **BIOS ekranında da kapanıyorsa BIOS güncellemesi başlatmayın.** Özellikle adaptör takılıyken güç ışıkları da sönüyorsa testlere devam etmeyin. Güncelleme sırasında güç kesilirse bilgisayar bir daha açılmayabilir. Gözleminizi üretici desteğine veya yetkili servise iletin.

## 2. Markanıza göre Secure Boot menüsünü bulun

BIOS’ta kapanma olmadıysa aşağıdan cihazınıza bakın. Tuşlar ve menüler modele ve BIOS sürümüne göre değişebilir. İlk sütundaki bağlantılar üreticinin yönergelerine gider. **Şimdilik yalnızca menüyü bulun.**

| Marka veya cihaz | BIOS’a giriş tuşu | Secure Boot menüsünün olası yeri |
| --- | --- | --- |
| [ASUS dizüstü](https://www.asus.com/tr/support/faq/1050047/) | F2’yi basılı tutarak açın | Gerekirse F7 ile Advanced Mode → Security → Secure Boot → Secure Boot Control |
| [ASUS hazır masaüstü](https://www.asus.com/tr/support/faq/1050047/) | F2’yi basılı tutarak açın, bazı eski modellerde Del | Advanced Mode → Boot → Secure Boot → OS Type |
| [ASUS anakartlı toplama PC](https://www.asus.com/tr/support/faq/1049829/) | Del | Advanced Mode → Boot → Secure Boot → OS Type |
| [Dell dizüstü ve masaüstü](https://www.dell.com/support/kbdoc/en-us/000190116/how-to-enable-secure-boot-on-your-dell-device) | F2 | Boot Configuration → Secure Boot |
| [HP ev tipi dizüstü](https://support.hp.com/tr-tr/document/ish_6930252-7044603-16) | Esc, ardından F10 | System Configuration → Boot Options → Secure Boot |
| [HP iş tipi dizüstü ve HP masaüstü](https://support.hp.com/tr-tr/document/ish_6930252-7044603-16) | F10 | Security → Secure Boot Configuration |
| [Lenovo ThinkPad](https://support.lenovo.com/gb/en/solutions/HT509044) | F1 | Security → Secure Boot |
| [Lenovo IdeaPad](https://support.lenovo.com/tr/tr/solutions/ht500207) | [F2 veya Fn+F2](https://support.lenovo.com/tr/tr/solutions/ht500216) | Security → Secure Boot |
| [Acer dizüstü](https://community.acer.com/en/en/kb/articles/88-how-to-enable-or-disable-secure-boot-on-an-acer-notebook) | F2 | Boot, Security veya Authentication → Secure Boot |
| [Acer masaüstü](https://community.acer.com/en/en/kb/articles/87-how-to-enable-or-disable-secure-boot-on-an-acer-desktop) | Del, bazı modellerde F2 | Authentication, Security veya Boot → Secure Boot |
| [MSI anakartlı toplama PC](https://us.msi.com/blog/statement-on-secure-boot) | Del | Settings → Security → Secure Boot veya Security → Secure Boot |
| [Gigabyte anakartlı toplama PC](https://www.gigabyte.com/Support/Consumer/FAQ/4395) | Del | Bazı AM4 ve TRX40 kartlarda Advanced Mode → Boot → Secure Boot |
| [ASRock anakartlı toplama PC](https://www.asrock.com/support/faq.asp?id=531) | F2 | Security → Secure Boot |

**Windows 11 açık kalıyorsa** klavye tuşu yerine **Ayarlar → Sistem → Kurtarma → Gelişmiş başlangıç → Şimdi yeniden başlat** yolunu kullanabilirsiniz. Mavi menüde **Sorun Gider → Gelişmiş seçenekler → UEFI Üretici Yazılımı Ayarları → Yeniden başlat** yolunu izleyin.

## 3. Yalnızca Secure Boot’u geçici olarak kapatın

Şifreleme durumunu henüz kontrol etmediyseniz BIOS’tan değişiklikleri kaydetmeden çıkıp Windows’a dönün.

> [!IMPORTANT]
> **Önce kurtarma anahtarınızı kontrol edin.** BitLocker ve Cihaz Şifrelemesi, diskteki dosyalarınızı şifreleyerek korur. Windows’ta “BitLocker’ı yönet”i arayabilir veya **Ayarlar → Gizlilik ve güvenlik → Cihaz şifrelemesi** sayfasına bakabilirsiniz. Şifreleme açıksa ayarı değiştirmeden önce bu bilgisayara ait **48 haneli kurtarma anahtarını başka bir cihazdan** açabildiğinizi doğrulayın. Kişisel Microsoft hesabınız için [kurtarma anahtarları sayfasını](https://aka.ms/myrecoverykey) kullanın. İş veya okul cihazında kurumunuzun bilgi işlem birimine başvurun. **Anahtarı kimseyle paylaşmayın.** Anahtara erişemiyorsanız veya şifreleme durumundan emin değilseniz bu adımda durun.

1. BIOS’a dönün ve Secure Boot’un mevcut değerini not edin. Ayar griyse, parola istiyorsa veya kendi modelinizin kılavuzunda karşılığı yoksa hiçbir şeyi değiştirmeden çıkın.
2. Yalnızca **Secure Boot → Disabled/Off → Save & Exit** yolunu izleyin. Böylece özelliği kapatır ve değişikliği kaydederek çıkarsınız. Bazı ASUS masaüstü modellerinde bu seçenek **OS Type** adını taşır. Yalnızca modelinizin kılavuzu doğruluyorsa **Other OS** ile kapatın ve başlangıçtaki **Windows UEFI Mode** değerini not edin.
3. **Clear TPM**, **Clear Secure Boot Keys**, **Restore Factory Keys** ve **Legacy/CSM** seçeneklerine dokunmayın. Bunlar güvenlik bilgilerini veya bilgisayarın açılış biçimini değiştirebilir. Secure Boot’u yalnızca karşılaştırma süresince kapalı tutun.

Yeniden açılışta **BitLocker kurtarma ekranı** çıkarsa ekrandaki **anahtar kimliğini** diğer cihazdaki kayıtla eşleştirin. O kayda ait 48 haneli anahtarı yalnızca kendi bilgisayarınızın kurtarma ekranına girin.

## 4. Windows’ta aynı koşullarda deneyin

1. **Win + R** tuşlarına basın, `msinfo32` yazıp Enter’a basın. Açılan **Sistem Bilgisi → Sistem Özeti** ekranında **Güvenli Önyükleme Durumu** satırında **Kapalı** yazdığını doğrulayın. Başka bir değer görüyorsanız sonucu “kapalı” olarak değerlendirmeyin.
2. Aynı güç kaynağıyla masaüstünde **10 dakika** bekleyin. Bu ilk denemede oyun veya donanımı zorlayan bir stres testi çalıştırmayın. Bilgisayar önceden örneğin 20 dakikada kapanıyorsa en az o süreyi esas alın. Kapanma olursa saati ve varsa hata kodunu kaydedin.
3. Açık kalıyorsa çalışmalarınızı kaydedin ve **Başlat → Güç → Kapat** ile bilgisayarı kapatın. Güç düğmesiyle tekrar açıp aynı koşullarda aynı süre boyunca gözlemleyin.

## 5. Secure Boot açınca bilgisayar kapanıyor mu? Test sonuçlarını karşılaştırın

| Gözleminiz | Sonraki adımınız |
| --- | --- |
| BIOS ana ekranında da kapanıyor. | Testi durdurun. Adaptör, güç beslemesi ve soğutmanın kontrolü için servise başvurun. BIOS güncellemesi yapmayın. |
| BIOS’ta açık kalıyor, Windows’ta Secure Boot kapalıyken de kapanıyor. | Saati not edin. Windows’ta “Güvenilirlik geçmişini görüntüle”yi aratıp o saatteki hatalara bakın. Üretici desteğine sonucu bildirin. Kapanmalar sürerken güncelleme başlatmayın. |
| Secure Boot kapalıyken iki denemede de kapanmıyor. | Bu, ayarla ilişkili olabileceğini düşündürür. On dakikalık gözlem tek başına nedeni kanıtlamaz. Modelinizin sürüm notlarına bakın ve koşullar güvenliyse 7. adımda ayar açıkken karşılaştırın. |
| Yalnızca bataryadan ilk açılışta kapanıyor. | Adaptörlü testin bu koşulu sınamadığını unutmayın. Pil doluluğunu ve kapanma anını kaydedin. Üreticinin pil tanılamasını kullanın. Tekrarlanırsa batarya ve güç beslemesi için destek alın. |

Windows’un **Kernel-Power 41** olay kaydı, önceki oturumun düzgün kapanmadığını bildirir. Tek başına kapanmanın nedenini göstermez. **BitLocker kurtarma ekranında** ise bilgisayar açık kalır ve şifreli diskin kilidini açacak anahtarı ister. Bu ekranı fiziksel güç kesintisi olarak değerlendirmeyin.

## 6. Gerekiyorsa BIOS güncellemesini değerlendirin

**Güç kararlı değilse güncellemeyin.** Cihaz yakın zamanda adaptör takılıyken de güç kaybettiyse veya güç ışıkları aniden söndüyse, BIOS’ta 10 dakika açık kalmış olsa bile güncellemeyi erteleyin. Önce üretici desteğine başvurun.

1. **Win + R → `msinfo32` → Sistem Özeti** yolunda **Sistem Modeli** ve **BIOS Sürümü/Tarihi** satırlarını not edin. Hazır dizüstü veya masaüstünde cihazın tam modelini ve gerekiyorsa ürün numarasını üreticinin sayfasıyla eşleştirin.
2. Toplama bilgisayarda **Temel Kart Üreticisi / Temel Kart Ürünü** satırlarına bakın. Anakartın tam modelini ve varsa donanım revizyonunu (örneğin `rev. 1.2`) ürün etiketi, kutu veya üretici belgesiyle doğrulayın. Aynı ada sahip başka bir revizyonun dosyasını kullanmayın.
3. Aşağıdaki resmî yoldan modelinizin **sürüm notlarını** okuyun. Yaşadığınız kapanma, güç yönetimi veya açılış sorunuyla ilgili bir düzeltme var mı kontrol edin. Model veya paket belirsizse güncellemeyi başlatmayın.

| Marka | Resmî güncelleme yolu |
| --- | --- |
| ASUS | Dizüstü veya hazır PC için [MyASUS veya ASUS Destek](https://www.asus.com/tr/support/faq/1008276/) üzerinden modelinizi bulun. Toplama PC’de [ASUS anakartlar için EZ Flash](https://www.asus.com/tr/support/faq/1012815/) kılavuzunu kullanın. |
| Dell | [Dell BIOS güncelleme kılavuzuna](https://www.dell.com/support/kbdoc/en-us/000124211/dell-bios-updates) göre Servis Etiketi veya tam modelle uygun paketi bulun. |
| HP | [HP Yazılım ve Sürücüler](https://support.hp.com/tr-tr/drivers) sayfasında ürünü seçip **BIOS** bölümünü açın. |
| Lenovo | [Lenovo PC Support](https://pcsupport.lenovo.com/) üzerinden tam modelinizi seçin. [Güncelleme kılavuzunda](https://support.lenovo.com/tr/tr/solutions/ht500008) desteklenen modeller için Lenovo Vantage yolu da açıklanır. |
| Acer | [Sürücüler ve Kılavuzlar](https://www.acer.com/tr-tr/support/drivers-and-manuals) sayfasında seri numarası veya SNID ile cihazı bulun, **BIOS/Firmware** bölümüne bakın. |
| MSI anakart | [M-FLASH kılavuzuna](https://www.msi.com/support/technical_details/mb_bios_update) göre tam modelin destek sayfasındaki BIOS dosyasını kullanın. |
| Gigabyte anakart | [Gigabyte Destek](https://www.gigabyte.com/Support) üzerinden tam model ve revizyonun BIOS dosyasını bulun. [Q-Flash kılavuzunu](https://www.gigabyte.com/MicroSite/121/tech_qflash.htm) izleyin. |
| ASRock anakart | Modelin BIOS sayfasında belirtilen yöntemi izleyin. [Instant Flash kılavuzunu](https://www.asrock.com/support/BIOSIG.asp?cat=BIOS) yalnızca modeliniz bu yöntemi destekliyorsa kullanın. |

**Güncellemeden önce** önemli dosyalarınızı yedekleyin. Şifreleme açıksa kurtarma anahtarına başka bir cihazdan erişimi tekrar kontrol edin. Üreticinin ve [Microsoft’un BitLocker yönergelerine](https://learn.microsoft.com/en-us/troubleshoot/windows-client/windows-security/suspend-bitlocker-protection-non-Microsoft-updates) göre gerekirse **Korumayı askıya al** seçeneğini kullanın. Bunun için diskin şifresini çözmeniz gerekmez.

Üreticinin güç talimatlarını izleyin. Dizüstünde adaptörü takın ve üreticinin istediği pil doluluğunu sağlayın. Güncelleme sürerken cihazı kapatmayın, adaptörü veya güncelleme için kullanılan USB belleği çıkarmayın.

## 7. Secure Boot’u yeniden açıp sonucu doğrulayın

1. Güncelleme yaptıysanız önce Windows’un güncel BIOS ile düzgün açıldığını ve `msinfo32` içinde beklediğiniz **BIOS Sürümü/Tarihi** değerinin göründüğünü kontrol edin. Açılmıyorsa yeni ayar değişiklikleri yapmadan üretici desteğine başvurun.
2. Kurtarma anahtarınız erişilebilir durumdayken BIOS’a dönün. Kapalıysa yalnızca **Secure Boot → Enabled/On → Save & Exit** yoluyla yeniden açın. ASUS modelinizde 3. adımda OS Type kullandıysanız başlangıçtaki **Windows UEFI Mode** değerine dönün.
3. Windows’ta `msinfo32` açın ve **Güvenli Önyükleme Durumu → Açık** olduğunu doğrulayın. BitLocker’ı askıya aldıysanız **BitLocker’ı yönet** ekranında korumanın yeniden etkin olduğunu kontrol edin. Hâlâ askıdaysa **Korumayı sürdür** seçeneğini kullanın.
4. Sonucu ilk kapanmanın koşuluyla karşılaştırın. İlk sorun bataryadan ilk açılıştaysa ve güç kararlıysa, dosyalarınızı kaydettikten sonra aynı pil koşulunda kapatıp yeniden açın. İlk sorun adaptörle ve belirli bir süre sonra oluştuysa aynı kaynağı ve süreyi kullanın.

Kapanma tekrarlanırsa testleri durdurun. Üretici desteğine tam modeli, BIOS sürümünü ve **kendi ölçtüğünüz süreleri** bildirin. Örneğin “Adaptör takılıyken BIOS’ta 10 dakika açık kaldı. Secure Boot açıkken Windows’ta 2 dakika sonra kapandı. Kapalıyken aynı adaptörle iki açılışta da 10 dakika açık kaldı” şeklinde bir tarif, hangi koşulda kapanma yaşadığınızı gösterir.

## Resmî kaynaklar

- [Microsoft Desteği — Windows 11 ve Güvenli Önyükleme](https://support.microsoft.com/tr-tr/windows/security/devicesecurity/windows-11-and-secure-boot)
- [Microsoft Learn — Beklenmedik kapanmalarda Kernel-Power 41 kaydını yorumlama](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/event-id-41-restart)
- [Microsoft Learn — Üretici güncellemelerinde BitLocker korumasını askıya alma ve sürdürme](https://learn.microsoft.com/en-us/troubleshoot/windows-client/windows-security/suspend-bitlocker-protection-non-Microsoft-updates)

**Hazırlayan:** [Mehmet Amed Ürey](https://github.com/mehmetamedurey)
