# ⚙️ Modül 2: Sensörler, Mikrodenetleyiciler ve Veri İşleme

Bu modül, Modül 1'de öğrendiğimiz güvenlik mantığını **gerçek sensör verisi ve mikrodenetleyici yazılımıyla** birleştirir. Kartımızın (**STM32F446ZE**) temel özelliklerini, analog/dijital sensör okumayı, gürültü filtrelemeyi ve kablo kopması tespitini kapsar.

---

## 🎯 Vizyon ve Amaç
Yarış aracındaki pedal, fren basıncı, tekerlek hızı ve sıcaklık sensörlerinden gelen ham veriler elektriksel gürültü içerir ve doğrudan kullanılmaya uygun değildir. Ayrıca bir sensör kablosu koptuğunda yazılımın bunu hemen fark etmesi gerekir.

Bu modüldeki amacımız:
1. Mikrodenetleyici yazılım temellerini (Zamanlayıcı, Kesme, ADC ve bloklamayan kod yazma) öğrenmek.
2. Ham sensör değerini anlamlı fiziksel birime (voltaj, yüzde, hız, sıcaklık) çevirip dijital filtrelerle kararlı hale getirmek.
3. Sensör kopması veya kısa devre durumlarını yazılımda güvenli biçimde yakalamak.

---

## 📚 1. Sunum Görevi: Sensörler ve Mikrodenetleyici Yazılım Temelleri

Aşağıdaki başlıkları araştırarak anlaşılır bir sunum (PDF) hazırlayın:

1. **Mikrodenetleyici (MCU) Temelleri:**
   * Mikrodenetleyici nedir, bilgisayardaki işlemciden (CPU) farkı nedir?
   * Saat hızı (Clock), **Kesme (Interrupt)** ve **Zamanlayıcı (Timer)** yazılımda ne işe yarar?
   * `HAL_Delay()` / `delay()` ile programı durdurmak yerine neden **bloklamayan (non-blocking)** zamanlama (`HAL_GetTick()` / Timer) kullanırız?
2. **Analog Sensör Okuma (ADC) ve Kablo Kopması Tespiti:**
   * ADC nedir? **STM32F446ZE**'nin **12-bit ADC (`0–4095`)** çözünürlüğü ve **3.3 V** çalışma voltajı ne anlama gelir?
   * Ham ADC sayısı yazılımda nasıl voltaja ve `%0–100` pedal/basınç değerine çevrilir?
   * **Güvenlik Bandı (`T 11.8.6`, `T 11.9.2`):** Gaz pedalı ve fren sensörleri neden tam `0V` ile besleme voltajı arasında değil de alt ve üstten küçük bir pay bırakılarak (örneğin 5V sistemde `0.5V–4.5V`, 3.3V sistemde `0.33V–2.97V`) çalıştırılır? Yazılım kablo kopması ile kısa devreyi bu sayede nasıl anlar?
3. **Dijital Pinler (GPIO), PWM ve Tekerlek Hızı:**
   * Pull-up / Pull-down direnci nedir, boşta bırakılan (floating) pin neden sorun çıkarır?
   * **Tekerlek Hız Sensörü:** Dönen tekerlekten gelen darbeler (pulse) sayılarak RPM ve `km/h` nasıl hesaplanır? Araç durduğunda (yeni darbe gelmediğinde) hızın ekranda donmaması için ne yapılır?
   * **PWM:** Dijital bir pinle fan veya pompa hızı nasıl kontrol edilir?
4. **Sıcaklık ve Batarya Voltajı Okuma:**
   * **NTC Sıcaklık Sensörü:** Direnci sıcaklıkla doğrusal değişmeyen bir NTC'nin değeri yazılımda nasıl sıcaklığa (`°C`) çevrilir? (Tablo / Lookup Table mantığı).
   * **LV Batarya Voltajı (`T 11.7.7`):** Yüksek voltajı kartın okuyabileceği `3.3 V` sınırına indirdikten sonra yazılımda gerçek voltaja nasıl geri ölçekleriz?
