# 🛰️ Modül 6: Telemetri, Veri Kaydı ve Yardımcı Sistemler

## 🎯 Bu Modülde Görevin Ne?
1. Aracımızdaki kablosuz telemetri (**LoRa**), **SD Kart Veri Kaydı**, hareket sensörü (**IMU**) ve **Soğutma Kontrolü** yazılımlarını araştırıp bir **sunum (PDF)** hazırlamak.
2. Aşağıdaki **3 uzmanlık parkurundan (A / B / C) birini** seçip çalışan bir yazılım prototipi geliştirmek.

---

## 📚 1. Sunum Görevi (Araştırma Başlıkları)

Aşağıdaki 4 konuyu **yazılım** açısından araştırarak sunum hazırlayın:

1. **LoRa Kablosuz Telemetri:**
   * Pistten pit alanına veri yollarken neden LoRa kullanılır? Neden metin (JSON) yerine küçük ikili paket (Binary Struct + CRC) tercih edilir?
2. **SD Kart Veri Kaydı (Datalogger):**
   * Hızlı gelen verileri kaydederken dairesel tampon (Ring Buffer) neden gerekir? Ani güç kesintisinde SD kart dosyasının bozulmaması için yazılımda ne yapılır?
3. **Hareket Sensörü (IMU):**
   * İvmeölçer ve jiroskop verileri neden kalibre edilir ve filtrelenir? Bu veriler `CAN2` üzerinden nasıl paylaşılır?
4. **Soğutma Kontrolü ve Fren Lambası (`Rear Aux`):**
   * Motor, inverter ve batarya sıcaklıklarına göre pompa/fan hızı (`PWM`) nasıl kontrol edilir? **Histerezis** ne işe yarar?
   * Sıcaklık sensörü koparsa veya CAN verisi kesilirse soğutma neden otomatik `%100` tam güce alınır?
   * Fren lambası hangi durumlarda yanmalıdır (`FS Rules 2027 — T 6.3.1`)?

---

## 🛠️ 2. Proje Görevi (3 Parkurdan Birini Seç)

**Platform:** **STM32F446ZE (STM32CubeIDE / C)** veya evde bilgisayarda **C / Python** simülasyonu.

### Parkur A — LoRa Paketleyici & SD Veri Kaydı
* Araç verilerini (Hız, SoC, Sıcaklık, Durum) küçük bir binary pakete (+ CRC) çevirip geri açan kod yaz.
* Verileri bir Ring Buffer üzerinden dosyaya kaydet, periyodik diske sabitle (`sync/flush`) ve bozuk/kayıp paketleri tespit et.

### Parkur B — IMU Veri İşleme & CAN2 Paketleme
* İvmeölçer/jiroskop ham verisine (gerçek sensör veya örnek veri dosyası) ofset kalibrasyonu ve basit filtre uygula.
* Hesaplanan değerleri 8-byte CAN mesajına paketleyip geri çöz.

### Parkur C — Akıllı Soğutma Kontrolcüsü (PWM & Fail-Safe)
* Motor, inverter ve batarya sıcaklıklarına göre histerezisli Pompa ve Fan PWM (`%0–100`) hesapla.
* Sensör arızasında veya sıcaklık verisi kesildiğinde (timeout) soğutmayı otomatik `%100` Fail-Safe moduna al.

---

## 📦 Teslim Edilecek Dosyalar

* **Klasör:** `Modul-6-Telemetri-ve-Yardimci-Sistemler/submissions/[Ad]-[Soyad]/` *(Branch: `modul-6/ad-soyad`)*
1. `[Ad]-[Soyad]-Telemetri-Yardimci-Sunum.pdf`
2. `Parkur-[A/B/C]-Yazilim.c` *(veya `STM32-Projesi/` / `.cpp` / `.py`)*
3. `Sistem-Akis-Semasi.png` *(Seçilen parkurun veri akış şeması)*
4. `Test-Sonuclari-ve-Rapor.md` *(Normal çalışma ve hata/timeout test çıktıları)*
