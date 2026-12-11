# 🏎️ Birbuçuk Formula (Adana Formula Student Team) — Gömülü Sistemler Eğitim Programı

Bu repo, **Birbuçuk Formula (Adana Formula Student Team)** bünyesindeki gömülü sistemler aday mühendislerimiz için hazırlanan **Eğitim, Proje ve Görev Takip** platformudur.

---

## 🎯 Vizyon ve Amaç

Embedded Systems birimine katılan yeni üyelerimizin gömülü sistemler alanında kendilerini geliştirmeleri, teknik araştırma yapmayı öğrenmeleri ve takımımızın araç elektroniği altyapısını tanımaları amacıyla bu eğitim sürecini hazırladık.

Bu süreçte sizlerden **yalnızca sunum hazırlamanızı değil, araştırdığınız konuları derinlemesine anlamanızı ve mutlaka uygulamaya dökmenizi** bekliyoruz.

> 💡 **Önemli Not:** Bu konular hakkında daha önceden bilgi sahibi olmanız gerekmemektedir. Aşağıdaki **Kısaltma Sözlüğü** ve kaynaklarla adım adım ilerleyerek araştırma, deneme-yanılma ve uygulama sürecinde öğrenmenizi hedefliyoruz.

---

## ⚡ Araç Elektroniği Mimarimiz ve Hedef Kartımız

Bu eğitim programı sizi yarış aracımızdaki **STM32 tabanlı araç yazılımına** hazırlamak üzere tasarlanmıştır:

* **Eğitim ve Test Kartımız:** **STM32F446ZE (NUCLEO-F446ZE)** — **3.3 V** ile çalışan, dahili **çift CAN** donanımına sahip geliştirme kartımızdır. Kodlarımızı **STM32CubeIDE (C)** ile yazıyoruz.
  * *Evde kartı olmayanlar:* Mantık ve algoritma çalışmalarını bilgisayarda (**C / Python / Wokwi**) hazırlayıp atölyede STM32F446ZE kartında çalıştırabilir.
* **İki Ayrı CAN Haberleşme Hattı:**
  * **CAN1 (500 kbps — Sürüş ve Güvenlik):** Gaz/fren pedalı (`Front Pedal`), ana araç beyni (`Rear MAIN / VCU`), motor sürücü (`DTI 550HV`) ve batarya yönetimi (`Yerli BMS`).
  * **CAN2 (250 kbps — Ekran ve Yardımcı Sistemler):** Kokpit ekranı, veri kayıt ve kablosuz aktarım (`Kokpit Info`), hareket sensörü (`IMU`), soğutma ve yardımcı çıkışlar (`Rear Aux`) ve batarya telemetrisi (`Yerli BMS`).
* **Güvenlik ve Kurallar:** Tüm güvenlik yazılımları resmi **FS Rules 2027 v1.1** kural kitapçığına uygun olarak geliştirilir.

---

## 📖 Kısaltma Sözlüğü (Temel Terimler)

Yeni başlayanlar için modüllerde sık geçen kısaltmaların kısa anlamları:

