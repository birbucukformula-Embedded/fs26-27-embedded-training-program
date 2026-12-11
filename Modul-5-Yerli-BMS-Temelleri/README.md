# 🔋 Modül 5: Yerli BMS (AMS) Yazılım Temelleri

## 🎯 Bu Modülde Görevin Ne?
1. Bir elektrikli araçta **BMS (FS kurallarında AMS)** yazılımının ne iş yaptığını, temel algoritmalarını ve **FS Rules 2027 (`EV 5.8`)** kurallarını araştırıp bir **sunum (PDF)** hazırlamak.
2. Sanal bir batarya paketi üzerinde hücre koruma, dengeleme ve akım kısma kararları veren basit bir **BMS yazılım simülasyonu** kodlamak.

---

## 📚 1. Sunum Görevi (Araştırma Başlıkları)

Aşağıdaki başlıkları **gömülü yazılım** gözüyle araştırarak sunum hazırlayın:

1. **BMS (AMS) Nedir ve FS Rules 2027 Ne İster (`EV 5.8`)?**
   * Batarya hücreleri neden aşırı voltaj, düşük voltaj ve aşırı sıcaklıktan korunmalıdır?
   * `EV 5.8` kurallarına göre AMS neleri sürekli ölçmek zorundadır? Kritik sınır aşıldığında `SDC`'yi en geç kaç ms/saniye içinde açmalıdır (`EV 5.8.10`)?
   * Kablo kopması (`EV 5.8.13`), hata kilidi (`EV 6.1.6`) ve verilerin tek ekranda izlenebilmesi (`EV 5.8.15`) ne anlama gelir?
2. **Anlık Voltaj Çökmesi (Voltage Sag) ve Hata Filtreleme:**
   * Araç sert hızlandığında voltaj anlık düşerse yazılım aracı yanlışlıkla kapatmamak için nasıl bir bekleme (debounce) mantığı uygular?
3. **BMS Durum Makinesi (FSM):**
   * Bir BMS yazılımı hangi temel durumlar arasında çalışır (Bekleme, Sürüş, Şarj, Dengeleme, Hata)? Watchdog neden gereklidir?
4. **Temel BMS Yazılım Algoritmaları:**
   * **SoC (Doluluk `%`):** Voltajdan tahmin ile akım entegrasyonu (Coulomb Counting) arasındaki fark nedir?
   * **Hücre Dengeleme (Balancing):** Pasif ve aktif dengeleme nedir? Voltaj ölçümü sırasında dengeleme neden durdurulur?
   * **Akım Kısma (DCL / Derating):** Batarya sınıra yaklaştığında motor sürücüye (`DTI 550HV`) giden akım limiti neden kademeli düşürülür?
5. **Çift CAN Veri Dağıtımı ve Hata Kaydı:**
   * BMS neden `CAN1`'den özet ve limitleri, `CAN2`'den tüm hücre verilerini gönderir? Son hata bilgisini kalıcı hafızaya kaydetmek neden önemlidir?

---

## 🛠️ 2. Proje Görevi (Ne Yapacaksın?)

**Hedef:** Sanal hücre voltaj ve sıcaklık verilerini izleyen, sınır aşımında kilitli hata üreten, dengeleme ve akım kısma kararı veren bir BMS yazılım çekirdeği yazmak.  
**Platform:** **STM32F446ZE (STM32CubeIDE / C)** veya evde bilgisayarda **C / C++ / Python**.

### Yapılacaklar
1. **Sanal Paket Oluştur:** 12 hücre voltajı ve 4 sıcaklık değerini tutan bir yapı kur; her döngüde `Min/Max Voltaj`, `Voltaj Farkı`, `Toplam Voltaj` ve `Max Sıcaklık` hesapla.
2. **Koruma ve Hata Kilidi (Latching) Ekle:** Aşırı voltaj, düşük voltaj, aşırı sıcaklık veya kablo kopması durumlarını kural kitapçığındaki (`EV 5.8.10`) süre sınırlarına uygun bir bekleme (debounce) ile yakala. Hata oluşunca `SDC_OPEN` üret ve manuel reset olmadan normale dönme (`HAL_Delay()` yasak).
3. **Dengeleme ve Akım Kısma Ekle:** Hata yokken hücreler arası fark eşiği aşarsa hangi hücrelerin dengeleneceğini belirle; voltaj düştükçe veya sıcaklık arttıkça izin verilen maksimum akımı kademeli azalt.
4. **Senaryoları Test Et:** Normal çalışma, anlık voltaj çökmesi (kapanmamalı), gerçek arıza (kilitlenmeli), kablo kopması, dengeleme ve akım kısma testlerini çalıştırıp raporla.

---

## 📦 Teslim Edilecek Dosyalar

* **Klasör:** `Modul-5-Yerli-BMS-Temelleri/submissions/[Ad]-[Soyad]/` *(Branch: `modul-5/ad-soyad`)*
1. `[Ad]-[Soyad]-BMS-Sunum.pdf`
2. `BMS-Koruma-Simulasyonu.c` *(veya `STM32-Projesi/` / `.cpp` / `.py`)*
3. `BMS-Yazilim-Mimarisi.png` *(BMS durum makinesi ve veri akış şeması)*
4. `BMS-Test-Senaryolari.md` *(Test senaryoları ve çıktılar)*
