# 🛰️ Modül 6: Telemetri, Veri Kaydı ve Yardımcı Sistemler

Bu modül, aracımızın temel sürüş ve batarya sistemleri dışındaki **telemetri, veri kaydı, hareket sensörü ve soğutma kontrolü** yazılımlarını kapsar. `Kokpit Info`, `IMU` ve `Rear Aux` düğümlerinde çalışacak alt sistem yazılımlarına uzmanlaşma modülüdür.

---

## 🎯 Vizyon ve Amaç
Bir yarış aracını yalnızca sürmek yetmez; sürüş verilerini kaydetmek, pit alanından canlı takip etmek ve motor/inverter/batarya soğutmasını otomatik yönetmek yarış performansı ve güvenilirliği için büyük fark yaratır.

Bu modüldeki amacımız:
1. Kablosuz veri aktarımı (**LoRa**), **SD Kart Veri Kaydı**, hareket sensörü (**IMU**) ve **Soğutma Kontrolü (Pompa & Fan PWM)** yazılım mantıklarını öğrenmek.
2. Paket kaybı, ani güç kesintisinde dosya bozulması ve sensör arızası gibi gerçek saha sorunlarına karşı güvenli yazılım yazmak.
3. Üyelerin seçeceği bir alt sistemde doğrudan araçta kullanılabilecek bir yazılım prototipi geliştirmesini sağlamak.

---

## 📚 1. Sunum Görevi: Telemetri, Veri Kaydı ve Yardımcı Sistem Yazılımları

Aşağıdaki 4 başlığı **yazılım** odağıyla araştırarak sade bir sunum (PDF) hazırlayın:

1. **LoRa Kablosuz Telemetri (`Kokpit Info`):**
   * Pistten pit alanına veri yollarken neden Wi-Fi/Bluetooth yerine **LoRa** tercih edilir? Veri gönderme hızı sınırlı olduğu için paket boyutu neden küçük tutulmalıdır?
   * Neden uzun metin (JSON) yerine **sıkıştırılmış ikili paket (Binary Struct + Hata Kontrol Kodu / CRC)** kullanılır? Paket kaybı nasıl ölçülür?
2. **SD Kart Veri Kaydı / Datalogger (`Kokpit Info`):**
   * Yüksek hızda gelen CAN verilerini SD karta kaydederken **dairesel tampon (Ring Buffer)** kullanmak neden önemlidir?
   * Araçta güç aniden kesildiğinde SD karttaki dosyanın bozulmaması için yazılımda hangi önlemler (belirli aralıklarla diske kaydetme / sync, her açılışta yeni dosya numarası) alınır?
   * *(Not: Takımın kendi SD kayıt sistemi, yarış organizasyonunun taktığı resmi Data Logger `EV 4.6`'dan ayrıdır.)*
3. **Hareket Sensörü — IMU (`CAN2`):**
   * İvmeölçer ve jiroskoptan okunan ham veriler nasıl filtrelenir ve sıfır noktası kalibrasyonu (offset) neden yapılır?
   * Viraj ve frenleme ivmeleri (`G-force`) `CAN2` üzerinden nasıl paylaşılır?
4. **Soğutma Kontrolü ve Yardımcı Çıkışlar (`Rear Aux`):**
   * Motor, inverter ve batarya sıcaklıklarına göre **Pompa ve Fan hızı (PWM)** nasıl kademeli kontrol edilir? *(FS Rules 2027 `T 11.11.1`: soğutma fanlarının toplam gücü en fazla `500 W` olabilir.)*
   * **Histerezis (Hysteresis)** nedir? *(Örneğin fan `50 °C`'de açılıp `45 °C`'de kapanmazsa eşik etrafında sürekli aç-kapa yapmasını önler.)*
   * **Güvenli Soğutma (Fail-Safe):** Sıcaklık sensörü koparsa veya sıcaklık mesajı gelmezse pompa ve fan neden otomatik **`%100` tam güce** alınmalıdır?
   * **Fren Lambası (`T 6.3.1`):** Fren lambasının yalnızca mekanik frenle değil, elektrikli (rejeneratif) frenleme aktifken de yanması kuralı yazılımı nasıl etkiler?

---

## 🛠️ 2. Proje Çalışması: Alt Sistem Uzmanlık Prototipi (Seçmeli Parkur)

Aşağıdaki **3 yazılım parkurundan en az birini** seçerek tercihen **STM32F446ZE (STM32CubeIDE / C)** üzerinde *(veya evde PC'de C / Python simülasyonuyla)* çalışan bir prototip geliştirin:

### Parkur A — LoRa Paketleyici & SD Veri Kaydı
* Örnek araç verilerini (Hız, SoC, Sıcaklık, Araç Durumu) küçük bir **binary struct + CRC** paketine çevirip geri açan (encode/decode) yazılım yazın.
* Verileri bir **Ring Buffer** üzerinden CSV veya binary dosyaya kaydeden, belirli aralıklarla diske sabitleyen (`sync/flush`) ve bozuk/kayıp paketleri raporlayan bir test hazırlayın.

### Parkur B — IMU Filtreleme ve CAN2 Paketleme
* İvmeölçer ve jiroskop ham verisi (gerçek sensör veya örnek veri dosyası) üzerinde ofset kalibrasyonu ve basit gürültü filtresi uygulayın.
* Elde edilen ivme (`ax, ay`) ve dönüş hızı (`yaw_rate`) değerlerini Modül 3'teki gibi 8-byte CAN mesajına paketleyip geri çözün.

### Parkur C — Akıllı Soğutma Kontrolcüsü (`Rear Aux` — PWM & Fail-Safe)
* Motor, inverter ve batarya sıcaklıklarına göre **Pompa PWM (`%0–100`)** ve **Fan PWM (`%0–100`)** hesaplayan histerezisli kontrol algoritması yazın *(STM32F446ZE Timer PWM çıkışı veya seri port simülasyonu)*.
* Sıcaklık sensörü aralık dışıysa veya `1000 ms` boyunca yeni sıcaklık verisi gelmezse soğutmayı otomatik **`%100` Fail-Safe** moduna alıp uyarı basın.

---

## 📦 Teslimat Yönergesi

Çalışmalarınızı Git üzerinden **ayrı bir branch** (`modul-6/ad-soyad`) açarak teslim edin:

* **Hedef Klasör:** `Modul-6-Telemetri-ve-Yardimci-Sistemler/submissions/[Ad]-[Soyad]/`
* **Klasör Örneği:** `Modul-6-Telemetri-ve-Yardimci-Sistemler/submissions/Zuleyha-Nur-Gunes/`

### Beklenen Dosyalar
1. `[Ad]-[Soyad]-Telemetri-Yardimci-Sunum.pdf` *(Sunum slaytları — maks. 10 MB)*
2. `Parkur-[A/B/C]-Yazilim.c` *(veya `STM32-Projesi/` / `.cpp` / `.py`)*
3. `Sistem-Akis-Semasi.png` *(Seçilen parkurun basit veri akış şeması)*
4. `Test-Sonuclari-ve-Rapor.md` *(Normal çalışma + hata/timeout/paket kaybı test çıktıları)*

> ⚠️ **Hatırlatma:** Klasör ve dosya isimlerinde **BOŞLUK ve TÜRKÇE KARAKTER YASAKTIR**. Her kelimenin ilk harfi büyük olmalıdır (`PascalCase-Tireli`).
