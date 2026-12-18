

## ⚠️ Önemli Üretim Notları

Kartı sipariş etmeden veya dizdirmeden önce lütfen bu notları dikkatlice okuyun.

### ⚠️ Tüm Parça Numaralarını Kendiniz Kontrol Edin
BOM'daki parça numaraları, EasyEDA gibi platformların otomatik parça eşleştirmeleri nedeniyle değişebilir veya karışabilir. Sipariş vermeden önce BOM'daki tüm parça numaralarını şema ve parça datasheet'leri ile karşılaştırarak kontrol edin.

### ⚠️ U7 Bir SMD Parça Değil, OLED Header'ıdır
U7, harici 0.96" SSD1306 I2C OLED modülü için 4 pinli (GND, VCC, SCL, SDA) bir header'dır. BOM'un önceki versiyonlarında U7 için LCSC C5127228 numarası yazıyordu ve bu numara aslında 100µH'lik bir güç bobinine aittir. Bu parçayı sipariş etmeyin ve dizdirmeyin. U7 BOM'da DNP olarak işaretlenmiştir ve OLED modülünün elle lehimlenmesi gerekir.

### ⚠️ U3 (nRF52840 Pro Micro) Dizilmelidir
PCB üreticinizin Pro Micro modülünü de dizdiğinden emin olun. BOM'da U3 için tedarikçi parça numarası bulunmadığından üreticilerin çoğu bu modülü kendiliğinden tedarik edemez. Üreticiniz modülü dizmiyorsa modülü ayrıca temin edip karta kendiniz elle lehimlemeniz gerekir.

### ⚠️ L1 (Ra-01SH) Modülünde IPEX Konnektör Lehimli Olmalıdır
Kartta ayrı bir anten konnektörü yoktur. Anten yalnızca Ra-01SH modülünün üzerindeki IPEX (U.FL) konnektöre bağlanabilir. LCSC C2764087 koduyla gelen modüllerde bu konnektör lehimsiz gelebilir. Ra-01SH'nin IPEX konnektörü lehimli versiyonunu başka bir tedarikçiden alın ve üreticinize consigned parça olarak gönderin. Toplu sipariş vermeden önce bir numune alıp kontrol edin.

### ⚠️ Ra-01SH-P Doğrudan Yerine Takılamaz
Ra-01SH yerine yüksek güçlü Ra-01SH-P modülünü kullanmayın. İki modülün footprint'i aynı olsa da bu kartta birbirinin yerine kullanılamazlar.
- 5. pin Ra-01SH'de TXEN, Ra-01SH-P'de ise VCCPA'dır ve boşta bırakılması gerekir.
- 11. pin Ra-01SH'de RXEN, Ra-01SH-P'de ise RF_EN'dir (PA enable). Bu yüzden PA yanlış zamanlarda kapanır.
- Ra-01SH-P yayın sırasında 750 mA'e kadar akım çeker ve mevcut güç devresi bunun için tasarlanmamıştır.
- Ra-01SH-P'nin kendine özel bir firmware ayarı gerekir. Stok Meshtastic sürümleri modülün ön uç (FEM) katına zarar verebilir.
- Modülün +29 dBm'e kadar çıkan gücü, AB'deki 868 MHz bandının büyük kısmında izin verilen yasal sınırın üzerindedir.

### ⚠️ Anten Takmadan Asla Yayın Yapmayın
Karta güç vermeden önce IPEX konnektöre her zaman uygun bir 868 MHz veya 915 MHz anten takın. Anten takılmadan yayın yapmak SX1262'ye zarar verebilir.




## ⚠️ Important Manufacturing Notes

Please read these notes carefully before ordering or assembling the board.

### ⚠️ Check All Part Numbers Yourself
Part numbers in the BOM may change or get mixed up because of automatic part matching in platforms like EasyEDA. Before placing an order, check every part number in the BOM against the schematic and the component datasheets.

### ⚠️ U7 Is an OLED Header, Not an SMD Part
U7 is a 4-pin header (GND, VCC, SCL, SDA) for an external 0.96" SSD1306 I2C OLED module. Earlier versions of the BOM listed LCSC C5127228 for U7, which is actually a 100µH power inductor. Do not order or assemble that part. U7 is marked as DNP in the BOM and the OLED module must be soldered by hand.

### ⚠️ U3 (nRF52840 Pro Micro) Must Be Assembled
Make sure your PCB manufacturer also assembles the Pro Micro module. The BOM has no supplier part number for U3, so most manufacturers cannot source it automatically. If your manufacturer does not assemble it, you will need to source the module separately and solder it to the board by hand.

