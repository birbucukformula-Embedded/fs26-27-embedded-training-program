# 🛰️ Modül 6: Telemetri, Veri Kaydı ve Yardımcı Sistemler

Bu modül, aracımızın temel sürüş ve güvenlik omurgası dışındaki **CAN2 tabanlı telemetri, veri kaydı ve yardımcı kontrol** yazılımlarını kapsar. `Kokpit Info STM32`, `IMU` ve `Rear Aux STM32` düğümlerinde çalışacak gömülü yazılım alt sistemlerine uzmanlaşma modülüdür.

---

## 🎯 Vizyon ve Amaç
Bir Formula Student yarış aracını yalnızca yürütmek yetmez; pist verilerini kaydetmek, pit alanından canlı izlemek ve motor/inverter/batarya soğutmasını akıllı biçimde yönetmek performans ve güvenilirlik için kritik önem taşır.

Bu modüldeki amacımız:
1. Kablosuz RF telemetri (**LoRa**), yüksek hızlı veri kaydı (**SD Kart Datalogger**), hareket sensörü (**IMU**) ve **Soğutma Kontrolü (Pompa & Fan PWM)** yazılım mimarilerini öğrenmek.
2. Kısıtlı bant genişliği, dosya bozulması ve sensör arızası gibi gerçek saha sorunlarına karşı dayanıklı gömülü yazılım yazmak.
3. Yeni üyelerin takım içindeki alt sistemlerden en az birinde doğrudan ürün çıkaran yazılım prototipi geliştirmesini sağlamak.

---

## 📚 1. Sunum Görevi: Araç Telemetri ve Yardımcı Yazılım Mimarisi

Aşağıdaki 4 başlığı **yazılım ve protokol** odağında araştırarak profesyonel bir sunum (PDF) hazırlayın:

1. **LoRa RF Telemetri Yazılımı (`Kokpit Info STM32`):**
   * LoRa neden Wi-Fi / Bluetooth yerine yarış pistinde tercih edilir? Bant genişliği (Spreading Factor / Airtime) kısıtı yazılım tasarımını nasıl etkiler?
   * Neden JSON/Metin yerine **ikili paketleme (Binary Struct + Header + CRC)** kullanılır? Paket kaybı (Packet Loss) ve sıra numarası (Sequence Number) takibi nasıl yapılır?
2. **SD Kart Datalogger Yazılımı (`Kokpit Info STM32`):**
   * SPI/SDIO üzerinden **FatFS** ile yüksek frekanslı loglama yaparken **Ring Buffer (Dairesel Tampon)** ve blok yazma neden gereklidir?
   * Araçta HV/LV gücü aniden kesildiğinde SD karttaki dosyanın bozulmaması için yazılımda hangi önlemler (`f_sync`, periyodik flush, yeni dosya numarası oluşturma) alınır?
   * *(FS Rules 2027 Notu: Takımın kendi telemetri datalogger'ı, organizasyonun yarışta taktığı resmi TS Data Logger `EV 4.6`'dan tamamen ayrıdır.)*
3. **IMU Veri İşleme (`CAN2 Node`):**
   * 6-eksenli IMU'dan (İvmeölçer + Jiroskop) okunan ham veriler nasıl ölçeklenir ve filtrelenir (Tamamlayıcı Filtre / Low-Pass)?
   * G-force (`ax, ay`) ve yaw rate verileri `CAN2` üzerinden nasıl paketlenir?
4. **Soğutma Sistemi Kontrolü ve Yardımcı Çıkışlar (`Rear Aux STM32`):**
   * Motor, inverter ve batarya sıcaklıklarına göre **Pompa & Fan PWM** hız kontrolü nasıl kurgulanır? *(FS Rules 2027 `T 11.11.1`: soğutma fanları dahil aktif hava cihazlarının toplam anma gücü maks. `500 W`.)*
   * **Histerezis (Hysteresis)** neden gereklidir? *(Fanın eşik sıcaklıkta sürekli açılıp kapanmasını önlemek için).*
   * **Fail-Safe Soğutma Kuralı:** Sıcaklık sensörü koparsa veya `CAN2` sıcaklık mesajı timeout olursa pompa ve fan yazılımı neden otomatik **`%100` (Tam Güç)** konumuna geçmelidir?
   * **Fren Lambası (`T 6.3.1`):** Fren lambasının yalnızca hidrolik fren değil, **elektrikli/rejeneratif fren (`EV 2.2.3`)** aktifken de yanması zorunluluğu `Rear Aux STM32` yazılımını nasıl etkiler?

