# 🖥️ Modül 4: Dashboard ve Sürücü Arayüzü

Bu modül, aracımızdaki **`Kokpit Info STM32`** düğümünün sürücü arayüzü (HMI) yazılımını konu alır. Formula Student pilotunun kokpitte ihtiyaç duyduğu kritik bilgileri gecikmesiz, sade ve güvenli biçimde sunmayı ve haberleşme kesintisinde donmuş (stale) veri göstermemeyi öğretir.

---

## 🎯 Vizyon ve Amaç
Yarış esnasında pilot karmaşık veya yanıltıcı verilerle boğuşamaz. Gösterge paneli yazılımı bir yandan `CAN2` hattından gelen verileri kaçırmadan işlemek, bir yandan da ekran yenileme gecikmelerinin (UI lag) kritik alarmları geciktirmemesini sağlamak zorundadır. Ayrıca bir düğüm sustuğunda göstergenin eski hız veya sıcaklık değerini "donmuş" şekilde göstermesi ciddi güvenlik riskidir.

Bu modüldeki amacımız:
1. Kokpit ergonomisi ve sürücü arayüzü (HMI) veri hiyerarşisini kavramak.
2. Formula Student kurallarına göre **donanımsal ikaz LED'leri** ile **yazılımsal ekran uyarılarının** sınırını netleştirmek.
3. `CAN2` üzerinden gelen verileri filtreleyip non-blocking ekran yazılımıyla çizdirmek ve **Stale Data (Eski Veri) koruması** kurmak.

---

## 📚 1. Sunum Görevi: Dashboard ve Sürücü Arayüzü Yazılımı

Aşağıdaki başlıkları yazılım ve sürücü deneyimi odağında araştırarak profesyonel bir sunum (PDF) hazırlayın:

1. **Dashboard'un Araç İçerisindeki Amacı ve Veri Hiyerarşisi:**
   * Bir Formula Student kokpitinde pilota anlık olarak hangi veriler gösterilmeli, hangi veriler yalnızca arka planda kaydedilmelidir (Data Logging)?
   * Hız, Motor/Inverter devri (RPM), Batarya Şarj Seviyesi (SoC), Motor/Inverter/Batarya sıcaklıkları ve VCU Durumu (`LV_IDLE`, `PRECHARGE`, `TS_ACTIVE`, `READY_TO_DRIVE`, `FAULT`) ekranda nasıl konumlandırılmalıdır?
2. **Donanımsal İkaz LED'leri vs. Dijital Ekran Uyarıları (FS Rules 2027):**
   * **AMS (`EV 5.8.12`), IMD (`EV 6.3.8`) ve TSAL / `"TS off"` (`EV 4.10.9–4.10.10`):** Bu göstergeler neden ekrandaki bir uyarı kutusuyla yetinemez ve kural gereği yazılımdan bağımsız **donanımsal LED** (AMS/IMD kırmızı + latching, `EV 6.1.6`; `"TS off"` yeşil) olmak zorundadır?
   * **Açılış Lamba Testi (`T 11.9.6`):** Güvenli durumu "yanık" olan SCS göstergelerinin LVMS açılışında `1–3 s` yanma kuralı (TSAL kırmızı hariç, `EV 4.10.11`) nedir?
   * Dijital ekranda hangi uyarılar (yüksek sıcaklık, düşük SoC, APPS/Fren override, CAN timeout) nasıl önceliklendirilmelidir?
3. **CAN2 Entegrasyonu ve Yazılım Performansı:**
   * `Kokpit Info STM32` ihtiyaç duyduğu mesajları `CAN2 (250 kbps)` üzerinden nasıl dinler? Donanımsal **CAN Mask & Filter** kullanmak CPU yükünü neden azaltır?
   * Ekran çizim işleminin (SPI/UART/I2C OLED/TFT/Nextion) haberleşme alımını bloklamaması için yazılım mimarisi nasıl kurulmalıdır? *(Örn. interrupt/FIFO ile veri alma + belirli FPS ile yalnızca değişen alanları güncelleme — dirty redraw).*