### ⚠️ L1 (Ra-01SH) Must Have the IPEX Connector Pre-Soldered
The board has no separate antenna connector. The antenna connects only through the IPEX (U.FL) connector on the Ra-01SH module. Modules supplied under LCSC C2764087 may arrive without this connector soldered. Buy the IPEX-soldered version of the Ra-01SH from another supplier and provide it to your manufacturer as a consigned part. Check a sample before placing a large order.

### ⚠️ Ra-01SH-P Is Not a Drop-In Replacement
Do not replace the Ra-01SH with the high-power Ra-01SH-P. Even though the two modules share the same footprint, they are not interchangeable on this board.
- Pin 5 is TXEN on the Ra-01SH but VCCPA on the Ra-01SH-P, and it must be left floating.
- Pin 11 is RXEN on the Ra-01SH but RF_EN (PA enable) on the Ra-01SH-P, so the PA would be switched off at the wrong times.
- The Ra-01SH-P draws up to 750 mA during transmission, which the current power circuit is not designed for.
- The Ra-01SH-P needs a dedicated firmware configuration. Stock Meshtastic builds may damage its front-end module.
- Its output power of up to +29 dBm exceeds the legal limit in most of the EU 868 MHz band.

### ⚠️ Never Transmit Without an Antenna
Always connect a suitable 868 MHz or 915 MHz antenna to the IPEX connector before powering the board. Transmitting without an antenna can damage the SX1262.



# Meschy

An open-source LoRa development board for Meshtastic and long-range wireless communication.

Meschy is an open-source hardware platform built around the Nordic nRF52840 microcontroller and the Semtech SX1262 LoRa transceiver. It is designed for reliable, low-power, long-range communication and is fully compatible with the Meshtastic ecosystem.

Whether you're building an off-grid messaging device, an IoT sensor network, or experimenting with mesh communications, Meschy provides a compact and flexible hardware platform.

---

## Features

* Nordic nRF52840 MCU
* Semtech SX1262 LoRa Transceiver
* Bluetooth Low Energy (BLE 5.0)
* USB Type-C interface
* Low-power design
* Meshtastic compatible
* Expansion GPIOs
* Open-source hardware

---

## I²C connectors

H1 and U7 have different pin orders. This table follows `ulak_gerber/FlyingProbeTesting.json` in the [manufacturing files](./MESCHY_gerber.zip).

| Pin | H1 | U7 (OLED) |
| --- | --- | --- |
| 1 | SDA | GND |
| 2 | SCL | VCC |
| 3 | VCC | SDA |
| 4 | GND | SCL |

The clock net is named `SDL`. The [schematic](./MESCHY_SCH.pdf) shows H1 pin 1 on `SDL` and pin 2 on `SDA`. The U7 symbol also has the SDA and SCL text swapped on pins 3 and 4. Check the [PCB pad markings](./PCB_PICS.pdf) and the pin order on your module before connecting it.

---

## Getting Started: Installing Meshtastic Firmware

Once you have an assembled Meschy board in hand, here's how to get it running on the Meshtastic network.

### 1. Put the board into bootloader mode

The nRF52840 uses a **UF2 bootloader**, which is different from the flashing process used on ESP32-based Meshtastic devices (no `esptool` or serial flashing needed here). To enter bootloader mode:

1. Connect Meschy to your computer via USB-C.
2. **Double-tap the reset button** quickly.
3. The board will reboot into bootloader mode and appear on your computer as a USB mass storage drive (usually named something like `MESCHYBOOT` or `NRF52BOOT`).

If double-tapping doesn't work on the first try, it can take a couple of attempts to get the timing right.

### 2. Flash the Meshtastic firmware

