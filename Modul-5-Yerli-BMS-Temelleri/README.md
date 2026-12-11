# 🔋 Modül 5: Yerli BMS (AMS) Yazılım Temelleri

Bu modül, elektrikli yarış aracımızın batarya paketini koruyan ve yöneten **Yerli BMS (Formula Student terminolojisinde AMS — Accumulator Management System)** sisteminin **gömülü yazılım** tarafına giriş niteliğindedir. Önce *"BMS yazılımı ne iş yapar?"* temelini oturtur, ardından koruma, durum makinesi, dengeleme, dinamik akım limiti ve çift CAN haberleşme mantığını uygulamaya döker.

---

## 🎯 Vizyon ve Amaç
Batarya paketi aracın en pahalı ve güvenlik açısından en kritik bileşenidir. Donanım ekibi voltaj/sıcaklık ölçüm kartlarını ve izolasyon katmanını hazırlarken, **yazılım ekibi** bu verileri sürekli doğrulamak, sınır aşımlarında milisaniyeler içinde koruma kararı vermek, hücreleri dengede tutmak ve **DTI 550HV** inverter'a anlık güç/akım limitlerini iletmekle sorumludur.

Bu modüldeki amacımız:
1. BMS (AMS) yazılımının temel görevlerini ve resmi **[FS Rules 2027 v1.1](https://www.formulastudent.de/fileadmin/user_upload/all/2027/rules/FS_Rules_2027_v1.1.pdf)** (`EV 5.8`, `EV 6.1`, `EV 7.1–7.2`) yazılım gereksinimlerini öğrenmek.
2. Hücre voltajı/sıcaklık doğrulama, **voltage-sag debounce (`EV 5.8.10`: voltaj/akım `≤ 500 ms`, sıcaklık `≤ 1 s`)**, **BMS Durum Makinesi (FSM)** ve **latching fault** mantığını kavramak.
3. **SoC tahmini**, **pasif balancing** ve **dinamik akım kısma (DCL — Derating)** algoritmalarını donanımdan bağımsız bir yazılım simülasyonuyla kodlayıp test etmek.

---

## 📚 1. Sunum Görevi: BMS (AMS) Yazılım Mimarisi ve Algoritmaları

Aşağıdaki başlıkları **gömülü yazılım** odağıyla araştırarak profesyonel bir sunum (PDF) hazırlayın:

1. **BMS (AMS) Yazılımı Ne İş Yapar ve FS Rules 2027 (`EV 5.8`, `EV 6.1`, `EV 7.2`):**
   * Lityum-iyon / LiPo hücrelerin güvenli çalışma sınırları (Over-Voltage, Under-Voltage, Over-Temperature `≤ 60 °C` `EV 5.8.4`, Over-Current `≤ 500 A` / `80 kW` `EV 2.2`) ve termal kaçak riski.
   * `EV 5.8.1` ve `EV 5.8.3`'e göre AMS ne zaman ve neleri kesintisiz izlemek zorundadır? *(LVS aktifken veya şarjda `EV 7.1.6`; tüm hücre voltajları, TS akımı ve lityum hücrelerde en az **%30** eşit dağılımlı hücre sıcaklığı).*
   * **`EV 5.8.10` Tepki Süreleri:** Kritik sınır aşıldığında AMS'nin SDC'yi en geç kaç ms içinde açması zorunludur? *(Voltaj ve akım için **`500 ms`**, sıcaklık için **`1 s`**).*
   * **Open-Wire, Latching ve İzleme Arayüzü:** Ölçüm bağlantısı koparsa SDC açma (`EV 5.8.13`), AMS/IMD kaynaklı SDC kilidinin yalnızca araç başında sürücü olmayan kişi tarafından resetlenmesi (`EV 6.1.6`), kokpitte kırmızı `"AMS"` LED'i (`EV 5.8.12`) ve tüm değerlerin tek bir arayüzde (örn. laptop bağlantısıyla) görüntülenebilmesi zorunluluğu (`EV 5.8.15`).
2. **Veri Okuma, Doğrulama ve Hata Filtreleme (Yazılım Tarafı):**
   * Hücre ölçüm entegresinden (AFE) veya NTC'lerden gelen ham verilerin yazılımda birimlendirilmesi ve veri bütünlüğü doğrulaması (**CRC / PEC**).
   * **Open-Wire (Kablo Kopması) Tespiti:** Yazılım gerçek bir düşük voltaj ile kopuk ölçüm hattını nasıl ayırt eder?
   * **Voltage Sag & Debounce:** Araç tam gazda yüksek akım çekerken oluşan anlık voltaj çökmesinin yanlışlıkla Under-Voltage hatası tetiklememesi için debounce zamanlayıcısı nasıl tasarlanır?
3. **BMS Durum Makinesi (FSM) ve Watchdog:**
   * Tipik bir BMS yazılım durum makinesi (`INIT → IDLE → ACTIVE/DRIVE → CHARGING → BALANCING → FAULT`) nasıl kurgulanır?
   * MCU yazılımı kilitlenirse sistemin güvenli kalması için **Watchdog / Heartbeat** mantığı nasıl çalışır?
4. **Temel BMS Yazılım Algoritmaları:**
   * **SoC (State of Charge) Tahmini:** Açık Devre Voltajı (**OCV** lookup table) neden yük altında tek başına yanılır? **Coulomb Counting** (akım integrasyonu) nasıl çalışır ve drift (kayma) hatası nasıl düzeltilir?
   * **Hücre Dengeleme (Cell Balancing):** Pasif vs. Aktif dengeleme farkı nedir? Yazılım voltaj ölçümü yaparken balans komutunu neden geçici olarak durdurmalıdır?
   * **Dinamik Akım Limiti (DCL / CCL — Derating):** En düşük hücre voltajı veya en yüksek sıcaklık sınıra yaklaştığında aracı pistte aniden kapatmak yerine **DTI 550HV** inverter'a gönderilen maksimum akım limiti yazılımda nasıl kademeli düşürülür?
5. **Çift CAN Veri Dağıtımı ve Kalıcı Hata Kaydı (Blackbox):**
   * Takım mimarimizde BMS neden çift CAN portludur?
     * **CAN1 (500 kbps — Kritik):** Sadece özet ve kontrol verileri (Pack V/I, Min/Max Hücre V, Max Temp, DCL/CCL, Fault Flags).
     * **CAN2 (250 kbps — Telemetri):** Tüm hücre voltajlarının ve sıcaklıkların **CAN Multiplexing** ile sıralı paketlenmesi.
   * Araç pistte kapandığında arıza sebebini bulabilmek için son hata kodu ve anlık min/max değerler kalıcı belleğe (Flash/EEPROM) nasıl loglanır?

---

## 🛠️ 2. Proje Çalışması: BMS İzleme, Koruma ve Dengeleme Simülasyonu

Tercihen **STM32F446ZE (NUCLEO-F446ZE + STM32CubeIDE / HAL C + ST-LINK VCP)** üzerinde çalışan (veya evde PC'de **C / C++ / Python** ile geliştirilip karta taşınabilen) modüler bir BMS yazılım çekirdeği geliştirin:

### Proje Adımları
1. **Sanal Batarya Paketi:**
   * En az **12 seri hücre voltajı** (`cell_v[12]`) ve **4 NTC sıcaklığı** (`cell_t[4]`) tutan bir veri yapısı (`struct`) oluşturun.
   * Normal sürüş ve arıza senaryolarını test edebilmek için değerleri fonksiyonlarla veya seri port/konsol üzerinden değiştirebilir hale getirin.
2. **Paket Özeti Hesaplama:**
   * Her döngüde `Min V`, `Max V`, `Delta V (Max - Min)`, `Pack V` (toplam voltaj) ve `Max Temp` değerlerini hesaplayın.
3. **Hata Tespiti, Debounce (`EV 5.8.10` uyumlu) ve Latching SDC Koruması:**
   * Aşağıdaki limitleri non-blocking zamanlayıcıyla (`HAL_GetTick()` / Timer — `HAL_Delay()` yasak) denetleyin (debounce süreleri kural tavanı altında kalmalıdır — örn. voltaj için `200 ms < 500 ms`, sıcaklık için `500 ms < 1000 ms`):
     * **Over-Voltage:** Herhangi bir hücre `> 4.20 V`
     * **Under-Voltage:** Herhangi bir hücre `< 2.80 V`
     * **Over-Temperature (`EV 5.8.4`):** Herhangi bir NTC `> 60.0 °C`
     * **Open-Wire / Sensör Hatası (`EV 5.8.13`):** Herhangi bir hücre `<= 0.10 V` veya `>= 5.00 V` (ya da NTC aralık dışı)
   * Debounce süresi dolduğunda `FAULT` durumuna geçin, `SDC_OK = false` (`SDC_OPEN`) üretin ve **harici manuel reset (`EV 6.1.6`) + tüm değerler normale dönmeden** hatadan çıkmayın (Latching).
4. **Pasif Balancing Karar Algoritması:**
   * Sistem hatasızken ve `Delta V > 20 mV` ise, en düşük hücreden eşik kadar yüksek olan hücreleri seçip bir **`balancing_mask`** (bitmask, örn. `0b000010000100`) üretin.
5. **Dinamik Akım Limiti (DCL — Derating) Fonksiyonu:**
   * En düşük hücre voltajı `3.20 V` altına düştükçe veya en yüksek sıcaklık `50 °C` üstüne çıktıkça izin verilen maksimum deşarj akımını (örn. `100 A`'den `0 A`'e) kademeli azaltan bir fonksiyon yazın.
6. **(Opsiyonel / İleri Seviye — STM32F446ZE Çift bxCAN):**
   * 12 hücre voltajını `uint16_t` (`mV`) formatında **CAN Multiplexing** ile `CAN2` 8-byte çerçevelerine (her frame'de 1 byte `mux_id` + 3 hücre = 7 byte), kritik özet ve `DCL` limitini `CAN1` çerçevesine paketleyin (`CAN_MODE_LOOPBACK` ile tek NUCLEO-F446ZE üzerinde bile test edilebilir) **veya** basit **Coulomb Counting** ile SoC (%) takibi ekleyin.

---

## 📦 Teslimat Yönergesi

Çalışmalarınızı Git üzerinden **ayrı bir branch** (`modul-5/ad-soyad`) açarak teslim edin:

* **Hedef Klasör:** `Modul-5-Yerli-BMS-Temelleri/submissions/[Ad]-[Soyad]/`
* **Klasör Örneği:** `Modul-5-Yerli-BMS-Temelleri/submissions/Zuleyha-Nur-Gunes/`

### Beklenen Dosyalar
1. `[Ad]-[Soyad]-BMS-Sunum.pdf` *(Sunum slaytları — maks. 10 MB)*
2. `BMS-Koruma-Simulasyonu.c` *(veya `.cpp` / `.py` / `.ino` ya da proje alt klasörü)*
3. `BMS-Yazilim-Mimarisi.png` *(BMS FSM + Çift CAN veri akış diyagramı)*
4. `BMS-Test-Senaryolari.md` *(Normal, Voltage Sag debounce, OV, UV, OT, Open-Wire, Balancing ve DCL test çıktıları)*

> ⚠️ **Hatırlatma:** Klasör ve dosya isimlerinde **BOŞLUK ve TÜRKÇE KARAKTER YASAKTIR**. Her kelimenin ilk harfi büyük olmalıdır (`PascalCase-Tireli`).