4. **Eski Veri Koruması (Stale Data Prevention):**
   * `CAN2` hattı koptuğunda veya `Rear MAIN` / `BMS` düğümü sustuğunda dashboard yazılımı bunu nasıl tespit eder?
   * Her mesaj/sinyal için bağımsız zaman damgası (`last_rx_ms`) tutarak eski verinin güncelmiş gibi görünmesi nasıl engellenir?
5. **Örnek Dashboard UI Tasarımı:**
   * Takımımızın aracı için prototip bir dashboard ekran tasarımı (UI Mockup) hazırlayın. Renk kodlarını, okunabilirlik tercihlerini ve alarm katmanını gerekçeleriyle savunun.

---

## 🛠️ 2. Proje Çalışması: Dashboard Arayüzü ve Stale Data Koruması

Kurallara uygun çalışan bir gösterge paneli prototipi geliştirin (**STM32F446ZE** üzerinde I2C/SPI OLED / TFT / UART Nextion ekran **veya** STM32F446ZE'den ST-LINK VCP seri portla canlı veri alan PC tabanlı **Python / PyQt / Tkinter / Web** dashboard arayüzü):

### Proje Adımları
1. **Veri Akışı Oluşturma:**
   * Araç telemetrisini (Hız, Pedal %, Batarya SoC %, Motor/Batarya Sıcaklığı, VCU Durumu, Hata Bayrakları) **STM32F446ZE**'nin `bxCAN` alıcısından **veya** STM32F446ZE ST-LINK VCP seri port / sanal simülatör üzerinden alan bir veri akışı kurun.
2. **Dinamik Dashboard Arayüzü:**
   * Ekran üzerinde en az şu parametreleri gerçek zamanlı görselleştirin:
     * Hız (`km/h`) veya Motor RPM
     * Pedal Konumu (`%`) ve Batarya SoC (`%`)
     * Motor / Batarya Sıcaklığı (`°C`)
     * VCU Durumu (`LV_IDLE`, `PRECHARGE`, `TS_ACTIVE`, `READY_TO_DRIVE`, `FAULT`)
3. **Kritik Hata Uyarı Katmanı:**
   * Aşırı sıcaklık veya `FAULT` bayrağı geldiğinde normal ekranı baskılayan belirgin bir görsel alarm (renk değişimi, yanıp sönen ikaz veya büyük uyarı bandı) tetikleyin.
4. **Sinyal Bazlı Eski Veri Koruması (Stale Data Prevention — `T 11.9.4` uyumlu):**
   * Veri akışı kesildiğinde (en geç `500 ms` içinde yeni paket gelmezse), ekranın son değeri göstermeye devam etmesini engelleyin; ilgili değerleri `--` / `??` yapın ve ekranda net bir `CAN DISCONNECTED / STALE DATA` uyarısı gösterin.
5. **(Opsiyonel / Tercihen):**
   * Dashboard'u Modül 3'te geliştirdiğiniz CAN alıcı düğümüne bağlayarak canlı paketlerle çalıştırın.

---

## 📦 Teslimat Yönergesi

Çalışmalarınızı Git üzerinden **ayrı bir branch** (`modul-4/ad-soyad`) açarak teslim edin:

* **Hedef Klasör:** `Modul-4-Dashboard-ve-Surucu-Arayuzu/submissions/[Ad]-[Soyad]/`
* **Klasör Örneği:** `Modul-4-Dashboard-ve-Surucu-Arayuzu/submissions/Zuleyha-Nur-Gunes/`

### Beklenen Dosyalar
1. `[Ad]-[Soyad]-Dashboard-Sunum.pdf` *(Sunum slaytları — maks. 10 MB)*
2. `Dashboard-Yazilimi.py` *(veya `.ino` / `.cpp` / `.js` ya da proje alt klasörü)*
3. `Dashboard-UI-Tasarimi.png` *(Ekran tasarımı / arayüz görüntüsü)*
4. `Test-Sonuclari-ve-Rapor.md` *(Normal akış, kritik alarm ve 500 ms Stale Data kesinti testinin ekran görüntüleri / GIF bağlantısı)*

> ⚠️ **Hatırlatma:** Klasör ve dosya isimlerinde **BOŞLUK ve TÜRKÇE KARAKTER YASAKTIR**. Her kelimenin ilk harfi büyük olmalıdır (`PascalCase-Tireli`).
