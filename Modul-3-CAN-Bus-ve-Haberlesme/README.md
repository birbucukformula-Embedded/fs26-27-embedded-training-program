# 📡 Modül 3: CAN Bus ve Araç İçi Haberleşme

## 🎯 Bu Modülde Görevin Ne?
1. Araç içi haberleşme protokollerini, **CAN Bus** çalışma mantığını ve neden **çift CAN hattı** kullandığımızı araştırıp bir **sunum (PDF)** hazırlamak.
2. İki düğüm arasında CAN verisi paketleyip gönderen, karşı tarafta çözen ve hat koptuğunda uyarı veren bir **uygulama** geliştirmek.

---

## 📚 1. Sunum Görevi (Araştırma Başlıkları)

Aşağıdaki başlıkları araştırarak örneklerle desteklenmiş bir sunum hazırlayın:

1. **Haberleşme Protokolleri:**
   * `UART`, `I2C`, `SPI` ve `CAN` kısaca nedir? Yarış aracı içindeki kartlar arasında neden diğerleri yerine **CAN Bus** kullanılır?
2. **CAN Bus Nasıl Çalışır?**
   * Diferansiyel hat (`CAN_H`, `CAN_L`) ve `120 Ω` sonlandırma dirençleri neden vardır?
   * Bir CAN mesajının temel parçaları (`ID`, `DLC`, `Data`, `CRC`) nelerdir?
   * **Önceliklendirme (Arbitrasyon):** İki kart aynı anda mesaj atarsa çarpışma olmadan hattı kim kazanır?
3. **Veri Paketleme ve Hata Yönetimi:**
   * **DBC / CAN Mesaj Matrisi** nedir? Ondalıklı sayılar 8 byte'lık CAN mesajına nasıl paketlenir?
   * Karşı kart sustuğunda veya donduğunda yazılım bunu nasıl anlar (**Timeout** ve **Alive Counter**)? Kritik dijital mesajlarda kural kitapçığının izin verdiği maksimum gecikme sınırı nedir (`T 11.9.4`)?
4. **Neden İki Ayrı CAN Hattı (`CAN1` ve `CAN2`) Kullanıyoruz?**
   * Sürüş/güvenlik kartlarıyla (`CAN1`) ekran/telemetri/yardımcı kartları (`CAN2`) ayırmanın faydaları nelerdir?
   * Tüm kartlar tek bir CAN hattında olsaydı ve telemetri/ekran tarafında yoğun trafik veya arıza yaşansaydı araç nasıl etkilenirdi?

---

## 🛠️ 2. Proje Görevi (Ne Yapacaksın?)

**Hedef:** Verici ve alıcı mantığıyla 8-byte CAN verisi gönderip almak ve bağlantı koptuğunda **Timeout** uyarısı üretmek.  
**Platform (3 seçenekten biri):**
* **İki NUCLEO-F446ZE** + CAN transceiver (atölyede gerçek hat)
* **Tek NUCLEO-F446ZE** üzerinde dahili **Loopback modu** (ek parça gerekmez)
* **PC Simülasyonu** (C / Python ile 8-byte CAN frame struct simülasyonu)

### Yapılacaklar
1. **Mesaj Tablosu Tasarla:** En az 3 veri (ör. pedal yüzdesi, fren/sıcaklık, durum biti ve her mesajda artan bir sayaç) içeren kendi CAN mesaj formatını tanımla.
2. **Paketle ve Gönder (Verici):** Verileri 8 byte'lık diziye yerleştir ve `HAL_Delay()` kullanmadan sabit aralıkla (ör. `100 ms`) gönder.
3. **Filtrele ve Çöz (Alıcı):** Yalnızca belirlediğin `ID`'yi kabul et, gelen byte'ları tekrar anlamlı değerlere çevir ve seri porta yazdır.
4. **Timeout Koruması Ekle:** Belirli bir süre (FS kural sınırının altında, ör. `300 ms`) yeni mesaj gelmezse bağlantı koptu uyarısı verip değerleri güvenli duruma çek.

---

## 📦 Teslim Edilecek Dosyalar

* **Klasör:** `Modul-3-CAN-Bus-ve-Haberlesme/submissions/[Ad]-[Soyad]/` *(Branch: `modul-3/ad-soyad`)*
1. `[Ad]-[Soyad]-CAN-Bus-Sunum.pdf`
2. `CAN-Haberlesme.c` *(veya `CAN-Transmitter-Node.c` + `CAN-Receiver-Node.c` / `STM32-Projesi/` / `.py`)*
3. `CAN-Baglanti-Semasi.png` *(Bağlantı veya test diyagramı)*
4. `CAN-Test-Sonuclari.md` *(Kendi CAN mesaj tablon + normal akış ve timeout test çıktıları)*
