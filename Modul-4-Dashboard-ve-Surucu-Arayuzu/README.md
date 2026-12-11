# 🖥️ Modül 4: Dashboard ve Sürücü Arayüzü

Bu modül, aracımızdaki **`Kokpit Info`** kartının sürücü ekranı yazılımını konu alır. Yarış pilotunun kokpitte ihtiyaç duyduğu bilgileri sade, hızlı ve güvenli biçimde sunmayı ve bağlantı koptuğunda eski verinin ekranda donup kalmasını (**Stale Data**) engellemeyi öğretir.

---

## 🎯 Vizyon ve Amaç
Yarış sırasında pilotun ekrana yalnızca bir anlığına bakacak vakti vardır. Karmaşık bir ekran sürücünün dikkatini dağıtır; bağlantı koptuğunda eski hız veya sıcaklık değerinin ekranda kalması ise tehlikelidir.

Bu modüldeki amacımız:
1. Sürücü ekranında hangi verilerin öne çıkarılacağını ve kokpit ergonomisini kavramak.
2. **FS Rules 2027** kurallarına göre hangi uyarıların **donanımsal LED**, hangilerinin **dijital ekran** üzerinden gösterilmesi gerektiğini bilmek.
3. `CAN2` üzerinden gelen verileri ekrana gecikmesiz aktarmak ve veri kesildiğinde donmuş değer gösterimini engellemek.

---

## 📚 1. Sunum Görevi: Dashboard ve Sürücü Arayüzü Yazılımı

Aşağıdaki başlıkları sade ve görsel destekli bir sunum (PDF) olarak hazırlayın:

1. **Dashboard'un Amacı ve Veri Önceliği:**
   * Yarış sırasında pilota hangi bilgiler doğrudan gösterilmeli, hangi detaylı veriler yalnızca arka planda kaydedilmelidir (Data Logging)?
   * Hız, Motor Devri (RPM), Batarya Şarjı (`SoC`), Sıcaklıklar ve Araç Durumu (`LV_IDLE`, `PRECHARGE`, `TS_ACTIVE`, `READY_TO_DRIVE`, `FAULT`) ekranda nasıl yerleştirilmelidir?
2. **Donanımsal İkaz LED'leri vs. Dijital Ekran (FS Rules 2027):**
   * **AMS (`EV 5.8.12`), IMD (`EV 6.3.8`) ve `"TS off"` (`EV 4.10.10`)** göstergeleri neden ekrandaki bir uyarı yazısıyla yetinemez ve kural gereği **donanımsal LED** olmak zorundadır?
   * `T 11.9.6` gereği araç ilk açıldığında bu ikaz LED'lerinin `1–3 sn` yanması (lamba testi) ne işe yarar?
   * Dijital ekranda hangi uyarılar (aşırı sıcaklık, düşük batarya, CAN bağlantısı koptu vb.) nasıl vurgulanmalıdır?
3. **CAN2 Dinleme ve Ekran Performansı:**
   * Dashboard kartı `CAN2` hattından yalnızca kendi işine yarayan mesajları nasıl filtreler?
   * Ekranı çizme işlemi yavaşlarsa CAN mesajlarını kaçırmamak için yazılımda nasıl bir yapı kurulmalıdır? *(Örn. veriyi kesme ile arka planda almak, ekranı yalnızca değişen değerlerde güncellemek).*
4. **Donmuş Veri Koruması (Stale Data Prevention):**
   * Kablo koptuğunda veya bir kart sustuğunda ekranın eski değeri yeniymiş gibi göstermesi nasıl engellenir?
   * Her veri için son gelme zamanını (`last_rx_ms`) tutmanın önemi nedir?
5. **Örnek Dashboard Ekran Tasarımı:**
   * Takımımızın aracı için basit bir ekran taslağı (UI Mockup) çizin. Hangi bilgiyi neden o boyutta ve o renkte koyduğunuzu açıklayın.

---

## 🛠️ 2. Proje Çalışması: Dashboard Arayüzü ve Donmuş Veri Koruması

Çalışan bir gösterge paneli prototipi geliştirin (**STM32F446ZE** üzerinde küçük bir ekran **veya** STM32F446ZE'den seri portla veri alan bilgisayarda **Python / Web** arayüzü):

### Proje Adımları
1. **Veri Akışı Oluşturma:**
   * Hız, Pedal (`%`), Batarya `SoC (%)`, Sıcaklık (`°C`), Araç Durumu ve Hata bayraklarını **STM32F446ZE** CAN/seri portundan veya bilgisayar simülatöründen alan bir akış kurun.
2. **Dinamik Ekran Arayüzü:**
   * Ekranda en az şu bilgileri canlı güncelleyin:
     * Hız (`km/h`) veya Motor RPM
     * Pedal Konumu (`%`) ve Batarya `SoC (%)`
     * Sıcaklık (`°C`)
     * Araç Durumu (`LV_IDLE`, `PRECHARGE`, `TS_ACTIVE`, `READY_TO_DRIVE`, `FAULT`)
3. **Kritik Uyarı Gösterimi:**
   * Yüksek sıcaklık veya `FAULT` bilgisi geldiğinde ekranda kolayca fark edilen görsel bir alarm (renk değişimi, büyük uyarı kutusu veya yanıp sönen ikaz) gösterin.
4. **Donmuş Veri Koruması (`T 11.9.4` uyumlu):**
   * `500 ms` boyunca yeni veri gelmezse eski sayıları ekranda bırakmayın; değerleri `--` veya `??` yapın ve net bir `DISCONNECTED / STALE DATA` uyarısı gösterin.
5. **(Opsiyonel / Tercihen):**
   * Modül 3'te hazırladığınız CAN alıcıyla bağlayarak canlı paketlerle çalıştırın.

---

## 📦 Teslimat Yönergesi

Çalışmalarınızı Git üzerinden **ayrı bir branch** (`modul-4/ad-soyad`) açarak teslim edin:

* **Hedef Klasör:** `Modul-4-Dashboard-ve-Surucu-Arayuzu/submissions/[Ad]-[Soyad]/`
* **Klasör Örneği:** `Modul-4-Dashboard-ve-Surucu-Arayuzu/submissions/Zuleyha-Nur-Gunes/`

### Beklenen Dosyalar
1. `[Ad]-[Soyad]-Dashboard-Sunum.pdf` *(Sunum slaytları — maks. 10 MB)*
2. `Dashboard-Yazilimi.py` *(veya `STM32-Projesi/` / `.c` / `.cpp` / `.js`)*
3. `Dashboard-UI-Tasarimi.png` *(Ekran tasarımı görüntüsü)*
4. `Test-Sonuclari-ve-Rapor.md` *(Normal akış, kritik alarm ve 500 ms bağlantı kesintisi test çıktıları)*

> ⚠️ **Hatırlatma:** Klasör ve dosya isimlerinde **BOŞLUK ve TÜRKÇE KARAKTER YASAKTIR**. Her kelimenin ilk harfi büyük olmalıdır (`PascalCase-Tireli`).
