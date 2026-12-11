# 🔋 Modül 5: Yerli BMS (AMS) Yazılım Temelleri

Bu modül, elektrikli aracımızın batarya paketini koruyan **Yerli BMS (FS kurallarında AMS — Accumulator Management System)** sisteminin **yazılım tarafına** giriş niteliğindedir. Önce *"BMS nedir ve yazılımı ne iş yapar?"* temelini öğretir, ardından koruma, durum makinesi, dengeleme ve akım kısma mantığını basit bir simülasyonla uygulatır.

---

## 🎯 Vizyon ve Amaç
Batarya paketi aracın en hassas ve güvenlik açısından en kritik parçasıdır. Donanım ekibi ölçüm kartlarını ve izolasyonu tasarlarken, **yazılım ekibi** hücre voltajlarını ve sıcaklıklarını sürekli denetler, tehlike anında koruma çıkışı verir, hücreleri dengeler ve motor sürücüye (`DTI 550HV`) ne kadar akım çekebileceğini bildirir.

Bu modüldeki amacımız:
1. BMS yazılımının ne işe yaradığını ve resmi **[FS Rules 2027 v1.1](https://www.formulastudent.de/fileadmin/user_upload/all/2027/rules/FS_Rules_2027_v1.1.pdf)** (`EV 5.8`) temel kurallarını öğrenmek.
2. Hücre voltaj/sıcaklık korumasını, anlık voltaj çökmesi filtresini (debounce) ve **BMS Durum Makinesini** kavramak.
3. **SoC (Doluluk)**, **hücre dengeleme (Balancing)** ve **kademeli akım kısma (Derating)** algoritmalarını yazılımda simüle etmek.

---

## 📚 1. Sunum Görevi: BMS (AMS) Yazılımı ve Temel Kavramlar

Aşağıdaki başlıkları **gömülü yazılım** odağıyla araştırarak anlaşılır bir sunum (PDF) hazırlayın:

1. **BMS (AMS) Nedir ve Temel FS Rules 2027 Kuralları (`EV 5.8`):**
   * Lityum batarya hücreleri neden aşırı şarj (Over-Voltage), aşırı deşarj (Under-Voltage) ve aşırı ısınmadan (`> 60 °C`, `EV 5.8.4`) korunmak zorundadır?
   * `EV 5.8.3`'e göre AMS hangi büyüklükleri sürekli izlemek zorundadır? *(Tüm hücre voltajları, toplam akım ve hücrelerin en az **%30'unun** sıcaklığı).*
   * **`EV 5.8.10` Tepki Süreleri:** Sınır aşıldığında AMS'nin `SDC`'yi en geç kaç ms içinde açması gerekir? *(Voltaj ve akım için **`500 ms`**, sıcaklık için **`1 s`**).*
   * Kablo/sensör kopmasında `SDC` açılması (`EV 5.8.13`), hatanın kilitlenip sadece araç başında manuel resetlenmesi (`EV 6.1.6`) ve tüm verilerin bir laptop ekranında görüntülenebilmesi (`EV 5.8.15`) ne demektir?
2. **Veri Doğrulama ve Anlık Voltaj Çökmesi (Voltage Sag):**
   * Araç aniden tam gaz verdiğinde hücre voltajı kısa süreliğine düşer (**Voltage Sag**). Yazılım bu anlık düşüşte aracı yanlışlıkla kapatmamak için **debounce (bekleme filtresi)** süresini nasıl seçer (`EV 5.8.10` sınırını aşmadan)?
   * Ölçüm hattı koptuğunda (Open-Wire) yazılım bunu normal düşük voltajdan nasıl ayırt eder?
3. **BMS Durum Makinesi (FSM):**
   * Bir BMS yazılımı hangi temel durumlar arasında geçiş yapar? (`INIT → IDLE → DRIVE → CHARGING → BALANCING → FAULT`).
   * BMS yazılımı kilitlenirse aracın güvende kalması için **Watchdog** mantığı ne işe yarar?
4. **Temel BMS Algoritmaları (Kavramsal Düzey):**
   * **SoC (Batarya Doluluğu %):** Sadece voltaja bakarak doluluk ölçmek neden yük altında yanılır? Akımı zamanla toplayarak ölçme (**Coulomb Counting**) nasıl çalışır?
   * **Hücre Dengeleme (Balancing):** Hücreler arasındaki voltaj farkı neden giderilir? Pasif ve aktif dengeleme arasındaki fark nedir? Voltaj okunurken dengeleme neden kısa süre durdurulur?
   * **Kademeli Akım Kısma (DCL / Derating):** Batarya bitmeye veya ısınmaya yaklaştığında aracı bir anda durdurmak yerine motor sürücüye (`DTI 550HV`) gönderilen maksimum akım limiti nasıl yumuşakça azaltılır?
