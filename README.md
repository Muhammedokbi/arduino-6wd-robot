# 6 tekerlekli Arduino robot

![Robotun genel görünümü](Genel_Fotograflar/00_foto_1_genel.png)

6 sarı TT motorla yürüyen, süspansiyonsuz, 4 eksenli kollu ve kıskaçlı robot. HuskyLens şerit takibi için yere, ESP32-CAM ileriye bakar. Kablolar gövdenin ve kolun içinden geçer.

- Şase 245 mm, tekerleklerle genişlik 188 mm, tekerlek çapı 65 mm
- 34 çeşit parça, toplam 55 baskı
- Her `.stl` dosyasının yanında aynı adlı fotoğrafı var; `_x6` altı adet basılacağını gösterir

> Tasarım bilgisayarda çakışma, vida hizası, denge ve tork açısından kontrol edildi. Bütün robot henüz gerçekte kurulmadı.

| Arkadan | Önden | Kameralar |
|---|---|---|
| ![](Genel_Fotograflar/00_foto_2_arka.png) | ![](Genel_Fotograflar/00_foto_3_on.png) | ![](Genel_Fotograflar/00_foto_4_esp.png) |

| Parçalara ayrılmış | Kablo yolu |
|---|---|
| ![](Genel_Fotograflar/00_foto_5_ayrik.png) | ![](Genel_Fotograflar/00_foto_6_kablo.png) |

## Klasörler

| Klasör | İçinde ne var |
|---|---|
| [1_Sase_ve_Tekerlekler](1_Sase_ve_Tekerlekler) | raylar, plakalar, güverteler, jant, lastik |
| [2_Kapaklar_ve_Kameralar](2_Kapaklar_ve_Kameralar) | kapaklar, HuskyLens ve ESP32-CAM tutucuları |
| [3_Kol](3_Kol) | döner taban, üst kol, ön kol |
| [4_Kiskac](4_Kiskac) | kıskaç gövdesi, dişliler, parmaklar |
| [Genel_Fotograflar](Genel_Fotograflar) | robotun genel görünümleri |
| [Montaj_Defteri.pdf](Montaj_Defteri.pdf) | adım adım montaj |

## Önce bunu bas

`yan_ray_sol_x1.stl` tek başına basılıp bir sarı motorla denenmeli. Vida deliklerinin mile uzaklığı 20,5 mm varsayıldı; delikler yarıklı olduğu için yaklaşık 1,5 mm sapmayı karşılar. MG996R'nin flans yüksekliği ile HuskyLens ve ESP32-CAM kartlarının ölçüleri de markaya göre değişebilir.

## Montaj

[Montaj_Defteri.pdf](Montaj_Defteri.pdf): 48 sayfa, 41 adım. Bütün parçalar, vidalar, kablo bağlantısı ve ilk deneme sırayla ve fotoğraflı.

İki parçanın dosyası sonradan düzeltildi:

- `yan_ray_sol`, `yan_ray_sag`: ilk sürümde M3 somun yuvası yanlış yöndeydi, somun 0,4-0,6 mm kaçık kalıyordu. İlk sürümü basılmış raylar için çözüm defterin 4. adımında.
- `doner_taban`: omuz servosunun ve pivotun somunları için yuva eklendi. Eski sürümde servo takılınca bu somunlara erişilemiyordu.

## Baskı ayarları

- PLA+ veya PETG, 0,2 mm katman, 4 duvar, %25 dolgu. `lastik` için TPU.
- Birim mm, ölçek %100. Parçalar tablaya doğru yüzüyle yatırılmıştır.
- 220 × 220 mm tabla yeter; yan raylar ve yan kapaklar çapraz konur.
- Destek: `doner_taban`, `on_kol_kablo_kanali`, `huskylens_ayak`.
- Hazır 65 mm TT motor tekerleği kullanılırsa `jant` ve `lastik` basılmaz.

## Parçalar

### Şase ve tekerlekler