1. Download the latest **nRF52-compatible** `.uf2` firmware build for your device from the official [Meshtastic firmware releases](https://github.com/meshtastic/firmware/releases) page.
   * Since Meschy is based on the MiniX hardware design, start with the MiniX (or closest matching nRF52840/SX1262) variant build. If a dedicated Meschy build isn't available yet, this is the recommended starting point.
2. Drag and drop the `.uf2` file onto the USB drive that appeared in Step 1.
3. The board will automatically flash the firmware and reboot on its own. The USB drive will disappear once flashing is complete — this is normal.

> Alternatively, you can use the [Meshtastic Web Flasher](https://flasher.meshtastic.org/) for supported boards. Note that nRF52-based boards generally rely on the drag-and-drop UF2 method above rather than Web Serial/WebUSB flashing used by ESP32 boards.

### 3. Configure the device

After flashing, Meschy will show up as a Bluetooth Low Energy device. Configure it using any official Meshtastic client:

* **Meshtastic Android app** ([Google Play](https://play.google.com/store/apps/details?id=com.geeksville.mesh))
* **Meshtastic iOS app** ([App Store](https://apps.apple.com/us/app/meshtastic/id1586432531))
* **Meshtastic Web Client** ([client.meshtastic.org](https://client.meshtastic.org/)) — connect via BLE or USB serial
* **Meshtastic CLI** (Python) for advanced/scripted configuration

Pair with the device over Bluetooth, then set your region (LoRa frequency plan), device role, and channel/encryption settings according to the [official Meshtastic documentation](https://meshtastic.org/docs/).

### 4. Updating firmware later

To update firmware in the future, repeat Step 1 (double-tap reset to re-enter bootloader mode) and drag the new `.uf2` file onto the drive. Your radio/channel settings are generally preserved across firmware updates, but it's good practice to back up your configuration first via the app (Settings → Export Configuration).

### Troubleshooting

* **Board doesn't show up as a drive:** Try a different USB-C cable (some are power-only) and a different USB port.
* **Double-tap isn't registering:** Try tapping slightly faster/slower, or hold reset briefly before releasing.
* **Device not visible over Bluetooth after flashing:** Give it 10–15 seconds after reboot, and make sure Bluetooth is enabled on your phone/computer.

---

## Design Origin

Meschy is based on the open-source Meshtastic **MiniX** hardware design.

Rather than being a direct copy, this project is a customized hardware variant that has undergone substantial hardware redesigns to better fit our engineering goals and manufacturing requirements.

Major modifications include:

* Redesigned power supply circuitry
* Completely revised button circuitry
* PCB layout optimization
* Improved component selection
* Routing refinements
* Manufacturing optimizations
* General hardware improvements for production

These changes were made to improve reliability, manufacturability, and long-term maintainability while preserving compatibility with the Meshtastic ecosystem.

We sincerely thank the original MiniX designers and the Meshtastic community for making open hardware possible.

---

## Project History

This project was originally developed under the name **ULAQ**.

During development, we discovered a trademark conflict with an existing registered brand. To avoid legal issues and respect intellectual property rights, the project was officially renamed to **Meschy**.

Since the hardware had already reached the manufacturing stage, the current PCB revision still contains the "ULAQ" silkscreen on the board. This is purely cosmetic and does not indicate a different hardware version.

Please note:

* ULAQ and Meschy are the same hardware project.
* The PCB may still display the ULAQ name.
* All future documentation, software, and hardware revisions will use the Meschy name.

---

## Repository Structure

```
Hardware/
├── 3D_PCB.step
├── PCB_PICS.pdf
├── MESCHY_BOM.xlsx
├── MESCHY_PICK_AND_PLACE.xlsx
├── MESCHY_SCH.pdf
└── meschy_gerber.zip
```

---

## Manufacturing Files

This repository includes everything required to manufacture and assemble the board.

### Gerber Files
`meschy_gerber.zip`

Contains the complete PCB manufacturing package, including:

* Copper layers
* Solder mask
* Silkscreen
* Drill files
* Board outline

Compatible with virtually all PCB manufacturers, including:

* JLCPCB
* PCBWay
* Seeed Fusion
* OSH Park
* Any Gerber-compatible fabrication service

### Bill of Materials (BOM)
`MESCHY_BOM.xlsx`

Complete component list required to assemble the board.

### Pick & Place
`MESCHY_PICK_AND_PLACE.xlsx`

Automated SMT assembly coordinates.

### Schematic
`MESCHY_SCH.pdf`

Complete circuit schematic for reference and development.

### 3D Model
`3D_PCB.step`

STEP model for enclosure design and mechanical integration.

### PCB Images
`PCB_PICS.pdf`

Reference photographs of the manufactured PCB.

---

## Applications

Meschy can be used for:

* Meshtastic devices
* Off-grid communication
* Emergency communication
* GPS tracking
* IoT sensor networks
* Outdoor adventures
* Remote telemetry
* Educational and research projects

---

## Open Hardware

Meschy is released as an open hardware project to encourage learning, experimentation, and community-driven development.

Contributions, bug reports, hardware improvements, and pull requests are always welcome.

---

## License

This repository contains open-source hardware design files. Please respect the applicable open-source license and the trademarks of third parties.

---

## Notes

The first production revision of the PCB still contains the ULAQ silkscreen due to the project's original name. Only the project name has changed. The hardware, documentation, Gerber files, BOM, and all future development belong to the Meschy project.
