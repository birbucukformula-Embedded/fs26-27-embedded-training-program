# 📡 Modül 3: CAN Bus ve Araç İçi Haberleşme

Bu modül, Formula Student aracımızın tüm kontrol ünitelerini birbirine bağlayan **Controller Area Network (CAN Bus)** protokolünü, mesaj paketleme (DBC) disiplinini ve takımımızın **çift hatlı CAN (CAN1 + CAN2)** yazılım mimarisini konu alır.

---

## 🎯 Vizyon ve Amaç
Modül 2'de tek bir düğüm üzerinde sensör verisi okuduk. Gerçek yarış aracında ise `Front Pedal STM32` pedal verisini okur, `Rear MAIN STM32 (VCU)` tork kararını verir, `DTI 550HV` inverter'ı sürer, `Yerli BMS` limitleri bildirir ve `Kokpit Info STM32` verileri ekrana/telemetriye basar. Bu dağıtık sistemin milisaniyeler mertebesinde, kayıpsız ve deterministik konuşmasını sağlayan omurga **CAN Bus**'tır.

Bu modüldeki amacımız:
1. Gömülü haberleşme protokollerini (UART, I2C, SPI, CAN) yazılım ve güvenilirlik açısından kıyaslamak.
2. CAN çerçeve yapısını, arbitrasyonu, **CAN Mesaj Matrisi (DBC)** tasarımını ve hata yönetimini öğrenmek.
3. İki bağımsız düğüm arasında byte packing/unpacking ile veri gönderip almak ve **CAN Timeout (Watchdog)** korumasını kodlamak.

---

## 📚 1. Sunum Görevi: Haberleşme Protokolleri ve CAN Bus Yazılım Mimarisi

Aşağıdaki başlıkları içeren profesyonel bir sunum (PDF) hazırlayın:

1. **Haberleşme Protokolleri Karşılaştırması:**
   * UART, I2C, SPI ve CAN protokollerinin yazılımsal ve mimari farkları (adresleme, hız, çoklu düğüm desteği, hata tespiti).
   * Araç içi omurgada neden UART/I2C/SPI yerine CAN tercih edilir?
2. **CAN Bus Temelleri ve Mesaj Çerçevesi:**
   * Diferansiyel hat (CAN_H, CAN_L) ve 120 Ω hat sonlandırmanın hata ayıklama (debug) açısından önemi.
   * Standart (`11-bit ID / CAN 2.0A`) vs. Genişletilmiş (`29-bit ID / CAN 2.0B`) çerçeve yapısı: SOF, Identifier, RTR, DLC, Data (0–8 byte), CRC, ACK, EOF.
   * **Arbitrasyon (Önceliklendirme):** Dominant (`0`) ve Resesif (`1`) bitler; çarpışma olmadan düşük ID'li mesajın hattı neden kazandığı.
3. **CAN Mesaj Matrisi, DBC ve Veri Paketleme (Yazılım Odağı):**
   * **DBC dosyası / CAN Matrisi** nedir? `ID`, `DLC`, `Start Bit`, `Length`, **Little Endian vs. Big Endian**, `Scale` ve `Offset` kavramları.
   * `float` bir değer (örn. `34.7 °C` veya `%85.5` pedal) 8 byte'lık CAN payload'ına tam sayı (`uint16_t` / `int16_t`) olarak neden ve nasıl paketlenir?
4. **Hata Yönetimi ve Güvenilirlik:**
   * Error Frame, hata sayaçları (**TEC / REC**) ve **Bus-Off** durumu nedir? Yazılım Bus-Off durumundan nasıl kurtulur?
   * **CAN Timeout & Alive Counter (`T 11.9.2.d` & `T 11.9.4`):** Karşı düğüm sustuğunda veya donduğunda alıcı yazılım bunu nasıl anlar? FS Rules 2027'ye göre dijital SCS mesajlarında izin verilen maksimum gecikme sınırı (`≤ 500 ms`) timeout tasarımını nasıl belirler?
5. **Takım Mimarimiz — Çift Hatlı CAN (`CAN1` vs. `CAN2`):**
   * Aracımızda neden tek hat yerine **CAN1 (500 kbps — Kritik Sürüş)** ve **CAN2 (250 kbps — Telemetri/Yardımcı)** olmak üzere iki ayrı hat kullanıyoruz?
   * **STM32F446ZE Çift bxCAN Mimarisi:** `CAN1` ve `CAN2`'nin 28 adet donanımsal **Filter Bank** paylaşımı (`SlaveStartFilterBank`), `RX FIFO0 / FIFO1` kesmesi (`HAL_CAN_RxFifo0MsgPendingCallback`) ve `Rear MAIN STM32` üzerinde **CAN1 → CAN2 köprüleme / frekans seyreltme (`100 Hz → 20 Hz`)** görevi nedir?
   * Örnek bir mesaj akışı çizin: `Front Pedal STM32` → `Rear MAIN STM32` → `DTI 550HV` / `Kokpit Info STM32`.

---

## 🛠️ 2. Proje Çalışması: STM32F446ZE CAN Haberleşmesi ve Timeout Koruması

