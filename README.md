<img src="gorseller/icon.png" width="96" alt="HitScope for apps">

# HitScope for apps

Mobil uygulamaların analytics eventlerini bilgisayarında canlı gösteren ücretsiz uygulama. Firebase, Adjust, Meta, TikTok ve diğer platformlar tek listede. Mac ve Windows için, Türkçe ve İngilizce.

[English below](#english)

![Event listesi ve ayrıntıları](gorseller/eventler.png)

## İndir

| Bilgisayarın | Dosya |
|---|---|
| Mac, Apple Silicon (M serisi) | [HitScope-for-apps-1.8.3-arm64.dmg](https://github.com/aydinblack/hitscope/releases/download/v1.8.3/HitScope-for-apps-1.8.3-arm64.dmg) |
| Mac, Intel | [HitScope-for-apps-1.8.3-x64.dmg](https://github.com/aydinblack/hitscope/releases/download/v1.8.3/HitScope-for-apps-1.8.3-x64.dmg) |
| Windows, 64 bit | [HitScope-for-apps-1.8.3-x64.exe](https://github.com/aydinblack/hitscope/releases/download/v1.8.3/HitScope-for-apps-1.8.3-x64.exe) |

Hangi Mac'in olduğunu bilmiyorsan: Apple menüsü → **Bu Mac Hakkında**. "Çip" yazıyorsa Apple Silicon, "İşlemci" yazıyorsa Intel. En az macOS 13 gerekir.

Uygulama bilgisayara kurulur; telefonuna uygulama yüklemen gerekmez.

## Mac'te ilk açılış: güvenlik uyarısı

HitScope, Apple'ın ücretli geliştirici programıyla imzalı değil. Bu yüzden macOS ilk açılışta uygulamayı doğrulayamadığını söyler. Bir kez izin vermen yeterli:

1. İndirdiğin `.dmg` dosyasını aç, **HitScope for apps**'i **Applications** klasörüne sürükle.
2. Uygulamayı aç. Uyarı çıkınca **Bitti**'ye bas. "Çöp Sepeti'ne Taşı"yı seçme.
3. **Sistem Ayarları → Gizlilik ve Güvenlik**'e gir, en alttaki **Güvenlik** bölümüne in.
4. HitScope satırının yanındaki **Yine de Aç**'a bas ve Mac parolanla onayla.

"Yine de Aç" görünmüyorsa uygulamayı bir kez daha açmayı dene, sonra aynı ekrana dön.

macOS uygulamanın "hasarlı" olduğunu söylerse Terminal'e şunu yapıştır. Komut, yalnızca bu uygulamanın "internetten indirildi" işaretini kaldırır:

```bash
xattr -dr com.apple.quarantine "/Applications/HitScope for apps.app"
```

macOS yerel ağ izni sorarsa **İzin Ver** de; telefonun bilgisayara bu sayede ulaşır.

## Windows'ta ilk açılış

"Windows kişisel bilgisayarınızı korudu" uyarısı çıkarsa **Ek bilgi → Yine de çalıştır**. Güvenlik duvarı sorarsa özel ağlarda izin ver.

## Dosyayı doğrula (isteğe bağlı)

Mac: `shasum -a 256 dosya-adı` · Windows: `certutil -hashfile dosya-adı SHA256`

```
bcc7f4e11ed3b8b5098ce0a8910971ba3db213aa13cabd79519d10b2219f8faa  HitScope-for-apps-1.8.3-arm64.dmg
3091a4c39be8ac80b66376ed97f1bb02b7107071b37fe9c4baa9485c20ee9723  HitScope-for-apps-1.8.3-x64.dmg
0c8d529145b829ae21c92e63b5a45b562b61827229b25491f79a39cbe83f93a4  HitScope-for-apps-1.8.3-x64.exe
```

## Ne yapar

- Eventleri ve parametreleri canlı listeler
- Eksik ya da hatalı parametreyi, iki kez gönderilen siparişi işaretler
- Aynı işlemin her platforma gidip gitmediğini gösterir
- Adjust token'larını event adına çevirir
- Excel, CSV, Word ve JSON olarak dışa aktarır

iPhone aynı Wi-Fi üzerinden, Android kabloyla, QR kodla kablosuz ya da emülatörle bağlanır. Adımları uygulama gösterir.

## Bilmen gerekenler

- Yakalanan veriler bilgisayarından çıkmaz. Hesap gerekmez, kullanım verisi toplanmaz.
- Certificate pinning kullanan bağlantılar okunamaz. Android'de Firebase dışındaki platformlar için genelde uygulamanın debug sürümü gerekir.
- Yalnızca test etme yetkin olan uygulamalarda kullan. İşin bitince telefondaki proxy'yi kapat ve sertifikayı kaldır.
- HitScope; Google, Adjust, Meta veya TikTok ile bağlantılı değildir.

Ücretsiz kullanılır; kopyalanıp satılamaz, yeniden dağıtılamaz: [LICENSE](LICENSE). Yeni sürümler: [LinkedIn](https://www.linkedin.com/in/aydinblack) · [aydinblack.com](https://aydinblack.com)

---

## English

A free desktop app that shows the analytics events your mobile app sends, live: Firebase, Adjust, Meta, TikTok and more in one list. For Mac and Windows, in English and Turkish. Pick your file in the table above: `arm64.dmg` for Apple Silicon Macs, `x64.dmg` for Intel Macs, `x64.exe` for Windows.

**First launch on a Mac.** HitScope is not signed through Apple's paid developer program, so macOS says it cannot verify the app. You allow it once:

1. Open the `.dmg` and drag **HitScope for apps** to **Applications**.
2. Open the app. When the warning appears, click **Done**, not "Move to Trash".
3. Go to **System Settings → Privacy & Security** and scroll down to **Security**.
4. Click **Open Anyway** next to HitScope and confirm with your Mac password.

If macOS says the app is "damaged", run the `xattr` command above in Terminal. It only removes this app's "downloaded from the internet" mark. If macOS asks for local network access, allow it so your phone can reach the computer.

**First launch on Windows.** If "Windows protected your PC" appears, choose **More info → Run anyway**.

Captured data stays on your computer. Use HitScope only on apps you are authorised to test. Free to use; it may not be sold or redistributed.
