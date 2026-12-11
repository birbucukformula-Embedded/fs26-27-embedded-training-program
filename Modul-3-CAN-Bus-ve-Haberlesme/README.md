# 📡 Modül 3: CAN Bus ve Araç İçi Haberleşme

Bu modül, aracımızdaki tüm kontrol kartlarının birbirleriyle konuşmasını sağlayan **CAN Bus** haberleşme protokolünü, mesaj paketleme mantığını ve takımımızın **çift hatlı CAN (CAN1 + CAN2)** yapısını öğretir.

---

## 🎯 Vizyon ve Amaç
Modül 2'de tek bir kartta sensör verisi okuduk. Gerçek yarış aracında ise gaz pedalını okuyan kart ayrı, motor sürücüye komut veren ana kart (`VCU`) ayrı, bataryayı izleyen `BMS` ayrı ve kokpitteki ekran ayrıdır. Tüm bu kartların gürültülü yarış ortamında hızlı ve hatasız haberleşmesini sağlayan omurga **CAN Bus**'tır.

Bu modüldeki amacımız:
1. Temel haberleşme protokollerini (`UART`, `I2C`, `SPI`, `CAN`) karşılaştırıp araçta neden CAN kullanıldığını anlamak.
2. CAN mesaj yapısını, öncelik sırasını (arbitrasyon), veri paketlemeyi ve haberleşme kesintisi (timeout) tespitini öğrenmek.
3. İki düğüm arasında CAN mesajı gönderip almak ve hat koptuğunda uyarı üreten bir yazılım yazmak.

---

## 📚 1. Sunum Görevi: Haberleşme Protokolleri ve CAN Bus

Aşağıdaki başlıkları sade ve örnekli bir sunum (PDF) olarak hazırlayın:

1. **Haberleşme Protokolleri Karşılaştırması:**
   * `UART`, `I2C`, `SPI` ve `CAN` kısaca nasıl çalışır, nerelerde kullanılır?
   * Araç içindeki kartlar arasında neden `UART` veya `I2C` yerine **CAN Bus** tercih edilir?
2. **CAN Bus Temelleri ve Mesaj Yapısı:**
   * İki kablolu diferansiyel hat (`CAN_H`, `CAN_L`) ve hattın iki ucundaki `120 Ω` sonlandırma dirençleri neden gereklidir?
   * Bir CAN mesajının temel parçaları nelerdir? (`ID`, `DLC` — veri uzunluğu, `0–8 byte` veri alanı, `CRC` hata kontrolü).
   * **Önceliklendirme (Arbitrasyon):** İki kart aynı anda mesaj yollarsa çarpışma olmadan hattı kim kazanır? Neden küçük `ID`'li mesaj (örn. `0x100`) büyük `ID`'li mesaja (`0x500`) göre daha önceliklidir?
3. **Veri Paketleme ve CAN Mesaj Matrisi (DBC):**
   * **CAN Mesaj Matrisi / DBC** nedir? Bir mesajın hangi byte'ında hangi verinin durduğunu neden tablo halinde standartlaştırırız?
   * Ondalıklı bir sayıyı (ör. `85.5%` pedal veya `34.7 °C` sıcaklık) 8 byte'lık CAN mesajına tam sayı olarak nasıl sıkıştırıp karşı tarafta geri açarız (**Scale / Offset** ve **Byte Packing**)?
4. **Hata ve Zaman Aşımı (Timeout) Yönetimi:**
   * Karşıdaki kart donarsa veya CAN kablosu koparsa alıcı yazılım bunu nasıl anlar? (**Timeout** ve her mesajda artan **Alive Counter / Sayaç** mantığı).
   * **FS Rules 2027 (`T 11.9.4`):** Kritik dijital mesajlarda izin verilen maksimum gecikme/timeout sınırı kaç ms'dir (`≤ 500 ms`)?
   * CAN hattında çok fazla hata oluştuğunda oluşan **Bus-Off** durumu kısaca nedir?
5. **Takım Mimarimiz — Neden İki CAN Hattı (`CAN1` ve `CAN2`)?**
   * Sürüş ve güvenlik için **CAN1 (500 kbps)**, ekran/telemetri/yardımcı sistemler için **CAN2 (250 kbps)** kullanmanın faydası nedir?
   * Ana kartın (`Rear MAIN`) `CAN1`'deki veriyi özetleyip `CAN2`'ye aktarması (köprüleme) nasıl çalışır?

