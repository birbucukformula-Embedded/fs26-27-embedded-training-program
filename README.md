# 🏎️ Birbuçuk Formula — Gömülü Sistemler Eğitim Programı

Bu repo, **Birbuçuk Formula (Adana Formula Student Team)** gömülü yazılım ekibine yeni katılan üyelerin **görev takip ve ödev teslim** alanıdır.

> 💡 **Ön bilgi şart değil:** Görevler seni adım adım araştırarak ve kod yazarak öğrenmen için tasarlandı.

---

## 🚀 Senden Ne İstiyoruz? (4 Adımda Görev Akışı)

1. **Modülünü seç:** Aşağıdaki tablodan sıradaki modülün klasörüne gir (`Modül 1 → Modül 6`).
2. **Sunum hazırla:** Modül içindeki araştırma başlıklarını kendin araştırıp kısa bir sunum (`PDF`) oluştur.
3. **Projeyi kodla:** İstenen uygulamayı **STM32F446ZE (STM32CubeIDE / C)** üzerinde *(evde kart yoksa PC'de C / Python ile)* geliştirip test et.
4. **Git ile teslim et:** Dosyalarını kendi adına açtığın `submissions/Ad-Soyad/` klasörüne koyup **Pull Request (PR)** aç.

---

## 🗺️ Eğitim Modülleri (Görev Listesi)

| Sıra | Modül | Süre | Görev Özeti (Sunum + Uygulama) |
| :---: | :--- | :---: | :--- |
| **1** | [**FS Kuralları ve Yazılım Güvenliği**](./Modul-1-FS-Kurallari-ve-Yazilim-Guvenligi/) | 1–2 Hafta | FS Rules 2027 güvenlik kurallarını araştır + VCU durum makinesi simülasyonu yaz |
| **2** | [**Sensörler ve Veri İşleme**](./Modul-2-Sensorler-ve-Veri-Isleme/) | 1–2 Hafta | Sensör/ADC/filtreleme araştır + STM32 ile sensör okuma, filtreleme ve kablo kopması tespiti yap |
| **3** | [**CAN Bus ve Haberleşme**](./Modul-3-CAN-Bus-ve-Haberlesme/) | 2 Hafta | CAN Bus ve çift hat mimarisini araştır + iki düğümlü CAN mesajlaşma ve timeout koruması yaz |
| **4** | [**Dashboard ve Sürücü Arayüzü**](./Modul-4-Dashboard-ve-Surucu-Arayuzu/) | 1–2 Hafta | Kokpit ekranı ve ikaz kurallarını araştır + canlı ekran ve donmuş veri koruması geliştir |
| **5** | [**Yerli BMS (AMS) Temelleri**](./Modul-5-Yerli-BMS-Temelleri/) | 2 Hafta | BMS yazılımı ve FS kurallarını araştır + basit hücre koruma, dengeleme ve akım kısma simülasyonu yaz |
| **6** | [**Telemetri ve Yardımcı Sistemler**](./Modul-6-Telemetri-ve-Yardimci-Sistemler/) | 2 Hafta | LoRa, SD kayıt, IMU ve soğutmayı araştır + 3 uzmanlık parkurundan (A/B/C) birini geliştir |

---

## 📦 Nasıl Ödev Teslim Ederim?

### 1. İsimlendirme ve Dosya Kuralları
Açılan her PR otomatik olarak kontrol edilir:
* **Boşluk ve Türkçe karakter (`ç, ğ, ı, ö, ş, ü`) YASAKTIR.**
* Her kelime büyük harfle başlar ve tire ile ayrılır (`PascalCase-Tireli`).
* **Klasör adı:** `Modul-X-.../submissions/Ad-Soyad/` *(Örn: `Zuleyha-Nur-Gunes` ✅ | `zuleyha nur` ❌)*
* **Dosya adı:** `Ad-Soyad-Konu-Sunum.pdf`, `Kod-Adi.c`, `Rapor.md` *(Örn: `sunum.pdf` ❌)*
* **Boyut/Medya:** Dosya başına maks. **10 MB**. Video (`.mp4`, `.mov`) yüklemeyin; ekran görüntüsü, kısa GIF veya link ekleyin.

### 2. Git Adımları (Web'den "Upload files" Yasak)
1. Bu repoyu kendi GitHub hesabına **Fork** et ve bilgisayarına klonla:
   ```bash
   git clone https://github.com/<kullanici-adin>/fs26-27-embedded-training-program.git
   cd fs26-27-embedded-training-program
   git remote add upstream https://github.com/birbucukformula-Embedded/fs26-27-embedded-training-program.git
   ```
2. Her modül için **yeni branch** aç:
   ```bash
   git checkout -b modul-1/ad-soyad
   ```
3. İlgili modülün `submissions/Ad-Soyad/` klasörüne dosyalarını ekle, commit ve push yap:
   ```bash
   git add .
   git commit -m "feat(modul-1): Ad-Soyad teslimi"
   git push -u origin modul-1/ad-soyad
   ```
4. GitHub'da ana reponun `main` dalına **Pull Request (PR)** aç ve kontrol listesini doldur.

*(Sonraki modüle geçerken: `git checkout main` → `git pull upstream main` → `git push origin main` → `git checkout -b modul-2/ad-soyad`)*

---

## 🎯 Değerlendirme ve Kurallar

* **Anlayarak yap:** Yapay zeka araçlarını öğrenmek için kullanabilirsin, ama teslim ettiğin kodu ve sunumu **kendi başına açıklayabilmen** şarttır. Kopyala-yapıştır teslim yasaktır.
* **Değerlendirme:** Konuyu kavrama, kural kitapçığı doğruluğu, çalışan uygulama, hata senaryoları, temiz kod/düzen ve sunum soru-cevabı üzerinden yapılır.
* **Standart kontrolü:** Otomatik isimlendirme/boyut kontrolünden geçmeyen PR'lar düzeltilmeden incelenmez.

---

## 📚 Temel Kaynaklar

* **Resmi Kural Kitapçığı (2027):** [FS Rules 2027 v1.1 (PDF)](https://www.formulastudent.de/fileadmin/user_upload/all/2027/rules/FS_Rules_2027_v1.1.pdf)
* **Eğitim Kartımız:** **STM32F446ZE (NUCLEO-F446ZE)** · [Ürün Sayfası](https://www.st.com/en/evaluation-tools/nucleo-f446ze.html) · [Reference Manual](https://www.st.com/resource/en/reference_manual/rm0390-stm32f446xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)
* **Git Pratiği:** [Learn Git Branching](https://learngitbranching.js.org/) · **CAN Bus:** [CSS Electronics Intro](https://www.csselectronics.com/pages/can-bus-simple-intro-tutorial)

---

<details>
<summary><b>📖 Kısaltma Sözlüğü ve Araç Mimarisi Özeti (Bilmediğin terimler için tıkla)</b></summary>

### Araç Mimarimiz (Kısa Özet)
* **Hedef Kart:** **STM32F446ZE (NUCLEO-F446ZE)** — 3.3V lojik, 12-bit ADC, dahili çift CAN (`CAN1` + `CAN2`), STM32CubeIDE (C).
* **CAN1 (500 kbps — Sürüş & Güvenlik):** `Front Pedal` (gaz/fren/ön hız), `Rear MAIN / VCU`, `DTI 550HV` Inverter, `Yerli BMS`.
* **CAN2 (250 kbps — Ekran & Yardımcı):** `Kokpit Info` (Dashboard, SD, LoRa), `IMU`, `Rear Aux` (soğutma, arka hız, fren lambası), `Yerli BMS`.

### Kısaltma Sözlüğü

| Kısaltma | Açılımı | Kısa Açıklama |
| :--- | :--- | :--- |
| **MCU** | Microcontroller Unit *(Gömülüde)* | Kartları yöneten mikrodenetleyici (bizde **STM32F446ZE**). *Not: Otomotivde bazen **Motor Control Unit** (Inverter) anlamında da kullanılır; karışmaması için biz motor sürücüye **Inverter / DTI 550HV**, işlemciye **Mikrodenetleyici (STM32)** diyoruz.* |
| **VCU** | Vehicle Control Unit | Aracın ana kontrol ünitesi; sürüş durumunu ve tork komutunu yönetir. |
| **TS / TSAC** | Tractive System / Accumulator Container | Aracın yüksek voltajlı tahrik sistemi ve batarya kutusu. |
| **LVS / LVMS** | Low Voltage System / Master Switch | Kartları besleyen düşük voltaj sistemi ve ana anahtarı. |
| **SDC** | Shutdown Circuit (`EV 6.1`) | Acil durdurma butonları, BSPD, IMD ve AMS'nin seri bağlı olduğu, açıldığında yüksek voltajı kesen **donanımsal güvenlik hattı**. |
| **SCS** | System Critical Signal (`T 11.9`) | SDC'yi, tekerlek torkunu veya zorunlu ikaz ışıklarını etkileyen **kritik sinyaller** (kopma/hata durumunda güvenli moda geçilir). |
| **AIR** | Accumulator Isolation Relay (`EV 5.6`) | Batarya kutusundaki, yüksek voltajı araca bağlayan/kesen ana röleler. |
| **Precharge** | Ön Şarj Devresi (`EV 5.7`) | Ana röleler kapanmadan önce inverter tarafını kademeli olarak dolduran devre. |
| **APPS** | Accelerator Pedal Position Sensor (`T 11.8`) | Gaz pedalı konum sensörü. |
| **BSE** | Brake System Sensor / Encoder | Fren basıncını/konumunu ölçen sensör. |
| **BSPD** | Brake System Plausibility Device (`T 11.6`) | Sert fren + yüksek güç aynı anda oluşursa SDC'yi açan **donanımsal** güvenlik devresi. |
| **R2D / RTDS** | Ready-to-Drive / Sound (`EV 4.11–4.12`) | Aracın sürüş modu ve bu moda geçerken çalan uyarı sesi. |
| **IMD** | Insulation Monitoring Device (`EV 6.3`) | Yüksek voltaj ile şasi arasında elektrik kaçağı olup olmadığını izleyen cihaz. |
| **TSAL** | Tractive System Active Light (`EV 4.10`) | Araçta yüksek voltaj olup olmadığını dışarıdan gösteren zorunlu ikaz lambası. |
| **BMS / AMS** | Battery / Accumulator Management System (`EV 5.8`) | Batarya hücrelerini izleyen ve koruyan sistem (FS kurallarında **AMS**). |
| **SoC** | State of Charge | Bataryanın `%` doluluk oranı. |
| **DCL / CCL** | Discharge / Charge Current Limit | BMS'in izin verdiği anlık maksimum deşarj/şarj akımı. |
| **CAN / DBC** | Controller Area Network / CAN Database | Araç içi haberleşme hattı ve mesaj format tablosu. |
| **ADC / GPIO / PWM** | Analog-Digital / Pin Giriş-Çıkış / Darbe Modülasyonu | Sensör okuma (`ADC`), dijital pin (`GPIO`) ve hız/güç kontrolü (`PWM`). |
| **FSM** | Finite State Machine | Aracın veya BMS'in durum geçişlerini yöneten yazılım yapısı. |
| **IMU / LoRa** | Hareket Sensörü / RF Telemetri | İvme-dönme sensörü (`IMU`) ve uzun menzilli kablosuz veri modülü (`LoRa`). |

</details>