| Fotoğraf | Dosya | Ölçü (mm) | Adet |
|---|---|---|---|
| <img src="1_Sase_ve_Tekerlekler/yan_ray_sol_x1.png" width="180"> | [yan_ray_sol_x1.stl](1_Sase_ve_Tekerlekler/yan_ray_sol_x1.stl) | 245 × 28 × 13 | 1 |
| <img src="1_Sase_ve_Tekerlekler/yan_ray_sag_x1.png" width="180"> | [yan_ray_sag_x1.stl](1_Sase_ve_Tekerlekler/yan_ray_sag_x1.stl) | 245 × 28 × 13 | 1 |
| <img src="1_Sase_ve_Tekerlekler/alt_plaka_on_x1.png" width="180"> | [alt_plaka_on_x1.stl](1_Sase_ve_Tekerlekler/alt_plaka_on_x1.stl) | 121 × 81 × 3 | 1 |
| <img src="1_Sase_ve_Tekerlekler/alt_plaka_arka_x1.png" width="180"> | [alt_plaka_arka_x1.stl](1_Sase_ve_Tekerlekler/alt_plaka_arka_x1.stl) | 121 × 81 × 3 | 1 |
| <img src="1_Sase_ve_Tekerlekler/ust_guverte_on_x1.png" width="180"> | [ust_guverte_on_x1.stl](1_Sase_ve_Tekerlekler/ust_guverte_on_x1.stl) | 122 × 120 × 3 | 1 |
| <img src="1_Sase_ve_Tekerlekler/ust_guverte_arka_x1.png" width="180"> | [ust_guverte_arka_x1.stl](1_Sase_ve_Tekerlekler/ust_guverte_arka_x1.stl) | 122 × 120 × 3 | 1 |
| <img src="1_Sase_ve_Tekerlekler/jant_x6.png" width="180"> | [jant_x6.stl](1_Sase_ve_Tekerlekler/jant_x6.stl) | 52 × 52 × 29 | 6 |
| <img src="1_Sase_ve_Tekerlekler/lastik_x6.png" width="180"> | [lastik_x6.stl](1_Sase_ve_Tekerlekler/lastik_x6.stl) | 65 × 65 × 26 | 6 |
| <img src="1_Sase_ve_Tekerlekler/kart_ayagi_5mm_x8.png" width="180"> | [kart_ayagi_5mm_x8.stl](1_Sase_ve_Tekerlekler/kart_ayagi_5mm_x8.stl) | 6 × 6 × 5 | 8 |

### Kapaklar ve kamera tutucuları

| Fotoğraf | Dosya | Ölçü (mm) | Adet |
|---|---|---|---|
| <img src="2_Kapaklar_ve_Kameralar/yan_kapak_sol_x1.png" width="180"> | [yan_kapak_sol_x1.stl](2_Kapaklar_ve_Kameralar/yan_kapak_sol_x1.stl) | 238 × 25 × 11 | 1 |
| <img src="2_Kapaklar_ve_Kameralar/yan_kapak_sag_x1.png" width="180"> | [yan_kapak_sag_x1.stl](2_Kapaklar_ve_Kameralar/yan_kapak_sag_x1.stl) | 238 × 25 × 11 | 1 |
| <img src="2_Kapaklar_ve_Kameralar/on_kapak_x1.png" width="180"> | [on_kapak_x1.stl](2_Kapaklar_ve_Kameralar/on_kapak_x1.stl) | 50 × 82 × 10 | 1 |
| <img src="2_Kapaklar_ve_Kameralar/arka_kapak_x1.png" width="180"> | [arka_kapak_x1.stl](2_Kapaklar_ve_Kameralar/arka_kapak_x1.stl) | 50 × 82 × 11 | 1 |
| <img src="2_Kapaklar_ve_Kameralar/uno_kapagi_x1.png" width="180"> | [uno_kapagi_x1.stl](2_Kapaklar_ve_Kameralar/uno_kapagi_x1.stl) | 97 × 82 × 33 | 1 |
| <img src="2_Kapaklar_ve_Kameralar/huskylens_ayak_x1.png" width="180"> | [huskylens_ayak_x1.stl](2_Kapaklar_ve_Kameralar/huskylens_ayak_x1.stl) | 65 × 75 × 66 | 1 |
| <img src="2_Kapaklar_ve_Kameralar/huskylens_cerceve_x1.png" width="180"> | [huskylens_cerceve_x1.stl](2_Kapaklar_ve_Kameralar/huskylens_cerceve_x1.stl) | 50 × 69 × 6 | 1 |
| <img src="2_Kapaklar_ve_Kameralar/huskylens_mandal_x2.png" width="180"> | [huskylens_mandal_x2.stl](2_Kapaklar_ve_Kameralar/huskylens_mandal_x2.stl) | 26 × 10 × 2 | 2 |
| <img src="2_Kapaklar_ve_Kameralar/esp32cam_kutu_x1.png" width="180"> | [esp32cam_kutu_x1.stl](2_Kapaklar_ve_Kameralar/esp32cam_kutu_x1.stl) | 28 × 32 × 45 | 1 |
| <img src="2_Kapaklar_ve_Kameralar/esp32cam_kapak_x1.png" width="180"> | [esp32cam_kapak_x1.stl](2_Kapaklar_ve_Kameralar/esp32cam_kapak_x1.stl) | 28 × 32 × 5 | 1 |

