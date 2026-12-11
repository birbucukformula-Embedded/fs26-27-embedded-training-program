# ⚙️ Modül 2: Sensörler, Mikrodenetleyiciler ve Veri İşleme

## 🎯 Bu Modülde Görevin Ne?
1. Mikrodenetleyici yazılım temelleri, analog/dijital sensör okuma ve filtreleme yöntemlerini araştırıp bir **sunum (PDF)** hazırlamak.
2. **STM32F446ZE** üzerinde bir potansiyometre (sensör) okuyup filtreleyen ve kablo kopmasını yakalayan bir **uygulama** geliştirmek.

---

## 📚 1. Sunum Görevi (Araştırma Başlıkları)

Aşağıdaki konuları araştırarak kısa ve anlaşılır bir sunum hazırlayın:

1. **Mikrodenetleyici Temelleri:**
   * Mikrodenetleyici nedir, ne işe yarar? Saat hızı, Kesme (Interrupt) ve Zamanlayıcı (Timer) kavramları ne anlama gelir?
   * Neden `HAL_Delay()` / `delay()` yerine programı dondurmayan (non-blocking) zamanlama kullanırız?
2. **Analog Sensör Okuma (ADC) ve Kablo Kopması:**
   * ADC çözünürlüğü (ör. STM32'de 12-bit) ve referans voltajı (`3.3 V`) nedir? Ham ADC değeri voltaja ve `%0–100` değerine nasıl çevrilir?
   * Yarış aracındaki pedal/basınç sensörleri neden alt ve üstten güvenlik payı bırakılarak (ör. `0.5V–4.5V`) çalıştırılır? Yazılım kablo kopması ve kısa devreyi nasıl ayırt eder?
3. **Dijital Pinler, Hız ve Sıcaklık Sensörleri:**
   * Pull-up / Pull-down direnci nedir?
   * Tekerlek hız sensöründen gelen darbelerle hız (RPM / km/h) nasıl hesaplanır ve araç durduğunda hızın donmaması nasıl sağlanır?
   * NTC sıcaklık sensörü ve PWM çıkışı kısaca nasıl çalışır?
4. **Gürültü ve Dijital Filtreleme:**
   * Ham sensör verisi neden dalgalıdır?
   * **Hareketli Ortalama (Moving Average)**, **Üstel Filtre (EMA)** ve **Medyan Filtre** arasındaki temel farklar nelerdir?

---

## 🛠️ 2. Proje Görevi (Ne Yapacaksın?)

**Hedef:** Analog bir sensörden düzenli veri okumak, dijital filtre uygulamak ve sınır dışı/kablo kopması durumunu tespit etmek.  
**Platform:** **STM32F446ZE (NUCLEO-F446ZE + STM32CubeIDE)** *(evde kart yoksa Wokwi / C simülasyonu)*.

> ⚡ **Kart Uyarısı:** STM32F446ZE pinleri **3.3 V** ile çalışır. Potansiyometreyi yalnızca `3.3V` ve `GND`'ye bağla, ADC pinine `5V` verme.

### Yapılacaklar
1. **Düzenli Veri Oku:** Bir potansiyometreyi ADC pinine bağla ve `HAL_Delay()` kullanmadan sabit aralıkla (ör. `10 ms`) oku.
2. **Ölçekle ve Hata Yakala:** Ham ADC verisini voltaja ve `%0–100` aralığına çevir. Alt ve üst sınırda kendi belirleyeceğin güvenlik marjının dışına çıkıldığında (kablo kopması / kısa devre simülasyonu) seri porta hata uyarısı yazdır ve çıkışı `0%` yap.
3. **Filtre Uygula:** Ham veri üzerine seçtiğin bir dijital filtreyi (Moving Average veya EMA) uygula.
4. **Karşılaştır ve Raporla:** Ham veri ile filtrelenmiş veriyi seri portta (veya grafik/plotter üzerinde) karşılaştır; hata durumunun çalıştığını kanıtla.
5. *(Opsiyonel):* Bir buton veya kare dalga ile kesme (Interrupt) kullanarak basit hız/RPM sayacı ekle.

---

## 📦 Teslim Edilecek Dosyalar

* **Klasör:** `Modul-2-Sensorler-ve-Veri-Isleme/submissions/[Ad]-[Soyad]/` *(Branch: `modul-2/ad-soyad`)*
1. `[Ad]-[Soyad]-Sensorler-Sunum.pdf`
2. `Sensor-Okuma-Filtreleme.c` *(veya `STM32-Projesi/` / `.cpp` / `.ino`)*
3. `Devre-Semasi.png` *(Bağlantı görüntüsü veya sade şema)*
4. `Test-Sonuclari-ve-Rapor.md` *(Ham vs. filtrelenmiş veri ve hata testi çıktıları)*