---

## 🛠️ 2. Proje Çalışması: Alt Sistem Uzmanlık Prototipi (Seçmeli Parkur)

Aşağıdaki **3 yazılım parkurundan en az birini** seçerek tercihen **STM32F446ZE (NUCLEO-F446ZE + STM32CubeIDE / HAL C)** üzerinde (veya PC'de C/Python simülasyonuyla) çalışan ve test edilebilir bir prototip geliştirin:

### Parkur A — LoRa Paketleyici & SD Datalogger (`SPI/UART` + `SDIO/FatFS`)
* CAN2'den gelen örnek araç verilerini (Hız, SoC, Sıcaklık, VCU Durumu) sabit boyutlu bir **binary struct + CRC16** paketine dönüştüren encoder/decoder yazın.
* Verileri bir **Ring Buffer** üzerinden (STM32F446ZE `SDIO/SPI + FatFS` veya PC dosya simülasyonu) CSV/binary dosyaya kaydeden, her `N` kayıtta bir `f_sync`/flush yapan ve bozuk paketi/paket kaybını raporlayan yazılımı geliştirin.

### Parkur B — IMU Filtreleme ve CAN2 Paketleme (`I2C/SPI` + `bxCAN`)
* İvmeölçer ve jiroskop ham verisi (gerçek sensör veya test CSV'si) üzerinde gürültü azaltma + ofset (kalibrasyon) + basit açı/G-force hesabı uygulayın.
* Hesaplanan `ax`, `ay`, `yaw_rate` değerlerini Modül 3'teki kurallara uygun şekilde 8-byte `CAN2` payload'ına paketleyip geri çözün.

### Parkur C — Akıllı Soğutma Kontrolcüsü (`Rear Aux` — `STM32F446ZE Timer PWM` & Fail-Safe)
* Motor sıcaklığı, inverter sıcaklığı ve batarya sıcaklığı girdilerine göre **Pompa PWM (`%0–100`)** ve **Fan PWM (`%0–100`)** üreten histerezisli + lineer eğrili kontrol algoritması yazın (`TIMx_CHy` donanımsal PWM çıkışı + NUCLEO LED/seri port gözlemi).
* Herhangi bir sıcaklık sensörü aralık dışıysa veya CAN sıcaklık verisi `1000 ms` boyunca güncellenmezse (`HAL_GetTick()` timeout) soğutmayı otomatik **`%100` Fail-Safe** moduna alıp uyarı basın.

---

## 📦 Teslimat Yönergesi

Çalışmalarınızı Git üzerinden **ayrı bir branch** (`modul-6/ad-soyad`) açarak teslim edin:

* **Hedef Klasör:** `Modul-6-Telemetri-ve-Yardimci-Sistemler/submissions/[Ad]-[Soyad]/`
* **Klasör Örneği:** `Modul-6-Telemetri-ve-Yardimci-Sistemler/submissions/Zuleyha-Nur-Gunes/`

### Beklenen Dosyalar
1. `[Ad]-[Soyad]-Telemetri-Yardimci-Sunum.pdf` *(Sunum slaytları — maks. 10 MB)*
2. `Parkur-[A/B/C]-Yazilim.c` *(veya `.cpp` / `.py` / `.ino` ya da proje alt klasörü)*
3. `Sistem-Akis-Semasi.png` *(Seçilen parkurun yazılım mimari / veri akış diyagramı)*
4. `Test-Sonuclari-ve-Rapor.md` *(Normal çalışma + arıza/paket kaybı/timeout test senaryoları ve çıktıları)*

> ⚠️ **Hatırlatma:** Klasör ve dosya isimlerinde **BOŞLUK ve TÜRKÇE KARAKTER YASAKTIR**. Her kelimenin ilk harfi büyük olmalıdır (`PascalCase-Tireli`).
