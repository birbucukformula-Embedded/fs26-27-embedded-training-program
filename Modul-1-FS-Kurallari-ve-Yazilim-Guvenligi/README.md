# 🛡️ Modül 1: Formula Student Kuralları ve Yazılım Güvenliği

## 🎯 Bu Modülde Görevin Ne?
1. Resmi **[FS Rules 2027 v1.1](https://www.formulastudent.de/fileadmin/user_upload/all/2027/rules/FS_Rules_2027_v1.1.pdf)** kitapçığından elektrikli araç güvenliği kurallarını araştırıp bir **sunum (PDF)** hazırlamak.
2. Bu kurallara göre çalışan basit bir **VCU Durum Makinesi (State Machine)** simülasyonu kodlayıp test etmek.

*(Sensör veya fiziksel devre bağlantısı gerekmez; bilmediğin kısaltmalar için ana sayfadaki **Kısaltma Sözlüğü**ne bakabilirsin.)*

---

## 📚 1. Sunum Görevi (Araştırma Başlıkları)

Aşağıdaki konuları **FS Rules 2027 v1.1** kitapçığından madde numaralarını bularak araştırın ve kendi cümlelerinizle sunum hazırlayın:

1. **Gaz Pedalı Güvenliği — APPS (`T 11.8`):**
   * APPS nedir, neden en az iki sensör ve farklı transfer fonksiyonları istenir?
   * İki sensör arasında tutarsızlık (implausibility) hangi farkta ve kaç ms sonra hata sayılır? Hata olduğunda sistem ne yapmalıdır?
2. **Kritik Sinyaller — SCS (`T 11.9`) ve Kesme Hattı — SDC (`EV 6.1`):**
   * `SCS` ile `SDC` arasındaki fark nedir?
   * Kablo kopması, kısa devre ve dijital/CAN haberleşme gecikmesinde kurallar ne ister?
3. **BSPD (`T 11.6`) ve Fren–Gaz Güvenliği:**
   * BSPD ne zaman devreye girer ve neden yazılımsal değil **donanımsal** olmak zorundadır?
   * Yazılım ekibi fren–gaz çakışmasında nasıl ek bir koruma sağlayabilir?
4. **Aracın Açılış, Sürüş ve Acil Durum Akışı:**
   * **Precharge (`EV 5.7`)** ve **AIR (`EV 5.6`)** nedir, ön şarj hangi koşulda tamamlanmış sayılır?
   * **Ready-to-Drive (`EV 4.11`)** ve **RTDS (`EV 4.12`)** geçiş şartları nelerdir?
   * **IMD (`EV 6.3`)** neyi izler? Hata durumunda neden sürücü sistemi kokpitten sıfırlayamaz (`EV 6.1.6`)?
   * Elektrikli araç için temel güç, akım ve geri vites limitleri nelerdir (`EV 2.2`)?
5. **Hafif Hata (Sadece Tork Kes) vs. Kritik Hata (Yüksek Voltajı Kes):**
   * Hangi hatalarda sadece motor torkunu `0` yapmak yeterlidir, hangi hatalarda ana röleler (`AIR`) derhal açılmalıdır?

---

## 🛠️ 2. Proje Görevi (Ne Yapacaksın?)

**Hedef:** Aracın açılış, sürüş ve arıza durumlarını yöneten basit bir **VCU güvenlik simülasyonu** yazmak.  
**Platform:** **STM32F446ZE (STM32CubeIDE / C)** veya evde bilgisayarda **C / C++ / Python** (konsol/seri port).

> ⚠️ Bu bir eğitim simülasyonudur; gerçek araçtaki donanımsal güvenlik devrelerinin (`SDC`, `BSPD`, `IMD`) yerine geçmez.

### Yapılacaklar
1. **Durum Makinesi Kur:** `LV_IDLE → PRECHARGE → TS_ACTIVE → RTD_DRIVE` akışını ve herhangi bir kritik arızada (`SDC`, `IMD`, `AMS`, `Precharge Timeout`) kilitlenen `HARD_FAULT` durumunu kodla.
2. **APPS Tutarlılık Kontrolü Ekle:** İki gaz pedalı girdisi arasındaki fark kuraldaki eşiği ve süreyi aşarsa torku `0` yap (ama yüksek voltajı kapatma). **Önemli:** Zaman sayarken programı donduran `HAL_Delay()` / `delay()` / `sleep()` kullanma.
3. **Fren–Gaz Koruması Ekle:** Fren basılıyken yüksek gaz verilirse torku kes ve gaz pedalı serbest bırakılana kadar torku kilitli tut.
4. **Test Et ve Diyagram Çiz:** Normal sürüş + en az 3 hata senaryosunu (APPS hatası, fren–gaz çakışması, kritik arıza/timeout) çalıştırıp çıktıları ve durum diyagramını kaydet.

---

## 📦 Teslim Edilecek Dosyalar

* **Klasör:** `Modul-1-FS-Kurallari-ve-Yazilim-Guvenligi/submissions/[Ad]-[Soyad]/` *(Branch: `modul-1/ad-soyad`)*
1. `[Ad]-[Soyad]-FS-Kurallari-Sunum.pdf`
2. `VCU-Guvenlik-Simulasyonu.c` *(veya `STM32-Projesi/` / `.cpp` / `.py`)*
3. `VCU-Durum-Diyagrami.png` *(Durum geçiş şeması)*
4. `Test-Senaryolari-ve-Rapor.md` *(Test adımları ve çıktılar)*
