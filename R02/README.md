# meschy r02

1 W LoRa'lı sürüm. **üretilmedi, kartta denenmedi.** ilk sipariş az adet olsun.

![r02](resimler/MESCHY-R02_PCB-3D-iso.png)

- Ra-01SH yerine E22-900M30S (SX1262, 30 dBm)
- 5 V yükseltici, SMA, anten filtresi, ESD
- pil girişinde sigorta ve ters kutup koruması
- ekran yok, I2C konnektörü duruyor
- 48 × 78 mm, 4 katman, M3 delikler

## dosyalar

- `kicad/` KiCad 10 projesi
- `uretim/` gerber, bom, pnp, şema, montaj çizimi
- `resimler/` 3D görüntüler

## siparişten önce

- Pro Micro'yu `uretim/MESCHY-R02_1e1-kagit.pdf` üstünde deneyin (%100 ölçek)
- dizgi önizlemesinde parça yönlerine bakın, karşılaştırılmadı
- pil korumalı 1S olmalı, 3,0 V'ta en az 1,6 A
- Pro Micro, SMA ve pin başlıkları elle lehimlenir
- antensiz yayın yapmayın, ülkenizdeki güç sınırına bakın
- üretim ayarları: `uretim/MESCHY-R02_FAB.md`