| Kısaltma | Açılımı | Ne İşe Yarar? |
| :--- | :--- | :--- |
| **MCU** | Microcontroller Unit | Araçtaki kartları yöneten mikrodenetleyici (bizde **STM32F446ZE**). |
| **VCU** | Vehicle Control Unit | Aracın ana kontrol ünitesi; sürüş durumunu ve tork komutunu yönetir. |
| **TS / TSAC** | Tractive System / Accumulator Container | Aracın yüksek voltajlı (HV) tahrik sistemi ve batarya kutusu. |
| **LVS / LVMS** | Low Voltage System / Master Switch | Kartları ve sensörleri besleyen düşük voltaj (12V/5V/3.3V) sistemi ve ana anahtarı. |
| **SDC** | Shutdown Circuit (`EV 6.1`) | Acil durdurma butonları, BSPD, IMD ve AMS'nin seri bağlı olduğu, açıldığında yüksek voltajı kesen **donanımsal güvenlik hattı**. |
| **SCS** | System Critical Signal (`T 11.9`) | SDC'yi, tekerlek torkunu veya zorunlu ikaz ışıklarını etkileyen **kritik sinyaller** (kablo kopması/timeout durumunda güvenli moda geçilir). |
| **AIR** | Accumulator Isolation Relay (`EV 5.6`) | Batarya kutusu içindeki, yüksek voltajı araca bağlayan veya kesen ana röleler. |
| **Precharge** | Ön Şarj Devresi (`EV 5.7`) | Ana röleler kapanmadan önce motor sürücü kapasitörlerini kademeli olarak en az `%95` batarya voltajına dolduran devre. |
| **APPS** | Accelerator Pedal Position Sensor (`T 11.8`) | Gaz pedalı konum sensörü (güvenlik için en az 2 sensör kullanılır). |
| **BSE** | Brake System Encoder / Sensor | Fren basıncını veya fren pedalı konumunu ölçen sensör. |
| **BSPD** | Brake System Plausibility Device (`T 11.6`) | Sert fren yapılırken motorlara güç gitmeye devam ederse SDC'yi açan **donanımsal** güvenlik kartı. |
| **R2D / RTDS** | Ready-to-Drive / Ready-to-Drive Sound (`EV 4.11–4.12`) | Aracın gaz pedalına tepki verdiği sürüş modu ve bu moda girerken 1–3 saniye çalan uyarı sesi. |
| **IMD** | Insulation Monitoring Device (`EV 6.3`) | Yüksek voltaj ile araç şasisi arasında elektrik kaçağı (yalıtım hatası) olup olmadığını izleyen cihaz. |
| **TSAL** | Tractive System Active Light (`EV 4.10`) | Araçta yüksek voltaj olup olmadığını dışarıdan gösteren zorunlu kırmızı/yeşil ikaz lambası. |
| **BMS / AMS** | Battery / Accumulator Management System (`EV 5.8`) | Batarya hücrelerinin voltaj, sıcaklık ve akımını izleyip koruyan sistem (FS kurallarında **AMS** diye geçer). |
| **SoC** | State of Charge | Bataryanın yüzde (`%`) cinsinden doluluk oranı. |
| **DCL / CCL** | Discharge / Charge Current Limit | BMS'in bataryayı korumak için izin verdiği anlık maksimum deşarj/şarj akımı. |
| **CAN / DBC** | Controller Area Network / CAN Database | Araçtaki kartların haberleştiği hat ve bu hattaki mesajların ID/format tablosu. |
| **ADC / GPIO / PWM** | Analog-Digital / Genel Giriş-Çıkış / Darbe Genişlik Modülasyonu | Sensör voltajı okuma (`ADC`), aç/kapa pinleri (`GPIO`) ve fan/pompa hız kontrolü (`PWM`). |
| **FSM** | Finite State Machine | Aracın veya BMS'in çalışma durumlarını (Bekleme, Ön Şarj, Sürüş, Hata vb.) yöneten yazılım yapısı. |
| **IMU** | Inertial Measurement Unit | Aracın ivme ve dönme hareketini ölçen sensör. |
| **LoRa** | Long Range (RF Telemetri) | Araç verilerini pistten pit alanına kablosuz aktaran uzun menzilli radyo modülü. |
| **PR** | Pull Request | Kendi yaptığın ödevi ana repoya eklemek için GitHub'da açtığın teslim isteği. |

---

## 🗺️ Eğitim Programı Mimarisi

Eğitim sürecimiz, teorik araştırma sunumları ile pratik **gömülü yazılım** projelerini eşleştiren **6 ana modül** üzerine kurulmuştur:

