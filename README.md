<img src="gorseller/icon.png" width="96" alt="HitScope for apps">

# HitScope for apps

Mobil uygulamaların analytics eventlerini bilgisayarında canlı gösteren ücretsiz uygulama. Firebase, Adjust, Meta, TikTok ve diğer platformlar tek listede. Mac ve Windows için, Türkçe ve İngilizce.

[English below](#english)

![Event listesi ve ayrıntıları](gorseller/eventler.png)

## İndir

| Bilgisayarın | Dosya |
|---|---|
| Mac, Apple Silicon (M serisi) | [HitScope-for-apps-1.8.6-arm64.dmg](https://github.com/aydinblack/hitscope/releases/download/v1.8.6/HitScope-for-apps-1.8.6-arm64.dmg) |
| Mac, Intel | [HitScope-for-apps-1.8.6-x64.dmg](https://github.com/aydinblack/hitscope/releases/download/v1.8.6/HitScope-for-apps-1.8.6-x64.dmg) |
| Windows, 64 bit | [HitScope-for-apps-1.8.6-x64.exe](https://github.com/aydinblack/hitscope/releases/download/v1.8.6/HitScope-for-apps-1.8.6-x64.exe) |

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
e2b5b48c658720461ef8754de2a5110d52a607201f9f501852a6909899970d4e  HitScope-for-apps-1.8.6-arm64.dmg
54eba61d09d9e0a37ffcdaa9e0a6fd27766c7a70eec994c53f1c6053df33b794  HitScope-for-apps-1.8.6-x64.dmg
ddcd8c0289aeffe611fb3efca67488f7294aacee17f1b1d997fb639c49953f29  HitScope-for-apps-1.8.6-x64.exe
```

## Ne yapar

- Eventleri ve parametreleri canlı listeler
- Eksik ya da hatalı parametreyi, iki kez gönderilen siparişi işaretler
- Aynı işlemin her platforma gidip gitmediğini gösterir
- Adjust token'larını event adına çevirir
- Excel, CSV, Word ve JSON olarak dışa aktarır

iPhone aynı Wi-Fi üzerinden, Android kabloyla, QR kodla kablosuz ya da emülatörle bağlanır. Adımları uygulama gösterir; her sayfanın ne işe yaradığını içindeki **Rehber** sayfası anlatır.

## Bilmen gerekenler

- Yakalanan veriler bilgisayarından çıkmaz. Hesap gerekmez, kullanım verisi toplanmaz.
- Certificate pinning kullanan bağlantılar okunamaz. Android'de Firebase dışındaki platformlar için genelde uygulamanın debug sürümü gerekir.
- Yalnızca test etme yetkin olan uygulamalarda kullan. İşin bitince telefondaki proxy'yi kapat ve sertifikayı kaldır.
- HitScope; Google, Adjust, Meta, TikTok veya diğer platformlarla bağlantılı değildir. Platform adları ve logoları sahiplerine aittir.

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

Captured data stays on your computer. Use HitScope only on apps you are authorised to test. Free to use; it may not be sold or redistributed. HitScope is not affiliated with the platforms it reads; their names and logos belong to their owners.
