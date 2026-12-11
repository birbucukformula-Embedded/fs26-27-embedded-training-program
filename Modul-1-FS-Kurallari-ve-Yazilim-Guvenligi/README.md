# 🛡️ Modül 1: Formula Student Kuralları ve Yazılım Güvenliği

Bu modül, eğitim programımızın **başlangıç noktasıdır**. Teknik kodlamaya ve haberleşmeye geçmeden önce resmi **[FS Rules 2027 v1.1](https://www.formulastudent.de/fileadmin/user_upload/all/2027/rules/FS_Rules_2027_v1.1.pdf)** kural kitapçığının yazılım güvenliğini ilgilendiren kritik maddelerini ve elektrikli yarış aracımızın **VCU (Vehicle Control Unit) durum makinesi** mantığını öğretir.

---

## 🎯 Vizyon ve Amaç
Formula Student yarışlarında hız kadar güvenlik de birincil önceliktir. Gaz pedalının takılı kalması, sensör kablosunun kopması, fren-gaz çakışması veya yüksek voltaj (HV) arızası gibi durumlarda yazılımın nasıl davranacağı kurallarla kesin olarak belirlenmiştir.

Bu modüldeki amacımız:
1. Resmi **FS Rules 2027 v1.1** (`T` ve `EV` bölümleri) içindeki yazılım ve güvenlik kurallarını güncel madde numaralarıyla öğrenmek.
2. Donanımsal güvenlik (`BSPD`, `SDC`, `TSAL`, `IMD`) ile yazılımsal güvenlik (`APPS Plausibility`, `VCU FSM`, `Torque Derating`) arasındaki sınırı netleştirmek.
3. Donanım veya ADC gerektirmeden, arıza senaryolarında aracı güvenli duruma alan bir **VCU Durum Makinesi (Finite State Machine)** algoritmasını yazılımda simüle etmek.

---

## 📚 1. Sunum Görevi: Formula Student Kuralları ve Yazılım Güvenliği

Aşağıdaki başlıkları resmi **[FS Rules 2027 v1.1](https://www.formulastudent.de/fileadmin/user_upload/all/2027/rules/FS_Rules_2027_v1.1.pdf)** kitapçığından madde numaralarını doğrudan kaynak göstererek araştırın ve profesyonel bir sunum (PDF) hazırlayın:

1. **APPS (Accelerator Pedal Position Sensor) ve Plausibility Kuralları (`T 11.8`):**
   * APPS nedir ve neden en az iki bağımsız sensör (`T 11.8.5`, örn. Makersan çift kanallı gaz pedalı) kullanılır?
   * Analog sensörlerin **farklı ve kesişmeyen (non-intersecting) transfer fonksiyonlarına** sahip olması ve sinyal hatları birbirine kısa devre olursa implausibility üretmesi kuralı (`T 11.8.6`) neden vardır?
   * **APPS Plausibility (`T 11.8.8` & `T 11.8.9`):** İki sensör arasında **10 yüzde puanından (`>10%`)** fazla pedal hareketi sapması veya `T 11.9` arızası **`>100 ms`** sürerse ne yapılmalıdır? Kural neden TS'yi tamamen kapatmayı (AIR açmayı) zorunlu tutmaz, motor gücünü kesmeyi yeterli görür?
   * Pedal tamamen serbestken tekerlek torku ne olmalıdır (`T 11.8.12`: `≤ 0 N·m`)?
2. **System Critical Signals — SCS (`T 11.9`):**
   * Hangi sinyaller SCS sayılır (`T 11.9.1`)?
   * Kablo açık devre, GND kısa devre, analog besleme kısa devre, aralık dışı değer ve **dijital/CAN mesajlarında veri bozulması (checksum) ile gecikme/kayıp (`T 11.9.2`)** yazılımda nasıl ele alınır?
   * Dijital iletilen SCS mesajlarında izin verilen maksimum gecikme/timeout süresi kaç ms'yi geçemez (`T 11.9.4`: `≤ 500 ms`)?
3. **BSPD (`T 11.6`) ve VCU Yazılımsal Fren–Gaz Koruması:**
   * **BSPD (`T 11.6.1–11.6.8`):** Nedir ve hangi koşulda (`≤ 30 bar` sert fren + `≥ 5 kW` motor gücü, **`> 500 ms`**) tetiklenir? Neden **standalone ve programlanabilir olmayan (donanımsal)** bir devre olmak zorundadır? SDC açıldığında nasıl resetlenir (`LVMS` kapat-aç veya koşul `> 10 s` kalkarsa opsiyonel oto-reset)?
   * **Yazılım Ekibinin Rolü:** Yazılım BSPD'nin yerine geçemez; ancak sürüş sırasında pilotun yanlışlıkla fren ve gaza aynı anda basıp donanımsal BSPD'yi tetikleyerek HV'yi düşürmesini önlemek için **VCU yazılımında ek bir koruma katmanı** (Fren aktif + `APPS > %25` → `APPS < %5` olana kadar `Torque = 0`) uygulanması neden akıllıcadır?
4. **VCU Durum Makinesi, Güç Limitleri ve HV Güvenlik Akışı (`Rear MAIN STM32`):**
   * **Güç ve Hareket Limitleri (`EV 2.2`):** Maksimum TS gücü (`80 kW`), maksimum akım (`500 A`), rejeneratif frenleme (`EV 2.2.3`) ve **ters yöne tekerlek dönme yasağı (`EV 2.2.4`)**.
   * **Pre-Charge (`EV 5.7`) & AIR'ler (`EV 5.6`):** İkinci AIR kapanmadan önce araç tarafı voltajının en az **`%95 V_pack`** seviyesine şarj edilmesi (`EV 5.7.1`), yazılımın `V_dc` vs `V_pack` karşılaştırması, precharge timeout ve AIR yardımcı kontak (yapışma) izleme mantığı.
   * **R2D (`EV 4.11`) ve RTDS (`EV 4.12`):** Mekanik fren + ayrı başlatma eylemiyle `R2D` geçişi (`EV 4.11.7`), SDC açıldığında derhal `R2D`'den çıkma (`EV 4.11.8`), **1–3 sn** kesintisiz **80–90 dB(A)** RTDS sesi (`EV 4.12.1–4.12.2`).
   * **SDC (`EV 6.1`) ve IMD (`EV 6.3`):** SDC açıldığında `< 5 s` içinde `< 60 V DC` deşarj ve AIR'ları yüksüz açmak (önce tork kesmek) için kuralın tanıdığı **`≤ 250 ms`** gecikme izni (`EV 6.1.5`); AMS/IMD arızasında **sürücü dışındaki biri** tarafından manuel reset (`EV 6.1.6`) ve IMD (`≥ 500 Ω/V`) izleme.
5. **Soft Fault vs. Hard Fault Ayrımı:**
   * Sürüş esnasında **sadece Tork = 0** yapılması gereken yazılımsal hatalar (*`T 11.8.8` APPS Plausibility, VCU Fren-Gaz Koruması*) ile **SDC/AIR'ların derhal açıldığı** kritik hatalar (*IMD, AMS/BMS, SDC Açık, Precharge Timeout*) yazılımda neden ayrı durumlar olarak modellenmelidir?

> 📌 **Önemli:** Kuralların yalnızca ne söylediğini değil; **neden konulduklarını** (olası kaza senaryoları) ve **yazılımda nasıl modellendiklerini** akış şemalarıyla açıklayın.

---

## 🛠️ 2. Proje Çalışması: VCU Güvenlik ve Durum Makinesi Simülasyonu

Bu proje **tamamen yazılımsal** bir mantık simülasyonudur; fiziksel sensör veya ADC bağlantısı gerekmez. Tercihen **STM32F446ZE (NUCLEO-F446ZE + STM32CubeIDE / ST-LINK VCP UART)** üzerinde geliştirilir; evde kartı olmayan üyeler aynı C mantığını PC'de (**C / C++ / Python**) çalıştırıp atölyede STM32F446ZE'ye aktarabilir:

> ⚠️ **Not:** Bu çalışma bir eğitim simülasyonudur; gerçek yarış aracındaki donanımsal güvenlik devrelerinin (`SDC`, `BSPD`, `IMD`, `TSAL`) yerine geçmez.

### Proje Adımları
1. **Girdi Simülasyonu:**
   * Test fonksiyonları, klavye/seri port komutları veya senaryo dizileriyle şu girdileri simüle edin: `APPS_1` (`%0–100`), `APPS_2` (`%0–100`), `Brake` (`%0–100`), `TS_ON`, `SDC_OK`, `RTD_Btn`, `V_pack`, `V_dc`, `IMD_OK`, `AMS_OK`.
2. **VCU Durum Makinesi (FSM):**
   * Aşağıdaki durum geçişlerini non-blocking (bloklamayan) bir döngü içinde kodlayın:
     * `LV_IDLE` → (`TS_ON && SDC_OK`) → `PRECHARGE`
     * `PRECHARGE` → (`V_dc >= 0.95 * V_pack`, `EV 5.7.1`) → `TS_ACTIVE` *(3 sn içinde tamamlanmazsa → `HARD_FAULT`)*
     * `TS_ACTIVE` → (`RTD_Btn && Brake > %20`, `EV 4.11.7`) → `RTD_DRIVE` *(1–3 sn `RTDS_BUZZER_ON`, `EV 4.12.1`)*
     * Herhangi bir durumda `SDC_OK == false`, `IMD_OK == false` veya `AMS_OK == false` olursa → `HARD_FAULT` (`Torque = 0` derhal, `AIRs = OPEN`, `EV 6.1.6` gereği manuel harici reset + tüm hatalar temiz olmadan çıkılamaz).
3. **APPS Plausibility Kontrolü (`T 11.8.8` & `T 11.8.9` — Soft Fault):**
   * `|APPS_1 - APPS_2| > %10` olduğunda **bloklamayan bir zamanlayıcı** (`HAL_GetTick()` / donanımsal Timer veya sistem saati) başlatın.
   * **Kural:** `HAL_Delay()` / `delay()` / `sleep()` kullanarak ana döngüyü kilitlemek **yasaktır**.
   * Tutarsızlık `100 ms`'den uzun sürerse tork talebini derhal `%0` yapın (`TORQUE_INHIBIT / APPS_ERROR`), ancak HV'yi (AIR'ları) **kapatmayın** (`T 11.8.8`).
4. **VCU Yazılımsal Fren–Gaz Koruması (BSPD Öncesi Soft Fault):**
   * Fren aktifken `APPS > %25` olursa donanımsal BSPD (`T 11.6`) tetiklenmeden önce tork talebini `%0` yapın (`BRAKE_OVERRIDE`).
   * Fren bırakılsa dahi `APPS < %5` olana kadar tork talebini kilitli tutun.
5. **Akış Şeması (State Diagram) ve Test Senaryoları:**
   * Tüm durumları, geçiş koşullarını ve Soft/Hard Fault ayrımını gösteren temiz bir durum diyagramı çizin.
   * En az 5 test senaryosunu (Normal Sürüş, Precharge Timeout, APPS `%10 / 100 ms`, VCU Fren–Gaz Kilidi, IMD/AMS/SDC Hard Fault) çalıştırıp çıktıları raporlayın.

---

## 📦 Teslimat Yönergesi

Çalışmalarınızı Git üzerinden **ayrı bir branch** (`modul-1/ad-soyad`) açarak teslim edin:

* **Hedef Klasör:** `Modul-1-FS-Kurallari-ve-Yazilim-Guvenligi/submissions/[Ad]-[Soyad]/`
* **Klasör Örneği:** `Modul-1-FS-Kurallari-ve-Yazilim-Guvenligi/submissions/Zuleyha-Nur-Gunes/`

### Beklenen Dosyalar
1. `[Ad]-[Soyad]-FS-Kurallari-Sunum.pdf` *(Sunum slaytları — maks. 10 MB)*
2. `VCU-Guvenlik-Simulasyonu.c` *(veya `STM32-Projesi/` alt klasörü / `.cpp` / `.py` kaynak kodu)*
3. `VCU-Durum-Diyagrami.png` *(veya `.pdf` — State Machine / Akış şeması)*
4. `Test-Senaryolari-ve-Rapor.md` *(5 senaryonun test adımları ve konsol/seri port çıktıları)*

> ⚠️ **Hatırlatma:** Klasör ve dosya isimlerinde **BOŞLUK ve TÜRKÇE KARAKTER YASAKTIR**. Her kelimenin ilk harfi büyük olmalıdır (`PascalCase-Tireli`).
