# Plise Kesim Programı

**Plise ve sineklik üretiminde kesim ölçüsünü ve maliyeti hesaplayan, Excel dosyasından lisansla satılabilecek bir ürüne dönüşen program.**

![Electron](https://img.shields.io/badge/Electron-28-47848F?logo=electron&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-MySQL-777BB4?logo=php&logoColor=white)

https://github.com/user-attachments/assets/daed99a6-d8fb-43a6-85b4-ff62bafe71d1

Tanıtım filmi: 1 dk 25 sn, sesli · [filmi indir](assets/tanitim.mp4?raw=true) · [altyazı](assets/tanitim-altyazi.srt)

**Durum:** Tamamlandı, son sürüm 1.9.7. Kaynak kodu kapalı, bu sayfa projeyi anlatıyor.

## Sorun

Firma kesim hesaplarını Excel'de yapıyordu ve bu hesabı yurt içine ve yurt dışına lisansla satmak istiyordu. Excel dosyasını satmak ise formülleri de vermek demekti.

## Çözüm: üç adımda bugünkü hâli

1. **C# sürümü.** Hesabı programa çevirdim, bilgisayarın parçalarından üretilen bir kimlikle lisans ekledim. Ama C# programının içi kolay açılıyordu, formüller de lisans denetimi de programın yanındaydı.
2. **Electron sürümü.** Arayüzü yeniledim. Electron'un da açılabildiğini görünce korumayı yalnızca programa bırakmanın yetmeyeceğini anladım.
3. **Sunucu.** Formülleri ve lisans denetimini sunucuya taşıdım, program bunları API ile alıyor. Program dosyaları açılsa bile formüller içinden çıkmıyor.

Kullanıcı en ve boyu giriyor, seçtiği ürünün bütün kesim ölçülerini tek satırda alıyor. Maliyeti kendi malzeme fiyatlarıyla hesaplayıp sonucu PDF olarak verebiliyor.

## Firmaya ne kattı

- Excel'deki hesap, formülleri vermeden satılabilecek bir ürüne dönüştü.
- Lisans anahtarı ilk açıldığı bilgisayara bağlanıyor, başka bilgisayarda çalışmıyor.
- Formül değişince ya da yeni ürün eklenince programı yeniden kurmak gerekmiyor.
- Sürüm ve duyurular aynı sunucudan gidiyor.

## Nasıl çalışıyor

```mermaid
flowchart LR
    Y["Yönetim paneli<br/>ürün, formül, lisans"] --> S[("Sunucu<br/>PHP, MySQL")]
    S -->|"ürün tanımı ve formüller"| P["Masaüstü programı<br/>Electron, Next.js"]
    P -->|"lisans anahtarı ve cihaz kimliği"| S
    P --> R["PDF raporu<br/>C# modülü"]
```

## Öne çıkan teknik kararlar

- **Ürün koda değil veriye yazıldı.** İlk sürümde her ürün ayrı bir C# sınıfıydı ve yeni ürün yeni sürüm demekti. Şimdi giriş alanları, sonuç sütunları ve formüller sunucuda tanımlı; ekran bu tanıma göre kuruluyor.
- **Malzeme fiyatları kullanıcıda kalıyor.** Herkesin alış fiyatı farklı olduğu için fiyatlar o bilgisayarda saklanıyor.
- **Diller sunucudan geliyor.** Program Türkçe ve İngilizce çalışıyor.

## Teknolojiler

| Alan | Kullanılanlar |
|---|---|
| Masaüstü | Electron 28, Next.js 14, React 18 |
| Sunucu ve yönetim paneli | PHP, MySQL |
| PDF modülü | C# |
| İlk sürüm | C#, WinForms, SQLite |

## Ekranlar

![Kesim hesabı yapılabilen ürünlerin listesi](assets/urunler.png)

Ürün listesi sunucudan geliyor.

| | |
|---|---|
| ![En ve boydan hesaplanan kasa, kanat, tül ve ip ölçüleri](assets/kesim-olculeri.png) Kesim ölçüleri | ![Ölçü ve malzeme fiyatından hesaplanan maliyet tablosu](assets/maliyet.png) Maliyet |

Görsellerdeki ve filmdeki ölçü, fiyat ve formül sonuçları örnek veri, firmanın gerçek değerleri değil.

## Rolüm

Programın bütün sürümlerini, sunucusunu ve yönetim panelini uzaktan çalışarak geliştirdim.

Kod bir firmaya ait olduğu için açık değil. Teknik görüşmede programı ve kararlarımı ekran paylaşarak anlatabilirim.

[LinkedIn](https://linkedin.com/in/furkan-karapinar) · [furkankarapinar.2003@gmail.com](mailto:furkankarapinar.2003@gmail.com) · [Diğer projelerim](https://github.com/furkan-karapinar)

<details>
<summary>English summary</summary>

A desktop program that calculates cutting sizes and costs for pleated insect screens. The company used an Excel sheet and wanted to sell the calculation under licence without giving away its formulas. The first version was C# with a machine-bound licence; because desktop code can be opened, I rebuilt it with Electron and moved both the formulas and the licence check to a server. New products and formula changes no longer need a new installation. Electron, Next.js, PHP, MySQL. The source code is private.
</details>

<sub>Filmin seslendirmesi yapay sesle (XTTS-v2) üretildi. [Ses modelinin lisansı](https://huggingface.co/coqui/XTTS-v2/blob/main/LICENSE.txt)</sub>
