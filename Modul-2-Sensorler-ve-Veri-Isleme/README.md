# ⚙️ Modül 2: Sensörler, Mikrodenetleyiciler ve Veri İşleme

Bu modül, Modül 1'de öğrendiğimiz güvenlik kurallarının **gerçek gömülü yazılım ve sensör verileri** üzerinde nasıl hayata geçirildiğini ele alır. Mikrodenetleyici yazılım temellerini, analog/dijital sensör okumayı, gürültü filtrelemeyi ve fail-safe veri doğrulamayı kapsar.

---

## 🎯 Vizyon ve Amaç
Aracımızdaki `Front Pedal STM32` (Makersan APPS1/2, Fren Basınç Sensörü, Ön Tekerlek Hız Sensörü) ve `Rear Aux STM32` (Arka Tekerlek Hız Sensörü, Sıcaklık Sensörleri, LV Batarya) düğümleri sürekli olarak gerçek dünyadan ham veri okur. Ancak ham sensör verileri gürültülüdür ve kablo kopması/kısa devre gibi hatalara açıktır.

Bu modüldeki amacımız:
1. Mikrodenetleyici yazılım mimarisini (Timer, Interrupt, ADC, Polling vs. Non-blocking döngü) kavramak.
2. Ham analog ve darbe (pulse) sinyallerini fiziksel birimlere dönüştürüp dijital filtrelerle kararlı hale getirmek.
3. Sensör arızalarını (`0.5V–4.5V` çalışma bandı dışı, ani sıçrama, sıfır hız zaman aşımı) yazılımda güvenilir biçimde yakalamak.

---

## 📚 1. Sunum Görevi: Sensörler ve Mikrodenetleyici Yazılım Temelleri

Aşağıdaki başlıkları gömülü yazılım perspektifiyle araştırarak profesyonel bir sunum (PDF) hazırlayın:

1. **Mikrodenetleyici (MCU) Yazılım Temelleri:**
   * MCU ile mikroişlemci arasındaki temel fark nedir? Takımımızda neden **STM32** tabanlı dağıtık düğümler kullanıyoruz?
   * Clock hızı, Register, **Interrupt (Kesme)** ve **Timer** kavramları yazılımda ne işe yarar?
   * `HAL_Delay()` / `delay()` (blocking) ile `HAL_GetTick()` / donanımsal Timer tabanlı (non-blocking) zamanlama arasındaki fark nedir? Yarış aracında `HAL_Delay()` neden tehlikelidir?
2. **ADC (Analog-to-Digital Converter) ve Gerçek Sensör Bandı:**
   * **STM32F446ZE** üzerinde ADC çözünürlüğü (**12-bit: `0–4095`**), referans voltajı ($V_{ref} = 3.3\text{V}$), örnekleme zamanı (sampling time) ve **ADC + DMA** sürekli okuma mantığı ne anlama gelir?
   * Ham ADC sayısının voltaj ve fiziksel birime (örn. pedal yüzdesi `%0–100`, fren basıncı `bar`) dönüştürülmesi.
   * **SCS Bağlantısı (`0.5V–4.5V` → 3.3V Ölçekleme — `T 11.8.6`, `T 11.9.2`):** Makersan gaz pedalı (APPS) ve fren basınç sensörleri neden `0V–5V` yerine `0.5V–4.5V` aralığında çalıştırılır? STM32F446ZE ADC pinleri **maksimum 3.3V** kabul ettiği için `5V` sensör sinyalinin gerilim bölücüyle `0.33V–2.97V` bandına çekilmesi ve yazılımın açık devre / GND kısa devre / besleme kısa devresini nasıl ayırt ettiği.
3. **Dijital Giriş/Çıkış (GPIO), PWM ve Hız Sensörleri:**
   * Yazılımsal Pull-up / Pull-down yapılandırması ve *floating pin* riski.
   * **Tekerlek Hız Sensörleri (Darbe / Frekans Okuma):** Hall Effect veya indüktif hız sensöründen gelen darbeler **Timer Input Capture** veya **External Interrupt (EXTI)** ile nasıl okunur? Darbe periyodundan RPM ve km/h nasıl hesaplanır? Araç durduğunda (darbe gelmediğinde) hızın son değerde donmaması için timeout nasıl kurulur?
   * **PWM Çıkışı:** Duty cycle ve frekans kavramları (örn. soğutma fanı/pompası sürmek için).
4. **Sıcaklık ve Voltaj Dönüşümleri (Yazılım Tarafı):**
   * **NTC Sıcaklık Sensörü:** Doğrusal olmayan NTC verisi yazılımda **Lookup Table (LUT)** veya **Steinhart-Hart** formülüyle nasıl sıcaklığa çevrilir?
   * **LV Batarya İzleme (`T 11.7.7` notu):** Gerilim bölücüden okunan ADC değerinin yazılımda gerçek batarya voltajına ölçeklenmesi, kalibrasyonu ve LiFePO4 dışındaki lityum LV bataryalarda zorunlu voltaj (`500 ms`) / sıcaklık (`60 °C`, `1 s`) izleme mantığı.