5. **Gürültü ve Dijital Filtreleme:**
   * Ham ADC verisi neden dalgalı gelir?
   * **Hareketli Ortalama (Moving Average)**, **Üstel Filtre (EMA)** ve **Medyan Filtre** nasıl çalışır? Fazla filtreleme yaparsak sistem neden yavaşlar (gecikme / latency)?

---

## 🛠️ 2. Proje Çalışması: Sensör Okuma, Filtreleme ve Hata Tespiti

Uygulamayı tercihen takım kartımız **STM32F446ZE (NUCLEO-F446ZE + STM32CubeIDE)** üzerinde yapın *(evde kartı olmayan üyeler başlangıç prototipini Wokwi / C simülasyonunda geliştirip atölyede karta aktarabilir)*:

> ⚡ **Kart Güvenliği:** STM32F446ZE pinleri **3.3 V** ile çalışır. Potansiyometreyi mutlaka kartın **3.3V** ve **GND** pinlerine bağlayın; ADC pinine doğrudan **5V vermeyin**.

### Proje Adımları
1. **Sensör Bağlantısı ve Düzenli Okuma:**
   * Bir potansiyometreyi kartın `3.3V`–`GND` pinlerine ve bir ADC girişine (örn. `PA0`) bağlayın.
   * Sensörü `HAL_Delay()` kullanmadan her `10 ms`'de bir (`100 Hz`) okuyun.
2. **Voltaj Dönüşümü ve Kablo Kopması (SCS) Tespiti:**
   * 12-bit ham ADC değerini (`0–4095`) voltaja çevirin (`V = raw * 3.3f / 4095.0f`).
   * Geçerli çalışma bandını **`0.33V–2.97V`** kabul edin ve bunu `%0–100` pedal değerine çevirin.
   * Değer **`< 0.16V`** (kablo kopması/GND kısa devre) veya **`> 3.13V`** (besleme kısa devresi) olursa seri porta `[ERROR] SCS Out of Range!` yazdırıp çıkışı güvenli değere (`0%`) çekin.
3. **Filtreleme Uygulaması:**
   * Ham veri üzerine **Moving Average** (ör. son 10 örnek) veya **EMA** filtresi uygulayın.
   * Ham değer ile filtrelenmiş değeri seri portta yan yana yazdırıp farkı gözlemleyin.
4. **(Opsiyonel / Ek Görev — Tekerlek Hızı):**
   * Kart üzerindeki kullanıcı butonunu (`PC13`) veya bir darbe sinyalini kesme (Interrupt) ile okuyup basit bir RPM hesabı yapın; `500 ms` darbe gelmezse hızı `0` yapın.

---

## 📦 Teslimat Yönergesi

Çalışmalarınızı Git üzerinden **ayrı bir branch** (`modul-2/ad-soyad`) açarak teslim edin:

* **Hedef Klasör:** `Modul-2-Sensorler-ve-Veri-Isleme/submissions/[Ad]-[Soyad]/`
* **Klasör Örneği:** `Modul-2-Sensorler-ve-Veri-Isleme/submissions/Zuleyha-Nur-Gunes/`

### Beklenen Dosyalar
1. `[Ad]-[Soyad]-Sensorler-Sunum.pdf` *(Sunum slaytları — maks. 10 MB)*
2. `Sensor-Okuma-Filtreleme.c` *(veya `STM32-Projesi/` alt klasörü / `.cpp` / `.ino` kaynak kodu)*
3. `Devre-Semasi.png` *(Bağlantı görüntüsü veya sade şema)*
4. `Test-Sonuclari-ve-Rapor.md` *(Ham vs. filtrelenmiş veri çıktısı ve SCS hata testi kanıtı)*

> ⚠️ **Hatırlatma:** Klasör ve dosya isimlerinde **BOŞLUK ve TÜRKÇE KARAKTER YASAKTIR**. Her kelimenin ilk harfi büyük olmalıdır (`PascalCase-Tireli`).