| Modül | ⏱️ Tahmini Süre | 📚 Sunum Görevi (Araştırma) | 🛠️ Proje Çalışması (Uygulama) | Anahtar Kavramlar |
| :--- | :--- | :--- | :--- | :--- |
| [**Modül 1: FS Kuralları ve Yazılım Güvenliği**](./Modul-1-FS-Kurallari-ve-Yazilim-Guvenligi/) | 1–2 Hafta | FS Rules 2027 ve Araç Güvenliği | VCU Durum Makinesi Simülasyonu | APPS, SCS, SDC, BSPD, Precharge, R2D, Hata Yönetimi |
| [**Modül 2: Sensörler ve Veri İşleme**](./Modul-2-Sensorler-ve-Veri-Isleme/) | 1–2 Hafta | Sensörler ve MCU Yazılım Temelleri | Sensör Okuma ve Filtreleme | ADC (`3.3V`), Hız/Sıcaklık Okuma, Filtreleme, Kablo Kopması |
| [**Modül 3: CAN Bus ve Haberleşme**](./Modul-3-CAN-Bus-ve-Haberlesme/) | 2 Hafta | Protokoller ve CAN Bus Mimarisi | Çift Düğüm CAN Haberleşmesi | CAN Mesaj Yapısı, Önceliklendirme, Veri Paketleme, Timeout |
| [**Modül 4: Dashboard ve Sürücü Arayüzü**](./Modul-4-Dashboard-ve-Surucu-Arayuzu/) | 1–2 Hafta | Dashboard ve Sürücü Arayüzü | Dashboard Ekranı ve Stale Data | Kokpit Düzeni, İkaz LED'leri, CAN2 Dinleme, Donmuş Veri Koruması |
| [**Modül 5: Yerli BMS (AMS) Temelleri**](./Modul-5-Yerli-BMS-Temelleri/) | 2 Hafta | BMS Yazılımı ve Temel Kavramlar | BMS İzleme ve Koruma Simülasyonu | Hücre Limitleri, BMS Durum Makinesi, SoC, Dengeleme, Akım Kısma |
| [**Modül 6: Telemetri ve Yardımcı Sistemler**](./Modul-6-Telemetri-ve-Yardimci-Sistemler/) | 2 Hafta | Telemetri, Veri Kaydı ve Soğutma | Seçmeli Alt Sistem Prototipi (A/B/C) | LoRa Paketleme, SD Kayıt, IMU Verisi, Soğutma PWM |

---

## 📁 Repo Yapısı

Repository modüler bir klasör hiyerarşisine sahiptir:

```text
fs26-27-embedded-training-program/
├── .github/
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/
│       └── pr-check.yml
├── .gitignore
├── README.md
├── Modul-1-FS-Kurallari-ve-Yazilim-Guvenligi/
│   ├── README.md
│   └── submissions/
│       └── [Ad]-[Soyad]/
├── Modul-2-Sensorler-ve-Veri-Isleme/
│   ├── README.md
│   └── submissions/
│       └── [Ad]-[Soyad]/
├── Modul-3-CAN-Bus-ve-Haberlesme/
│   ├── README.md
│   └── submissions/
│       └── [Ad]-[Soyad]/
├── Modul-4-Dashboard-ve-Surucu-Arayuzu/
│   ├── README.md
│   └── submissions/
│       └── [Ad]-[Soyad]/
├── Modul-5-Yerli-BMS-Temelleri/
│   ├── README.md
│   └── submissions/
│       └── [Ad]-[Soyad]/
└── Modul-6-Telemetri-ve-Yardimci-Sistemler/
    ├── README.md
    └── submissions/
        └── [Ad]-[Soyad]/
```

* Her modül klasöründeki `README.md` dosyasında sunum soruları, proje adımları ve beklenen teslim dosyaları yer alır.
* Her modülün içindeki `submissions` klasörü, ödevlerinizi yükleyeceğiniz havuzdur.

---

## 📏 İsimlendirme ve Dosya Standartları (ÇOK ÖNEMLİ)

Mühendislik disiplininin ilk kuralı standartlara uymaktır. Tüm teslimlerde aşağıdaki kurallar zorunludur ve açılan her PR **otomatik olarak** kontrol edilir:

* **BOŞLUK (Space) KARAKTERİ YASAKTIR.**
* **TÜRKÇE KARAKTER (`ç, ğ, ı, ö, ş, ü, Ç, Ğ, İ, Ö, Ş, Ü`) YASAKTIR.** Yalnızca İngilizce harfler kullanılmalıdır.
* Her kelime **Büyük Harfle** başlamalı ve kelimeler tire (`-`) ile ayrılmalıdır (`PascalCase-Tireli`).