### Kol

| Fotoğraf | Dosya | Ölçü (mm) | Adet |
|---|---|---|---|
| <img src="3_Kol/taban_halkasi_x1.png" width="180"> | [taban_halkasi_x1.stl](3_Kol/taban_halkasi_x1.stl) | 93 × 86 × 16 | 1 |
| <img src="3_Kol/doner_taban_x1.png" width="180"> | [doner_taban_x1.stl](3_Kol/doner_taban_x1.stl) | 86 × 86 × 62 | 1 |
| <img src="3_Kol/ust_kol_sol_x1.png" width="180"> | [ust_kol_sol_x1.stl](3_Kol/ust_kol_sol_x1.stl) | 110 × 28 × 4 | 1 |
| <img src="3_Kol/ust_kol_sag_x1.png" width="180"> | [ust_kol_sag_x1.stl](3_Kol/ust_kol_sag_x1.stl) | 110 × 28 × 4 | 1 |
| <img src="3_Kol/ust_kol_kablo_kanali_x1.png" width="180"> | [ust_kol_kablo_kanali_x1.stl](3_Kol/ust_kol_kablo_kanali_x1.stl) | 27 × 19 × 53 | 1 |
| <img src="3_Kol/on_kol_sol_x1.png" width="180"> | [on_kol_sol_x1.stl](3_Kol/on_kol_sol_x1.stl) | 94 × 24 × 3 | 1 |
| <img src="3_Kol/on_kol_sag_x1.png" width="180"> | [on_kol_sag_x1.stl](3_Kol/on_kol_sag_x1.stl) | 94 × 24 × 3 | 1 |
| <img src="3_Kol/on_kol_kablo_kanali_x1.png" width="180"> | [on_kol_kablo_kanali_x1.stl](3_Kol/on_kol_kablo_kanali_x1.stl) | 42 × 19 × 33 | 1 |

### Kıskaç

| Fotoğraf | Dosya | Ölçü (mm) | Adet |
|---|---|---|---|
| <img src="4_Kiskac/kiskac_govde_x1.png" width="180"> | [kiskac_govde_x1.stl](4_Kiskac/kiskac_govde_x1.stl) | 61 × 59 × 22 | 1 |
| <img src="4_Kiskac/disli_kol_sol_x1.png" width="180"> | [disli_kol_sol_x1.stl](4_Kiskac/disli_kol_sol_x1.stl) | 49 × 30 × 5 | 1 |
| <img src="4_Kiskac/disli_kol_sag_x1.png" width="180"> | [disli_kol_sag_x1.stl](4_Kiskac/disli_kol_sag_x1.stl) | 49 × 30 × 5 | 1 |
| <img src="4_Kiskac/takip_kolu_x2.png" width="180"> | [takip_kolu_x2.stl](4_Kiskac/takip_kolu_x2.stl) | 38 × 8 × 5 | 2 |
| <img src="4_Kiskac/parmak_sol_x1.png" width="180"> | [parmak_sol_x1.stl](4_Kiskac/parmak_sol_x1.stl) | 53 × 21 × 15 | 1 |
| <img src="4_Kiskac/parmak_sag_x1.png" width="180"> | [parmak_sag_x1.stl](4_Kiskac/parmak_sag_x1.stl) | 53 × 21 × 15 | 1 |
| <img src="4_Kiskac/kiskac_burc_x3.png" width="180"> | [kiskac_burc_x3.stl](4_Kiskac/kiskac_burc_x3.stl) | 7 × 7 × 7 | 3 |

