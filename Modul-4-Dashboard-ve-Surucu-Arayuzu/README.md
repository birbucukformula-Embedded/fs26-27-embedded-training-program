# 🖥️ Modül 4: Dashboard ve Sürücü Arayüzü

## 🎯 Bu Modülde Görevin Ne?
1. Yarış aracında kokpit ekranının nasıl tasarlandığını, zorunlu ikaz LED kurallarını ve donmuş veri korumasını araştırıp bir **sunum (PDF)** hazırlamak.
2. Canlı veri gösteren, kritik hatalarda alarm veren ve bağlantı koptuğunda eski değeri temizleyen bir **Dashboard prototipi** geliştirmek.

---

## 📚 1. Sunum Görevi (Araştırma Başlıkları)

Aşağıdaki başlıkları araştırarak kendi ekran taslağınızı da içeren bir sunum hazırlayın:

1. **Kokpit Ekranı ve Veri Önceliği:**
   * Yarış sırasında pilota hangi bilgiler anlık gösterilmeli, hangileri sadece arka planda kaydedilmelidir?
   * Hız, devir, batarya doluluğu (`SoC`), sıcaklık ve araç durumu ekranda nasıl konumlandırılmalıdır?
2. **Donanımsal İkaz LED'leri vs. Dijital Ekran (`FS Rules 2027`):**
   * Hangi uyarılar (`AMS`, `IMD`, `"TS off"` vb.) kural gereği ekrandan bağımsız **donanımsal LED** olmak zorundadır (`EV 5.8.12`, `EV 6.3.8`, `EV 4.10.10`)?
   * Araç ilk açıldığında bu LED'ler için nasıl bir kontrol kuralı vardır (`T 11.9.6`)?
3. **CAN2 Dinleme ve Donmuş Veri (Stale Data) Koruması:**
   * Dashboard sadece ihtiyacı olan CAN mesajlarını nasıl seçer?
   * Kablo koptuğunda veya bir kart sustuğunda ekranın eski hız/sıcaklık bilgisini göstermeye devam etmesi nasıl engellenir?
4. **Örnek Dashboard Tasarımı:**
   * Takımımızın aracı için kendi ekran tasarım taslağınızı (UI Mockup) çizin ve yerleşim/renk seçimlerinizi gerekçelendirin.

---

## 🛠️ 2. Proje Görevi (Ne Yapacaksın?)

**Hedef:** Canlı araç verilerini gösteren, hata anında uyaran ve veri kesildiğinde eski değeri gizleyen bir gösterge paneli prototipi geliştirmek.  
**Platform:** **STM32F446ZE** üzerinde küçük bir ekran **veya** STM32F446ZE'den seri portla/simülasyonla veri alan bilgisayarda **Python / Web** arayüzü.

### Yapılacaklar
1. **Canlı Gösterge Ekranı Kur:** Hız/RPM, Pedal (`%`), Batarya `SoC (%)`, Sıcaklık (`°C`) ve Araç Durumu (`LV_IDLE`, `PRECHARGE`, `TS_ACTIVE`, `READY_TO_DRIVE`, `FAULT`) bilgilerini ekranda dinamik göster.
2. **Kritik Uyarı Katmanı Ekle:** Aşırı sıcaklık veya `FAULT` sinyali geldiğinde ekranda belirgin bir alarm (renk değişimi / uyarı bandı) tetikle.
3. **Donmuş Veri Koruması Ekle:** Veri akışı belirli bir süre (kural sınırına uygun olarak, ör. `500 ms`) kesilirse eski sayıları silip `--` / `DISCONNECTED` göster.
4. *(Opsiyonel):* Modül 3'te yazdığın CAN alıcı düğüme bağlayarak canlı paketlerle çalıştır.

---

## 📦 Teslim Edilecek Dosyalar

* **Klasör:** `Modul-4-Dashboard-ve-Surucu-Arayuzu/submissions/[Ad]-[Soyad]/` *(Branch: `modul-4/ad-soyad`)*
1. `[Ad]-[Soyad]-Dashboard-Sunum.pdf`
2. `Dashboard-Yazilimi.py` *(veya `STM32-Projesi/` / `.c` / `.cpp` / `.js`)*
3. `Dashboard-UI-Tasarimi.png` *(Ekran tasarımı görüntüsü)*
4. `Test-Sonuclari-ve-Rapor.md` *(Normal akış, alarm ve bağlantı kesintisi test çıktıları)*