5. **Çift CAN Veri Dağıtımı ve Hata Kaydı:**
   * Takım mimarimizde BMS neden **CAN1**'den sadece kritik özet ve akım limitini, **CAN2**'den ise tüm hücre voltajlarını ve sıcaklıklarını yollar?
   * Araç pistte durduğunda *"hangi hücre yüzünden kapandı?"* sorusunu cevaplamak için son hata bilgisinin kalıcı hafızaya kaydedilmesi neden önemlidir?

---

## 🛠️ 2. Proje Çalışması: BMS İzleme, Koruma ve Dengeleme Simülasyonu

**STM32F446ZE (STM32CubeIDE / C)** üzerinde veya evde bilgisayarda (**C / C++ / Python**) çalışan modüler bir BMS yazılım simülasyonu yazın:

### Proje Adımları
1. **Sanal Batarya Paketi:**
   * **12 hücre voltajı** (`cell_v[12]`) ve **4 sıcaklık değeri** (`cell_t[4]`) tutan bir veri yapısı (`struct`) oluşturun.
   * Normal çalışma ve arıza senaryolarını test edebilmek için bu değerleri kolayca değiştirebilin.
2. **Özet Hesaplama:**
   * Her döngüde `Min Voltaj`, `Max Voltaj`, `Voltaj Farkı (Delta V)`, `Toplam Voltaj` ve `Max Sıcaklık` değerlerini hesaplayın.
3. **Koruma, Debounce (`EV 5.8.10` uyumlu) ve Hata Kilidi (Latching):**
   * `HAL_Delay()` kullanmadan (`HAL_GetTick()` veya zaman sayacıyla) şu sınırları denetleyin *(voltaj için `200 ms < 500 ms`, sıcaklık için `500 ms < 1000 ms` debounce)*:
     * **Aşırı Voltaj:** Herhangi bir hücre `> 4.20 V`
     * **Düşük Voltaj:** Herhangi bir hücre `< 2.80 V`
     * **Aşırı Sıcaklık (`EV 5.8.4`):** Herhangi bir sensör `> 60.0 °C`
     * **Kablo Kopması (`EV 5.8.13`):** Herhangi bir hücre `<= 0.10 V` veya `>= 5.00 V`
   * Hata süresi dolduğunda `FAULT` durumuna geçin (`SDC_OPEN`) ve **manuel reset + tüm değerler normale dönmeden** hatadan çıkmayın.
4. **Basit Dengeleme Kararı (Pasif Balancing):**
   * Hata yokken en yüksek ve en düşük hücre farkı `> 20 mV` ise, fazla dolu hücreleri seçen bir `balancing_mask` (ör. `0b000010000100`) üretin.
5. **Kademeli Akım Kısma (DCL):**
   * En düşük hücre voltajı `3.20 V` altına indikçe veya sıcaklık `50 °C` üstüne çıktıkça izin verilen maksimum akımı (ör. `100 A → 0 A`) kademeli azaltan basit bir fonksiyon yazın.
6. **(Opsiyonel / İleri Seviye):**
   * 12 hücre voltajını **CAN Multiplexing** ile 8-byte CAN mesajlarına paketleyin (tek **NUCLEO-F446ZE** üzerinde `CAN_MODE_LOOPBACK` ile test edilebilir) **veya** basit **Coulomb Counting** ile `SoC (%)` takibi ekleyin.

---

## 📦 Teslimat Yönergesi

Çalışmalarınızı Git üzerinden **ayrı bir branch** (`modul-5/ad-soyad`) açarak teslim edin:

* **Hedef Klasör:** `Modul-5-Yerli-BMS-Temelleri/submissions/[Ad]-[Soyad]/`
* **Klasör Örneği:** `Modul-5-Yerli-BMS-Temelleri/submissions/Zuleyha-Nur-Gunes/`

### Beklenen Dosyalar
1. `[Ad]-[Soyad]-BMS-Sunum.pdf` *(Sunum slaytları — maks. 10 MB)*
2. `BMS-Koruma-Simulasyonu.c` *(veya `STM32-Projesi/` / `.cpp` / `.py`)*
3. `BMS-Yazilim-Mimarisi.png` *(BMS durum makinesi ve veri akış şeması)*
4. `BMS-Test-Senaryolari.md` *(Normal, Voltage Sag, OV/UV/OT, Kablo Kopması, Dengeleme ve DCL test çıktıları)*

> ⚠️ **Hatırlatma:** Klasör ve dosya isimlerinde **BOŞLUK ve TÜRKÇE KARAKTER YASAKTIR**. Her kelimenin ilk harfi büyük olmalıdır (`PascalCase-Tireli`).