### 1. Klasör İsmi Formatı
Ödev klasörünüz, ilgili modülün `submissions` klasörü altında **yalnızca adınız ve soyadınızdan** oluşmalıdır:
`[Ad]-[Soyad]`

* ✅ `Zuleyha-Nur-Gunes`
* ❌ `zuleyha-nur-gunes` *(Küçük harf yasak)*
* ❌ `Zuleyha Nur Gunes` *(Boşluk yasak)*
* ❌ `Züleyha-Nur-Güneş` *(Türkçe karakter yasak)*
* ❌ `Zuleyha-Nur-Gunes-Modul-1` *(Ekstra ekler yasak, sadece isim-soyisim)*

### 2. Dosya İsmi Formatı
Ödev dosyalarınız da aynı disipline ve ilgili modülün `README.md` dosyasındaki şablona uymalıdır:
* ✅ `Zuleyha-Nur-Gunes-Sensorler-Sunum.pdf`
* ✅ `Sensor-Okuma-Filtreleme.c`
* ✅ `Test-Sonuclari-ve-Rapor.md`
* ❌ `sunum.pdf` *(İsimsiz / küçük harf yasak)*
* ❌ `kod 1.c` *(Boşluklu dosya yasak)*

### 3. Dosya Boyutu ve Medya Kuralları
* **Maksimum dosya boyutu:** Dosya başına en fazla **10 MB** (PDF'ler gerekirse sıkıştırılmalıdır).
* **Video dosyaları yasaktır:** `.mp4`, `.mov`, `.avi`, `.mkv` yüklemeyin. Kanıt için ekran görüntüsü, kısa GIF veya `Rapor.md` içinde video linki paylaşın.
* **Derleme artıkları yasaktır:** `build/`, `Debug/`, `.vscode/`, `__pycache__/`, `.elf`, `.hex`, `.exe` gibi dosyaları yüklemeyin.

---

## 🛠️ Nasıl Ödev Teslim Ederim? (Git Workflow)

> ⛔ **DİKKAT:** GitHub web arayüzünden *"Upload files"* butonunu kullanmak yasaktır. Tüm adımlar terminal ve **Git** üzerinden, **her modül için ayrı bir branch** açılarak yürütülmelidir.

### İlk Kurulum ve Teslim Adımları

1. **Fork:** Sağ üst köşedeki butondan bu repoyu kendi GitHub hesabınıza **Fork** edin.
2. **Clone ve Upstream Tanımlama:** Fork ettiğiniz repoyu bilgisayarınıza indirin ve ana repoyu `upstream` olarak ekleyin:
   ```bash
   git clone https://github.com/<kullanici-adiniz>/fs26-27-embedded-training-program.git
   cd fs26-27-embedded-training-program
   git remote add upstream https://github.com/birbucukformula-Embedded/fs26-27-embedded-training-program.git
   ```
3. **Yeni Branch Açma:** `main` dalına doğrudan commit atmayın; her modül için kendi branch'inizi açın:
   ```bash
   git checkout -b modul-1/ad-soyad
   ```
4. **Dizin Açma:** İlgili modülün `submissions` dizinine gidip kendi klasörünüzü oluşturun:
   ```bash
   cd Modul-1-FS-Kurallari-ve-Yazilim-Guvenligi/submissions
   mkdir Ad-Soyad
   cd Ad-Soyad
   ```
5. **Dosyaları Ekleme:** Sunum PDF'inizi, kaynak kodlarınızı, diyagramlarınızı ve test raporunuzu bu klasöre ekleyin.
6. **Commit & Push:** Değişiklikleri kaydedip kendi branch'inizi GitHub'a gönderin:
   ```bash
   git add .
   git commit -m "feat(modul-1): Ad-Soyad sunum ve proje teslimi"
   git push -u origin modul-1/ad-soyad
   ```
7. **Pull Request (PR):** GitHub'da kendi branch'inizden ana reponun `main` dalına bir **Pull Request (PR)** açın.
   * PR açılırken gelen **kontrol listesini** doldurun.
   * Otomatik kontrolün (**Submission Standard Check**) yeşil (✅) olduğunu doğrulayın. Hata varsa düzeltip aynı branch'e tekrar `git push` yapın.

### Sonraki Modüle Geçerken (Fork Güncelleme)

Yeni bir modüle başlamadan önce `main` dalınızı ana repoyla eşitleyip temiz bir branch açın:
```bash
git checkout main
git pull upstream main
git push origin main
git checkout -b modul-2/ad-soyad
```

---

## 📚 Önerilen Başlangıç Kaynakları

* **Formula Student Kuralları (Resmi 2027 Kitapçığı):** [FS Rules 2027 v1.1 (PDF)](https://www.formulastudent.de/fileadmin/user_upload/all/2027/rules/FS_Rules_2027_v1.1.pdf) · [FSG Rules Sayfası](https://www.formulastudent.de/fsg/rules/)
* **STM32F446ZE & STM32CubeIDE:** [NUCLEO-F446ZE Ürün Sayfası](https://www.st.com/en/evaluation-tools/nucleo-f446ze.html) · [STM32F446xx Reference Manual](https://www.st.com/resource/en/reference_manual/rm0390-stm32f446xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf) · [STM32 Wiki](https://wiki.st.com/stm32mcu/)
* **Git & GitHub Temelleri:** [Git Handbook](https://guides.github.com/introduction/git-handbook/) · [Learn Git Branching (İnteraktif)](https://learngitbranching.js.org/)
* **Simülasyon Ortamları:** [Wokwi](https://wokwi.com/) · [Tinkercad Circuits](https://www.tinkercad.com/circuits)
* **CAN Bus:** [CSS Electronics — CAN Bus Explained](https://www.csselectronics.com/pages/can-bus-simple-intro-tutorial)

---

## 🎯 Değerlendirme Kriterleri

Çalışmalarınız değerlendirilirken aşağıdaki 7 temel kriter dikkate alınacaktır:

1. **Konunun Anlaşılması:** Konunun ne kadar içselleştirildiği ve temel mantığın kavranması.
2. **Araştırma Kaynaklarının Niteliği:** Kullanılan kaynakların doğruluğu ve kural kitapçığı atıfları.
3. **Teknik Terminoloji:** Temel kavramların (SCS, SDC, Plausibility, CAN, ADC vb.) doğru ve yerinde kullanılması.
4. **Uygulamaya Aktarım:** Öğrenilen teorik bilgilerin çalışan bir koda veya simülasyona dökülebilmesi.
5. **Hata Senaryoları ve Testler:** Kablo kopması, gürültü, sınır aşımı veya zaman aşımı gibi olumsuz senaryoların ele alınması.
6. **Kod ve Dokümantasyon Düzeni:** Temiz kod prensipleri, anlaşılır diyagramlar ve düzenli dosya yapısı.
7. **Soru-Cevap:** Sunum esnasında gelen sorulara verilen yanıtlar ve savunabilme yetkinliği.

---

## 📜 Takım Anayasası (Kurallar)

1. **Standart Uyumu & Otomatik Kontrol:** İsimlendirme, Türkçe karakter, boyut veya medya kurallarına uymayan PR'lar otomatik kontrol tarafından işaretlenir ve düzeltilmeden incelemeye alınmaz.
2. **Kopyala-Yapıştır Yasak:** Çalışma mantığını bilmeden doğrudan kod kopyalayıp teslim etmek takımdan ihraç sebebidir.
3. **Yapay Zeka Politikası:** Yapay zeka araçlarını araştırma ve öğrenme amacıyla kullanabilirsiniz; ancak çıktıyı anlamadan ve açıklayamayacak şekilde teslim eden üye sorumlu tutulur.
4. **Profesyonel Commit Mesajları:** Commit mesajları açıklayıcı olmalıdır (Örn: `feat(modul-1): APPS plausibility algoritmasi eklendi` ✅ | `dosya attim` ❌).

---

Bu eğitim sürecinin sonunda hepinizin gömülü sistemler, sensörler, haberleşme protokolleri ve Formula Student araç yazılımları hakkında sağlam bir temel kazanmasını hedefliyoruz.

Başarılar dileriz! Geleceğin yarış mühendisleri. 🏎️🏁
