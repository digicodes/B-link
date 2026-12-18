<p align="center"><a href="README.md">English</a> &nbsp; · &nbsp; <strong>Türkçe</strong> &nbsp; · &nbsp; <a href="README.ru.md">Русский</a></p>

<p align="center">
  <img src="assets/cover-tr.png" alt="DigiCodes B-link · Windows için DPI aşma aracı · Tek EXE, yedi Gate, üç dil" width="100%">
</p>

<p align="center">
  <a href="https://github.com/digicodes/B-link/releases/latest/download/B-link-Windows-x64.zip"><img src="assets/download-tr.png" width="221" alt="Windows x64 için B-link indir"></a>
</p>
<p align="center">
  <a href="https://github.com/digicodes/B-link/releases/latest">Sürüm notları</a> &nbsp; · &nbsp;
  <a href="https://github.com/digicodes/B-link/releases/latest/download/SHA256SUMS.txt">SHA-256</a> &nbsp; · &nbsp;
  <a href="https://buymeacoffee.com/digicodes">Bizi destekleyin</a>
</p>

<p align="center"><a href="https://github.com/digicodes/B-link/releases/download/v1.4.5/B-link-Windows-x86.zip"><strong>Windows 32 bit</strong></a> &nbsp; · &nbsp; <a href="https://github.com/digicodes/B-link/releases/download/v1.4.5/B-link-Linux-amd64-Beta.deb"><strong>Linux 64 bit · Beta</strong></a> &nbsp; · &nbsp; <a href="https://github.com/digicodes/B-link/releases/download/v1.4.5/SHA256SUMS-additional.txt">SHA-256</a></p>

**B-link**, internet sağlayıcınızın derin paket incelemesi (DPI) yoluyla uyguladığı erişim kısıtlamalarına karşı farklı ayarlar denemenizi sağlar. Bir **Gate** seçip **AÇ** düğmesine basarak başlayabilirsiniz. Uygulama bilgisayarınızda çalışır. IP adresinizi gizlemez ve VPN tüneli oluşturmaz.

## Linux beta

64 bit Debian/Ubuntu paketi farklı bir motor kullanır. Gate numaraları Windows ile aynı ayarları ifade etmez. Yerel TCP web trafiğini 80 ve 443 numaralı bağlantı noktalarında işler. UDP ve Discord ses bağlantısı desteklenmez. Yedi Gate, yerel HTTP bağlantısı ve temizlik sanal makinede test edildi. **Gerçek ağlarda ve farklı dağıtımlarda çalışma henüz doğrulanmadı.**

İndirdiğiniz dosyayı `sudo apt install ./B-link-Linux-amd64-Beta.deb` komutuyla kurup uygulamalar menüsünden B-link’i açın. Grafiksel PolicyKit kimlik doğrulama uygulaması ve uyumlu Linux çekirdeği gerekir. [Sürüm notları](https://github.com/digicodes/B-link/releases/tag/v1.4.5)

## İlk kullanım

**32 veya 64 bit Windows**, **.NET Framework 4.8** ve yönetici izni gerekir. B-link ücretsizdir, kurulum gerektirmez.

1. Windows sürümünüze uygun ZIP arşivini çıkarın. İçindeki **B-link.exe** dosyasını çalıştırıp Windows’un yönetici izni isteğini onaylayın.
2. Sağ üstteki dil koduna tıklayıp **Türkçe** seçeneğini belirleyin. İlk denemede **Gate 1** seçiliyken **AÇ** düğmesine basın.
3. Kart yeşile dönünce erişmek istediğiniz siteyi veya uygulamayı yeniden açın. Farklı bir ayar denemek için **KAPAT** düğmesine basın, başka bir **Gate** seçip tekrar **AÇ** düğmesine basın.

<p align="center">
  <img src="B-link-off.png" width="44%" alt="B-link kapalıyken Gate 1 seçili"> &nbsp;
  <img src="B-link-on.png" width="44%" alt="B-link açıkken süre sayacı ve KAPAT düğmesi">
</p>

Yeşil kart, bağlantı motorunun çalıştığını gösterir. Siteye erişimi tarayıcınızdan veya uygulamanızdan kontrol edebilirsiniz. B-link son seçtiğiniz Gate’i ve dili hatırlar.

## YouTube, Discord ve ağ uyumluluğu

YouTube’da ana sayfanın yüklenmesi, videoların da sorunsuz oynayacağı anlamına gelmez. Kısa bir video açıp oynatmayı kontrol edin. Discord’da ise mesajlaşmayı ve bir ses kanalına bağlanmayı ayrı ayrı deneyin.

Windows Gate ayarları Türkiye’deki bağlantılar için hazırlandı. [OONI ve RKS Global’in 2024 raporuna](https://ooni.org/post/2024-russia-report/#social-networks-and-youtube) göre Rusya’da YouTube’a erişim ağdan ağa değişebiliyordu. **B-link henüz Rusya’daki ağlarda test edilmedi.** Sonuç, sağlayıcının kullandığı filtreleme yöntemine bağlıdır.

## Sık sorulan sorular

<details>
<summary><strong>B-link bir VPN mi?</strong></summary>

Hayır. Her Gate, bilgisayarınızda uygulanan bir ayar grubudur. Gate seçerek sunucu veya ülke değiştirmezsiniz. B-link trafiğinizi uzak bir VPN sunucusundan geçirmez, IP adresinizi gizlemez ve ek şifreleme sağlamaz.

</details>

<details>
<summary><strong>Gate seçeneği neden gri görünüyor?</strong></summary>

Önce **KAPAT** düğmesine basın. Ardından kartın altındaki Gate numarasına tıklayarak listeyi açın. B-link’i Windows’un bildirim alanındaki simgesinden de açıp kapatabilirsiniz.

</details>

<details>
<summary><strong>EXE hangi dosyaları nereye çıkarıyor?</strong></summary>

ZIP’te yalnızca **B-link.exe** bulunur. **AÇ** düğmesine bastığınızda uygulama, gereken ağ bileşenlerini `%LOCALAPPDATA%\B-link\Runtime` klasörüne çıkarır. Ağ sürücüsünün çalışması için yönetici izni gerekir. B-link durdurulduğunda geçici dosyaları temizler. Kullanımda kalan dosyaların silinmesini bir sonraki Windows başlangıcına planlar.

</details>

## Geri bildirim ve destek

[Sorun bildirirken](https://github.com/digicodes/B-link/issues/new) Windows sürümünüzü, Gate numarasını, denediğiniz hizmeti ve sonucu yazın. Örneğin “Windows 11’de Gate 2 ile YouTube açılıyor ama videolar başlamıyor.”

B-link işinize yaradıysa [Buy Me a Coffee üzerinden DigiCodes’u destekleyebilir](https://buymeacoffee.com/digicodes) veya projeye yıldız verebilirsiniz.

---

**[DigiCodes](https://github.com/digicodes) · Bileşenler ve lisanslar**  
B-link, [GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI) ve [WinDivert](https://github.com/basil00/WinDivert) kullanır. [Üçüncü taraf bildirimlerini](THIRD-PARTY-NOTICES.txt) inceleyebilirsiniz. Panelin kaynak kodunu ve lisansları dışarı aktarmak için bildirim alanındaki B-link simgesine sağ tıklayıp **Lisanslar ve kaynaklar** seçeneğini açın.