5. **Dijital Sinyal Filtreleme:**
   * Ham ADC verisi neden doğrudan tork veya gösterge hesabına verilmez?
   * Yazılımsal filtre algoritmalarının karşılaştırması: **Hareketli Ortalama (Moving Average)**, **Üstel Hareketli Ortalama (EMA / Dijital LPF)** ve **Medyan Filtre** — gecikme (latency) ile kararlılık dengesi nasıl kurulur?

---

## 🛠️ 2. Proje Çalışması: Sensör Okuma, Filtreleme ve Fail-Safe

Teorik bilgileri tercihen takım kartımız **STM32F446ZE (NUCLEO-F446ZE + STM32CubeIDE / HAL C)** üzerinde uygulayın *(evde kartı olmayan üyeler başlangıç prototipini Wokwi / C simülasyonunda geliştirip atölyede STM32F446ZE'ye aktarabilir)*:

> ⚡ **Donanım Güvenliği Uyarısı:** STM32F446ZE'nin ADC girişleri **3.3 V** ile çalışır (`Vref = 3.3V`, 12-bit `0–4095`). Potansiyometreyi mutlaka kartın **3.3V** ve **GND** pinlerine bağlayın; ADC pinine doğrudan 5V vermeyin!

### Proje Adımları
1. **Sensör Bağlantısı ve Non-Blocking Örnekleme:**
   * Bir potansiyometreyi NUCLEO-F446ZE'nin `3.3V`–`GND` arasına ve bir ADC pinine (örn. `PA0 / ADC1_IN0`) bağlayın.
   * Sensörü `HAL_Delay()` kullanmadan sabit aralıkla (örn. `10 ms` / `100 Hz` — `HAL_GetTick()`, donanımsal `TIM` kesmesi veya `ADC + DMA` ile) okuyun.
2. **Gerçekçi Sensör Bandı (`0.33V–2.97V` @ 3.3V) ve SCS Hata Tespiti:**
   * 12-bit ham ADC değerini (`0–4095`) önce voltaja (`V = raw * 3.3f / 4095.0f`) çevirin.
   * `5V` sistemdeki `0.5V–4.5V` bandının `3.3V` karşılığı olan **`0.33V–2.97V`** aralığını geçerli çalışma bandı kabul edin.
   * Alt/üst güvenlik marjı dışındaki değerleri (`< 0.16V` açık devre/GND kısa devre, `> 3.13V` besleme kısa devresi) hata olarak yakalayın ve ST-LINK Virtual COM Port (USART3) üzerinden `[ERROR] SCS Out of Range!` çıktısı verip güvenli çıkış (`0%`) üretin.
   * Geçerli aralıktaki voltajı `%0–100` pedal veya basınç değerine haritalayın (clamping dahil).
3. **Dijital Filtreleme:**
   * Ham veri üzerine en az bir dijital filtre (**Moving Average** veya **EMA**) uygulayın.
   * Mümkünse simüle edilmiş gürültü (küçük rastgele sapma veya ani tekil sıçrama) ekleyerek filtrenin etkisini test edin.
4. **Gözlem ve Doğrulama:**
   * ST-LINK VCP seri port (Serial Terminal / Plotter veya STM32CubeMonitor) üzerinden ham veri, filtrelenmiş veri ve hata durumunu eşzamanlı gözlemleyip kaydedin.
5. **(Opsiyonel / Ek Görev — Tekerlek Hızı):**
   * NUCLEO-F446ZE üzerindeki kullanıcı butonunu (`PC13` EXTI) veya harici kare dalgayı **Timer Input Capture (`TIMx_CHy`)** ile okuyup darbe periyodundan RPM hesaplayın; `500 ms` boyunca darbe gelmezse hızı otomatik `0 RPM` yapın.

---

## 📦 Teslimat Yönergesi

Çalışmalarınızı Git üzerinden **ayrı bir branch** (`modul-2/ad-soyad`) açarak teslim edin:

* **Hedef Klasör:** `Modul-2-Sensorler-ve-Veri-Isleme/submissions/[Ad]-[Soyad]/`
* **Klasör Örneği:** `Modul-2-Sensorler-ve-Veri-Isleme/submissions/Zuleyha-Nur-Gunes/`

### Beklenen Dosyalar
1. `[Ad]-[Soyad]-Sensorler-Sunum.pdf` *(Sunum slaytları — maks. 10 MB)*
2. `Sensor-Okuma-Filtreleme.c` *(veya `STM32-Projesi/` alt klasörü / `.cpp` / `.ino` kaynak kodu)*
3. `Devre-Semasi.png` *(Wokwi / Tinkercad bağlantı görüntüsü veya şema)*
4. `Test-Sonuclari-ve-Rapor.md` *(Ham vs. filtrelenmiş veri grafiği/ekran görüntüsü ve SCS hata testi kanıtı)*

> ⚠️ **Hatırlatma:** Klasör ve dosya isimlerinde **BOŞLUK ve TÜRKÇE KARAKTER YASAKTIR**. Her kelimenin ilk harfi büyük olmalıdır (`PascalCase-Tireli`).