---

## 🛠️ 2. Proje Çalışması: CAN Mesajlaşma ve Timeout Koruması

**STM32F446ZE (NUCLEO-F446ZE)** üzerinde dahili **iki CAN portu (`CAN1` + `CAN2`)** vardır. Elinizdeki imkâna göre aşağıdaki **3 yoldan biriyle** uygulamayı yapabilirsiniz:
* **Yol 1 — İki Kart (Atölye):** İki adet **NUCLEO-F446ZE** + iki CAN dönüştürücü (transceiver) + `120 Ω` dirençlerle gerçek hat üzerinden haberleşme.
* **Yol 2 — Tek Kart STM32F446ZE (En Pratik Test):** Tek bir NUCLEO-F446ZE üzerinde dahili **Loopback modu (`CAN_MODE_LOOPBACK`)** ile (ek parça gerekmeden!) kartın gönderdiği CAN mesajını kendi alıcı kesmesinde yakalama.
* **Yol 3 — Evden / Bilgisayardan Simülasyon:** Python (`python-can`) veya C ile iki düğüm arasında gerçek bir 8-byte **CAN Frame Struct** (`id`, `dlc`, `data[8]`) simülasyonu.

### Proje Adımları
1. **Mesaj Formatı Tanımlama:**
   * En az 3 veri içeren bir mesaj belirleyin (ör. `ID: 0x100`, `DLC: 6`):
     * `Pedal_Pct` (`%0.0–100.0`, örn. `0.1` ölçekle 2 byte)
     * `Brake_Bar` (`0.0–100.0 bar`, 2 byte)
     * `Status_Flags` (1 byte durum bitleri)
     * `Alive_Counter` (her mesajda `0–255` arası 1 artan sayaç, 1 byte)
2. **Verici Tarafı (Transmitter):**
   * Verileri bit işlemleriyle 8 byte'lık diziye yerleştirin (**Byte Packing**).
   * `HAL_Delay()` kullanmadan her `100 ms`'de bir (`10 Hz`) mesajı gönderin.
3. **Alıcı Tarafı (Receiver):**
   * Yalnızca hedef `ID`'yi (`0x100`) filtreleyin, gelen byte'ları tekrar anlamlı sayılara çevirin (**Byte Unpacking**).
   * `Alive_Counter`'ın gerçekten arttığını kontrol edip değerleri seri porta yazdırın.
4. **Zaman Aşımı (Timeout) Koruması (`T 11.9.4` uyumlu):**
   * `300 ms` boyunca (`500 ms` kural sınırının altında) yeni geçerli mesaj gelmezse `[WARNING] CAN Timeout: Node A Disconnected!` uyarısı verip tüm değerleri güvenli sıfır/geçersiz duruma çekin.
5. **(Opsiyonel / İleri Seviye):**
   * `CAN1`'den `100 ms`'de bir gelen veriyi seyreltip `CAN2`'ye `500 ms`'de bir özet mesaj olarak aktaran basit bir köprü ekleyin.

---

## 📦 Teslimat Yönergesi

Çalışmalarınızı Git üzerinden **ayrı bir branch** (`modul-3/ad-soyad`) açarak teslim edin:

* **Hedef Klasör:** `Modul-3-CAN-Bus-ve-Haberlesme/submissions/[Ad]-[Soyad]/`
* **Klasör Örneği:** `Modul-3-CAN-Bus-ve-Haberlesme/submissions/Zuleyha-Nur-Gunes/`

### Beklenen Dosyalar
1. `[Ad]-[Soyad]-CAN-Bus-Sunum.pdf` *(Sunum slaytları — maks. 10 MB)*
2. `CAN-Transmitter-Node.c` *(veya `STM32-Projesi/` / `.cpp` / `.py` — verici kodu)*
3. `CAN-Receiver-Node.c` *(veya tek kart loopback kullanıldıysa tek dosya / alt klasör)*
4. `CAN-Baglanti-Semasi.png` *(İki düğüm veya loopback test diyagramı)*
5. `CAN-Test-Sonuclari.md` *(Tanımladığınız CAN Mesaj Matrisi tablosu + normal akış ve 300 ms timeout test çıktısı)*

> ⚠️ **Hatırlatma:** Klasör ve dosya isimlerinde **BOŞLUK ve TÜRKÇE KARAKTER YASAKTIR**. Her kelimenin ilk harfi büyük olmalıdır (`PascalCase-Tireli`).