## Satın alınacaklar

| Parça | Adet |
|---|---|
| Sarı TT motor (1:48) | 6 |
| Arduino Uno | 1 |
| L298N motor sürücü | 1 |
| MG996R servo (taban, omuz) ve 25T alüminyum disk horn | 2 |
| MG90S servo (dirsek, bilek, kıskaç), kendi hornlarıyla | 3 |
| HuskyLens SEN0305 | 1 |
| ESP32-CAM (AI-Thinker) | 1 |
| 2 × 18650 pil yuvası ve pilleri | 1 |
| 5 V UBEC, en az 5 A | 1 |
| KCD1 anahtar, 19 × 13 mm | 1 |
| Pirinç mesafe M3 × 25 + 6 (bir ucu dişi, bir ucu erkek) | 8 |
| Servo uzatma kablosu, 30 cm | 3 |
| Kondansatör 1000 µF, 10 V (servo hattı) | 1 |
| M3 × 8 / 10 / 12 vida | 20 / 4 / 35 |
| M3 × 12 havşa başlı vida | 2 |
| M3 × 16 / 20 / 30 vida | 14 / 3 / 12 |
| M3 somun / fiberli somun | 56 / 10 |

## Elektrik

- Servolar ve ESP32-CAM, Arduino'nun 5V pininden değil UBEC'ten beslenir. Bütün GND'ler birleşir.
- HuskyLens I2C ile bağlanır: SDA → A4, SCL → A5.
- Tek L298N'de her tarafta 3 motor paraleldir. Üçü birden sıkışırsa sürücünün 2 A sınırı aşılabilir.

## Kablo yolu

Kıskaç → ön kol kanalı → üst kol kanalı → döner tabandaki baca → halkanın içi → alt kat → güverte yarığı → Uno kapağının içi. Eklemlerde 3-4 cm pay bırakılır.

## Kol sınırları

| Eklem | Açı aralığı |
|---|---|
| Taban | -90° … +90° |
| Omuz | 0° … 150° |
| Dirsek | -110° … +30° |
| Bilek | -90° … +80° |

- Yerden alma: omuz 14,5°, dirsek -61,5°, bilek -43°. Önce 40,5 / -61,5 / -69, sonra 29,6 / -66 / -53 üzerinden inilir.
- Aralığın içinde de kolun HuskyLens tutucusuna değdiği pozlar var: 30 / -85 / -70 ve taban 35° iken 75 / -110 / -60. Kodda bunlar engellenmeli.
- Kol tam uzanmışken yük 30 gramı geçmemeli.

## Lisans ve izin

Telif hakkı (c) 2027 Muhammed Okbi. Bu proje [Muhammed Okbi Lisansı 1.0](LICENSE) ile paylaşılır.

- **Kişisel kullanım:** ticari olmayan, kendi başına kullanım serbesttir.
- **Okul, üniversite, araştırma ve kurumlar:** ya Muhammed Okbi adı görünür biçimde yazılır ya da önceden yazılı izin alınır.
- **Paylaşma:** değiştirilmiş olsa bile her kopyada lisans ve şu satır kalır:
  `Copyright (c) 2027 Muhammed Okbi (https://github.com/Muhammedokbi)`
- **Ticari kullanım:** para kazanmak için veya şirkette kullanmadan önce yazılı izin şarttır.
- **İzin için iletişim:** [https://muhammedokbi.github.io/profile/](https://muhammedokbi.github.io/profile/)
- Başkalarına ait kütüphane, model, görsel ve yazı tipleri bu lisansa girmez, kendi lisanslarında kalır.

**English:** Personal noncommercial use is free. Schools, universities, researchers and institutions must either visibly credit Muhammed Okbi or get prior written permission. Shared copies must keep the license and the copyright line above. Commercial use needs prior written permission: [contact](https://muhammedokbi.github.io/profile/). Third-party parts keep their own licenses.