**STM32F446ZE (NUCLEO-F446ZE)** üzerinde **iki dahili bxCAN çevrebirimi (`CAN1` + `CAN2`)** bulunur. Donanım erişiminize göre aşağıdaki **3 yoldan biriyle** uygulamayı gerçekleştirin:
* **Yol 1 — İki Kart (Tercih Edilen / Atölye):** İki adet **NUCLEO-F446ZE** + iki adet 3.3V uyumlu CAN transceiver (`SN65HVD230` / `ISO1042` / `TJA1051`) + 120 Ω sonlandırma dirençleriyle gerçek hat üzerinden `Node A → Node B` haberleşmesi.
* **Yol 2 — Tek Kart STM32F446ZE (Transceiver'sız veya Çift Transceiver):** Tek bir NUCLEO-F446ZE üzerinde bxCAN **`CAN_MODE_LOOPBACK`** (harici transceiver gerektirmez!) kullanarak kendi gönderdiğiniz CAN frame'ini `RX FIFO0` kesmesiyle geri yakalama **veya** iki transceiver ile aynı kartta `CAN1 → CAN2` köprü testi.
* **Yol 3 — Donanımsız / Evden Simülasyon:** Linux sanal CAN (`vcan0` + `python-can`) **veya** C/Python üzerinde iki ayrı düğüm (Node A & Node B) arasında gerçek bir **CAN Frame Struct** (`id`, `dlc`, `data[8]`) protokolü simülasyonu.

### Proje Adımları
1. **CAN Mesaj Matrisi Tanımlama:**
   * En az 3 sinyal içeren bir mesaj tasarlayın (örn. `ID: 0x100`, `DLC: 6`):
     * `Pedal_Pct` (`uint16_t`, scale `0.1`, `%0.0–100.0`) — *Modül 2'den gelen veri veya simüle değer*
     * `Brake_Bar` (`uint16_t`, scale `0.1`, `0.0–100.0 bar`)
     * `Status_Flags` (`uint8_t`, bitmask: bit 0 = APPS_OK, bit 1 = BRAKE_ACTIVE)
     * `Alive_Counter` (`uint8_t`, her mesajda `0–255` artan sayaç)
2. **Verici Düğüm (Transmitter / Node A):**
   * Sinyalleri bit kaydırma (`<<`, `>>`, `&`) ile 8 byte'lık diziye paketleyin (**Byte Packing**).
   * Non-blocking zamanlayıcıyla (`HAL_GetTick()` / Timer) sabit periyotta (örn. `100 ms` / `10 Hz`) `HAL_CAN_AddTxMessage` (veya simülasyon TX) ile mesajı gönderin.
3. **Alıcı Düğüm (Receiver / Node B):**
   * Yalnızca hedef `ID`'ye (`0x100`) sahip mesajı **bxCAN Filter Bank** ile donanımsal olarak filtreleyin, RX kesmesinde (`HAL_CAN_RxFifo0MsgPendingCallback`) okuyun ve sinyalleri geri çözün (**Byte Unpacking**).
   * `Alive_Counter` değerinin gerçekten ilerlediğini (donmadığını) kontrol edin ve çözümlenen değerleri ST-LINK VCP seri portuna/konsola yazdırın.
4. **Zaman Aşımı (Timeout) Koruması (`T 11.9.4` uyumlu):**
   * Verici sustuğunda veya hat kesildiğinde `300 ms` içinde (`T 11.9.4` üst sınırı olan `500 ms` altında) yeni geçerli mesaj gelmezse `[WARNING] CAN Timeout: Node A Disconnected!` uyarısı üretin ve tüm okunan değerleri güvenli varsayılan (`0` / `INVALID`) duruma çekin.
5. **(Opsiyonel / İleri Seviye — STM32F446ZE Çift CAN Gateway):**
   * Aynı STM32F446ZE üzerinde `CAN1` (`500 kbps`, `100 ms`) verisini alıp seyrelterek `CAN2` (`250 kbps`, `500 ms`) üzerinden özet mesaj (`ID: 0x200`) olarak yayınlayan köprü yazılımını kurun.

---

## 📦 Teslimat Yönergesi

Çalışmalarınızı Git üzerinden **ayrı bir branch** (`modul-3/ad-soyad`) açarak teslim edin:

* **Hedef Klasör:** `Modul-3-CAN-Bus-ve-Haberlesme/submissions/[Ad]-[Soyad]/`
* **Klasör Örneği:** `Modul-3-CAN-Bus-ve-Haberlesme/submissions/Zuleyha-Nur-Gunes/`

### Beklenen Dosyalar
1. `[Ad]-[Soyad]-CAN-Bus-Sunum.pdf` *(Sunum slaytları — maks. 10 MB)*
2. `CAN-Transmitter-Node.c` *(veya `.ino` / `.cpp` / `.py` — verici kodu)*
3. `CAN-Receiver-Node.c` *(veya `.ino` / `.cpp` / `.py` — alıcı kodu)*
4. `CAN-Baglanti-Semasi.png` *(İki düğüm mimarisi veya donanım bağlantı şeması)*
5. `CAN-Test-Sonuclari.md` *(Tanımladığınız CAN Mesaj Matrisi tablosu + normal akış ve 300 ms timeout kanıt çıktıları)*

> ⚠️ **Hatırlatma:** Klasör ve dosya isimlerinde **BOŞLUK ve TÜRKÇE KARAKTER YASAKTIR**. Her kelimenin ilk harfi büyük olmalıdır (`PascalCase-Tireli`).
