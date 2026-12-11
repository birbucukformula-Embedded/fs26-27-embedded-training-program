# 🛡️ Modül 1: Formula Student Kuralları ve Yazılım Güvenliği

Bu modül, eğitim programımızın **başlangıç noktasıdır**. Kodlamaya ve haberleşmeye geçmeden önce resmi **[FS Rules 2027 v1.1](https://www.formulastudent.de/fileadmin/user_upload/all/2027/rules/FS_Rules_2027_v1.1.pdf)** kural kitapçığının yazılım güvenliği maddelerini ve elektrikli aracımızın temel çalışma mantığını öğretir.

> 💡 **Bilmediğin kısaltma varsa:** Ana sayfadaki **Kısaltma Sözlüğü** tablosuna bakabilirsin.

---

## 🎯 Vizyon ve Amaç
Formula Student yarışlarında güvenlik her zaman birincil önceliktir. Gaz pedalının takılı kalması, sensör kablosunun kopması, fren-gaz çakışması veya yüksek voltaj arızası gibi durumlarda aracın nasıl davranacağı kurallarla net olarak tanımlanmıştır.

Bu modüldeki amacımız:
1. Resmi **FS Rules 2027 v1.1** içindeki yazılım ve güvenlik kurallarını madde numaralarıyla öğrenmek.
2. **Donanımsal güvenlik** (`SDC`, `BSPD`, `IMD`, `TSAL`) ile **yazılımsal güvenlik** (`APPS kontrolü`, `VCU durum makinesi`) arasındaki farkı anlamak.
3. Sensör bağlantısına ihtiyaç duymadan, aracın çalışma durumlarını yöneten basit bir **VCU Durum Makinesi** simülasyonu yazmak.

---

## 📚 1. Sunum Görevi: Formula Student Kuralları ve Yazılım Güvenliği

Aşağıdaki başlıkları resmi **[FS Rules 2027 v1.1](https://www.formulastudent.de/fileadmin/user_upload/all/2027/rules/FS_Rules_2027_v1.1.pdf)** kitapçığından araştırarak sade ve anlaşılır bir sunum (PDF) hazırlayın:

1. **Gaz Pedalı Sensörleri — APPS (`T 11.8`):**
   * APPS nedir? Neden tek sensör yerine en az iki bağımsız sensör (`T 11.8.5`, örn. Makersan gaz pedalı) kullanılır?
   * İki sensörün farklı voltaj/eğim aralığında çalışması (`T 11.8.6`) neden zorunludur?
   * **Tutarlılık Kontrolü (`T 11.8.8` & `T 11.8.9`):** İki sensör arasında `%10`'dan fazla fark `100 ms`'den uzun sürerse yazılım ne yapmalıdır? Bu durumda yüksek voltajın (TS) tamamen kapanması zorunlu mudur, yoksa motor torkunu kesmek yeterli midir?
2. **Kritik Sinyaller — SCS (`T 11.9`) ve Kesme Hattı — SDC (`EV 6.1`):**
   * **SCS** ile **SDC** arasındaki fark nedir?
   * Bir kabloda açık devre (kopma), kısa devre, aralık dışı değer veya dijital/CAN haberleşme gecikmesi (`T 11.9.4`: en fazla `500 ms`) yaşandığında sistem nasıl davranmalıdır?
3. **BSPD (`T 11.6`) ve Yazılımsal Fren–Gaz Koruması:**
   * **BSPD (`T 11.6`):** Sert fren yapılırken motorlara `≥ 5 kW` güç gitmesi `500 ms`'den uzun sürerse ne yapar? Neden yazılım yerine **donanımsal** bir devre olmak zorundadır?
   * **Yazılımın Ek Koruması:** Yazılım BSPD'nin yerine geçemez; ancak pilot yanlışlıkla fren ve gaza aynı anda bastığında donanımsal BSPD'nin yüksek voltajı düşürmesini önlemek için VCU yazılımında önce torku kesmek neden faydalıdır?
4. **Aracın Açılış ve Sürüş Akışı (VCU Durum Makinesi):**
   * **Ön Şarj — Precharge (`EV 5.7`) ve Ana Röleler — AIR (`EV 5.6`):** İkinci AIR kapanmadan önce inverter tarafının neden batarya voltajının en az **`%95`**'ine doldurulması gerekir? Süre aşılırsa ne olur?
   * **Sürüşe Geçiş — R2D & RTDS (`EV 4.11` & `EV 4.12`):** Aracı sürüş moduna almak için neden hem frene basmak hem de ayrı bir butona basmak gerekir? Sürüşe geçerken çalan sesli uyarı (RTDS) kaç saniye sürmelidir?
   * **Acil Durum ve Yalıtım — IMD (`EV 6.3`) & SDC (`EV 6.1`):** Yalıtım veya BMS hatası oluştuğunda yüksek voltaj nasıl kesilir? Neden bu hatayı sürücü kokpitten sıfırlayamaz (`EV 6.1.6`)?
   * **Temel Güç Limitleri (`EV 2.2`):** Araç için izin verilen maksimum güç (`80 kW`), akım (`500 A`) ve geri vites kuralı nedir?
5. **Hafif Hata (Soft Fault) vs. Kritik Hata (Hard Fault):**
   * Sürüş sırasında yalnızca **torku sıfırlamamız** gereken yazılımsal hatalar (*APPS sapması, fren-gaz çakışması*) ile **tüm ana röleleri açmamız** gereken kritik hatalar (*SDC açık, IMD veya AMS hatası, Precharge zaman aşımı*) arasındaki farkı açıklayın.

> 📌 **İpucu:** Kuralları ezberlemek yerine **neden konulduklarını** (hangi kazayı önlediklerini) basit örneklerle ve akış şemalarıyla anlatın.

---

## 🛠️ 2. Proje Çalışması: VCU Güvenlik ve Durum Makinesi Simülasyonu

Bu proje **tamamen yazılımsal** bir simülasyondur; fiziksel sensör bağlamanız gerekmez. **STM32F446ZE (STM32CubeIDE / seri port)** üzerinde veya evde bilgisayarda (**C / C++ / Python**) geliştirilebilir:

> ⚠️ **Not:** Bu çalışma bir eğitim simülasyonudur; gerçek araçtaki donanımsal güvenlik devrelerinin (`SDC`, `BSPD`, `IMD`, `TSAL`) yerine geçmez.

### Proje Adımları
1. **Test Girdileri Oluşturma:**
   * Klavye, seri port veya test fonksiyonlarıyla şu değerleri simüle edin: `APPS_1` (`%0–100`), `APPS_2` (`%0–100`), `Brake` (`%0–100`), `TS_ON`, `SDC_OK`, `RTD_Btn`, `V_pack`, `V_dc`, `IMD_OK`, `AMS_OK`.
2. **Durum Makinesi (State Machine):**
   * Aşağıdaki geçişleri döngüyü kilitlemeden (non-blocking) kodlayın:
     * `LV_IDLE` → (`TS_ON && SDC_OK`) → `PRECHARGE`
     * `PRECHARGE` → (`V_dc >= 0.95 * V_pack`, `EV 5.7.1`) → `TS_ACTIVE` *(3 sn içinde dolmazsa → `HARD_FAULT`)*
     * `TS_ACTIVE` → (`RTD_Btn && Brake > %20`, `EV 4.11.7`) → `RTD_DRIVE` *(1–3 sn `RTDS_BUZZER_ON`, `EV 4.12.1`)*
     * Herhangi bir anda `SDC_OK`, `IMD_OK` veya `AMS_OK` bozulursa → `HARD_FAULT` (`Torque = 0`, `AIRs = OPEN`, manuel reset olmadan çıkılamaz).
3. **APPS Kontrolü (`T 11.8.8` & `T 11.8.9` — Soft Fault):**
   * `|APPS_1 - APPS_2| > %10` olduğunda süreyi sayan bir zamanlayıcı (`HAL_GetTick()` veya sistem saati) başlatın.
   * **Kural:** `HAL_Delay()` / `delay()` / `sleep()` ile programı durdurmak **yasaktır**.
   * Fark `100 ms`'den uzun sürerse torku hemen `%0` yapın (`APPS_ERROR`), ancak yüksek voltajı (AIR'ları) **kapatmayın**.
4. **Yazılımsal Fren–Gaz Koruması (Soft Fault):**
   * Fren basılıyken `APPS > %25` olursa torku `%0` yapın (`BRAKE_OVERRIDE`).
   * Fren bırakılsa bile gaz pedalı `%5`'in altına inene kadar torku kilitli tutun.
5. **Diyagram ve Test Raporu:**
   * Durum geçişlerini gösteren sade bir akış şeması çizin.
   * En az 5 senaryoyu (Normal Sürüş, Precharge Timeout, APPS `%10 / 100 ms`, Fren–Gaz Kilidi, IMD/AMS/SDC Hard Fault) çalıştırıp çıktılarını raporlayın.

---

## 📦 Teslimat Yönergesi

Çalışmalarınızı Git üzerinden **ayrı bir branch** (`modul-1/ad-soyad`) açarak teslim edin:

* **Hedef Klasör:** `Modul-1-FS-Kurallari-ve-Yazilim-Guvenligi/submissions/[Ad]-[Soyad]/`
* **Klasör Örneği:** `Modul-1-FS-Kurallari-ve-Yazilim-Guvenligi/submissions/Zuleyha-Nur-Gunes/`

### Beklenen Dosyalar
1. `[Ad]-[Soyad]-FS-Kurallari-Sunum.pdf` *(Sunum slaytları — maks. 10 MB)*
2. `VCU-Guvenlik-Simulasyonu.c` *(veya `STM32-Projesi/` alt klasörü / `.cpp` / `.py` kaynak kodu)*
3. `VCU-Durum-Diyagrami.png` *(veya `.pdf` — Durum makinesi / Akış şeması)*
4. `Test-Senaryolari-ve-Rapor.md` *(5 senaryonun test adımları ve çıktıları)*

> ⚠️ **Hatırlatma:** Klasör ve dosya isimlerinde **BOŞLUK ve TÜRKÇE KARAKTER YASAKTIR**. Her kelimenin ilk harfi büyük olmalıdır (`PascalCase-Tireli`).
