# 🏎️ Birbuçuk Formula (Adana Formula Student Team) — Gömülü Sistemler Eğitim Programı

Bu repo, **Birbuçuk Formula (Adana Formula Student Team)** bünyesindeki gömülü sistemler aday mühendislerimiz için hazırlanan **Eğitim, Proje ve Görev Takip** platformudur.

---

## 🎯 Vizyon ve Amaç

Embedded Systems birimine katılan yeni üyelerimizin gömülü sistemler alanında kendilerini geliştirmeleri, teknik araştırma yapmayı öğrenmeleri ve takımımızın araç elektroniği altyapısını tanımaları amacıyla bu eğitim sürecini hazırladık.

Bu süreçte sizlerden **yalnızca sunum hazırlamanızı değil, araştırdığınız konuları derinlemesine anlamanızı ve mutlaka uygulamaya dökmenizi** bekliyoruz.

> 💡 **Önemli Not:** Bu konular hakkında daha önceden bilgi sahibi olmanız gerekmemektedir. Takımımızın asıl amacı; araştırma, deneme-yanılma ve uygulama sürecinde öğrenmeniz ve kendinizi gerçek bir yarış mühendisi vizyonuyla geliştirmenizdir.

---

## ⚡ Araç Elektroniği Mimarimiz ve Hedef Platform (Kısa Özet)

Bu eğitim programı doğrudan yarış aracımızdaki **STM32 tabanlı dağıtık elektronik mimariye** sizi hazırlamak üzere tasarlanmıştır:

* **Eğitim & Simülasyon Platformu:** **STM32F446ZE (NUCLEO-F446ZE)** — ARM Cortex-M4 (180 MHz), **3.3 V lojik**, **12-bit ADC (`0–4095`)**, dahili **Çift bxCAN (`CAN1` + `CAN2`)**, donanımsal Timer/PWM/Input Capture, SDIO/SPI/I2C/USART ve dahili **ST-LINK** (Virtual COM Port + Debugger). Geliştirme ortamı: **STM32CubeIDE (C / HAL)**.
  * *Not:* Evde fiziksel kartı olmayan üyeler mantık ve algoritma simülasyonlarını **C / Python / Wokwi** üzerinde geliştirip atölyede **STM32F446ZE** kartına aktarabilir.
* **Çift Hatlı CAN Bus Mimarisi:**
  * **CAN1 — Ana Sürüş Hattı (500 kbps):** `Front Pedal STM32` (APPS, BSE, Ön Hız), `Rear MAIN STM32` (VCU / FSM / Röle & Tork Kontrolü), `DTI 550HV` Inverter ve `Yerli BMS (AMS)`.
  * **CAN2 — Telemetri ve Yardımcı Hat (250 kbps):** `Kokpit Info STM32` (Dashboard, SD Datalogger, LoRa), `IMU`, `Rear Aux STM32` (Soğutma Pompa/Fan, Arka Hız, Sıcaklık, Fren Lambası) ve `Yerli BMS` telemetri portu.
* **Güvenlik Odağı:** Tüm kritik koruma mekanizmaları (APPS Plausibility, SCS, BSPD, IMD, Precharge & AIR kontrolü, CAN Timeout, Stale Data koruması) resmi **FS Rules 2027 v1.1** kurallarına uygun olarak tasarlanır.

---

## 🗺️ Eğitim Programı Mimarisi

Eğitim sürecimiz, teorik araştırma sunumları ile pratik **gömülü yazılım** projelerini doğrudan eşleştiren **6 ana modül** üzerine kurulmuştur:

| Modül | ⏱️ Tahmini Süre | 📚 Sunum Görevi (Araştırma) | 🛠️ Proje Çalışması (Uygulama) | Anahtar Kavramlar |
| :--- | :--- | :--- | :--- | :--- |
| [**Modül 1: FS Kuralları ve Yazılım Güvenliği**](./Modul-1-FS-Kurallari-ve-Yazilim-Guvenligi/) | 1–2 Hafta | FS Rules 2027 ve VCU Güvenliği | VCU Güvenlik & FSM Simülasyonu | APPS (`T 11.8`), SCS (`T 11.9`), BSPD (`T 11.6`), Precharge (`EV 5.7`), RTD |
| [**Modül 2: Sensörler ve Veri İşleme**](./Modul-2-Sensorler-ve-Veri-Isleme/) | 1–2 Hafta | Sensörler ve MCU Yazılım Temelleri | Sensör Okuma, Filtreleme ve Fail-Safe | Timer/Interrupt, ADC (`0.5V–4.5V`), Tekerlek Hızı, NTC, Moving Avg/EMA |
| [**Modül 3: CAN Bus ve Haberleşme**](./Modul-3-CAN-Bus-ve-Haberlesme/) | 2 Hafta | Protokoller ve CAN Yazılım Mimarisi | Çift Düğüm CAN RX/TX ve Timeout | CAN 2.0A/B, Arbitrasyon, DBC/Byte Packing, SCS Timeout (`≤500ms`), Çift CAN |
| [**Modül 4: Dashboard ve Sürücü Arayüzü**](./Modul-4-Dashboard-ve-Surucu-Arayuzu/) | 1–2 Hafta | Dashboard ve HMI Yazılımı | Dashboard Arayüzü ve Stale Data | Veri Hiyerarşisi, AMS/IMD/TS-off LED, CAN2 Filtre, Stale Data (`≤500ms`) |
| [**Modül 5: Yerli BMS (AMS) Temelleri**](./Modul-5-Yerli-BMS-Temelleri/) | 2 Hafta | BMS Yazılım Mimarisi ve Algoritmaları | BMS İzleme, Koruma ve Dengeleme | FS Rules 2027 (`EV 5.8`), `500ms/1s` Koruma, BMS FSM, SoC, Balancing, DCL |
| [**Modül 6: Telemetri ve Yardımcı Sistemler**](./Modul-6-Telemetri-ve-Yardimci-Sistemler/) | 2 Hafta | Telemetri, Loglama ve Yardımcı Yazılım | Alt Sistem Uzmanlık Prototipi (A/B/C) | LoRa Binary/CRC, SD Ring Buffer, IMU CAN2, Soğutma PWM Fail-Safe |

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

* Her modül klasöründeki `README.md` dosyasında sunum soruları, proje adımları, teknik isterler ve test beklentileri yer alır.
* Her modülün içindeki `submissions` klasörü, ilgili modüle ait sunum ve proje ödevlerinizi yükleyeceğiniz havuzdur.

---

## 📏 İsimlendirme ve Dosya Standartları (ÇOK ÖNEMLİ)

Mühendislik disiplininin ilk kuralı standartlara uymaktır. Tüm teslimlerde aşağıdaki kurallar zorunludur ve açılan her PR **otomatik olarak (GitHub Actions)** kontrol edilir:

* **BOŞLUK (Space) KARAKTERİ YASAKTIR.**
* **TÜRKÇE KARAKTER (`ç, ğ, ı, ö, ş, ü, Ç, Ğ, İ, Ö, Ş, Ü`) YASAKTIR.** Yalnızca İngilizce (ASCII) karakterler kullanılmalıdır.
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
* ✅ `Sensor-Okuma-Filtreleme.ino`
* ✅ `Test-Sonuclari-ve-Rapor.md`
* ❌ `sunum.pdf` *(İsimsiz / küçük harf yasak)*
* ❌ `kod 1.c` *(Boşluklu dosya yasak)*

### 3. Dosya Boyutu ve Medya Kuralları
* **Maksimum dosya boyutu:** Tekil dosya başına en fazla **10 MB** (Sunum PDF'lerinizi gerekirse sıkıştırarak yükleyin).
* **Video dosyaları yasaktır:** `.mp4`, `.mov`, `.avi`, `.mkv` gibi video dosyalarını repoya yüklemeyin. Çalışma kanıtı için kısa bir GIF, ekran görüntüsü veya `Rapor.md` içinde harici video bağlantısı (YouTube Unlisted / Google Drive) paylaşın.
* **Derleme artıkları yasaktır:** `build/`, `.vscode/`, `__pycache__/`, `.elf`, `.hex`, `.exe` gibi dosyaları commit etmeyin (`.gitignore` tarafından hariç tutulmuştur).

---

## 🛠️ Nasıl Ödev Teslim Ederim? (Git Workflow)

> ⛔ **DİKKAT:** GitHub web arayüzünden *"Upload files"* butonunu kullanmak kesinlikle yasaktır. Tüm adımlar terminal ve **Git** üzerinden, **her modül için ayrı bir branch** açılarak yürütülmelidir.

### İlk Kurulum ve Teslim Adımları

1. **Fork:** Sağ üst köşedeki butondan bu repoyu kendi GitHub hesabınıza **Fork** edin.
2. **Clone ve Upstream Tanımlama:** Fork ettiğiniz repoyu bilgisayarınıza indirin ve ana repoyu `upstream` olarak ekleyin:
   ```bash
   git clone https://github.com/<kullanici-adiniz>/fs26-27-embedded-training-program.git
   cd fs26-27-embedded-training-program
   git remote add upstream https://github.com/birbucukformula-Embedded/fs26-27-embedded-training-program.git
   ```
3. **Yeni Branch Açma (Önemli):** `main` dalına doğrudan commit atmayın; her modül için kendi branch'inizi oluşturun:
   ```bash
   git checkout -b modul-1/ad-soyad
   ```
4. **Dizin Açma:** İlgili modülün `submissions` dizinine gidip kendi klasörünüzü oluşturun:
   ```bash
   cd Modul-1-FS-Kurallari-ve-Yazilim-Guvenligi/submissions
   mkdir Ad-Soyad
   cd Ad-Soyad
   ```
5. **Dosyaları Ekleme:** Sunum PDF'inizi, kaynak kodlarınızı, devre şemalarınızı ve test çıktılarınızı bu klasöre ekleyin.
6. **Commit & Push:** Değişiklikleri kaydedin ve kendi branch'inizi GitHub'a gönderin:
   ```bash
   git add .
   git commit -m "feat(modul-1): Ad-Soyad sunum ve proje teslimi"
   git push -u origin modul-1/ad-soyad
   ```
7. **Pull Request (PR):** GitHub'da kendi branch'inizden ana reponun `main` dalına bir **Pull Request (PR)** açın.
   * PR açılırken ekrana gelen **kontrol listesini** doldurun.
   * Otomatik standart kontrolünün (**Submission Standard Check**) yeşil (✅) olduğunu doğrulayın. Hata alırsanız logdaki açıklamaya göre düzeltip aynı branch'e tekrar `git push` yapmanız yeterlidir.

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

* **Git & GitHub Temelleri:** [Git Handbook](https://guides.github.com/introduction/git-handbook/) · [Learn Git Branching (İnteraktif)](https://learngitbranching.js.org/)
* **Simülasyon Ortamları:** [Wokwi (Arduino / ESP32 / STM32)](https://wokwi.com/) · [Tinkercad Circuits](https://www.tinkercad.com/circuits)
* **CAN Bus:** [CSS Electronics — CAN Bus Explained](https://www.csselectronics.com/pages/can-bus-simple-intro-tutorial)
* **Formula Student Kuralları (Resmi 2027 Kitapçığı):** [FS Rules 2027 v1.1 (PDF)](https://www.formulastudent.de/fileadmin/user_upload/all/2027/rules/FS_Rules_2027_v1.1.pdf) · [FSG Rules Sayfası](https://www.formulastudent.de/fsg/rules/)
* **STM32F446ZE & STM32CubeIDE:** [NUCLEO-F446ZE Ürün Sayfası](https://www.st.com/en/evaluation-tools/nucleo-f446ze.html) · [STM32F446xx Reference Manual (RM0390)](https://www.st.com/resource/en/reference_manual/rm0390-stm32f446xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf) · [STM32 Wiki](https://wiki.st.com/stm32mcu/)

---

## 🎯 Değerlendirme Kriterleri

Çalışmalarınız değerlendirilirken aşağıdaki 7 temel kriter dikkate alınacaktır:

1. **Konunun Anlaşılması:** Konunun ne kadar içselleştirildiği ve temel mantığın kavranması.
2. **Araştırma Kaynaklarının Niteliği:** Kullanılan kaynakların doğruluğu, kural kitapçığı atıfları ve teknik güvenilirliği.
3. **Teknik Terminoloji:** Kavramların (Arbitrasyon, Plausibility, Fail-Safe, ADC, SCS vb.) doğru ve yerinde kullanılması.
4. **Uygulamaya Aktarım:** Öğrenilen teorik bilgilerin çalışan bir koda veya simülasyona dökülebilmesi.
5. **Hata Senaryoları ve Testler:** Kablo kopması, aşırı gürültü, sınır aşımı veya zaman aşımı gibi olumsuz senaryoların ele alınması.
6. **Kod ve Dokümantasyon Düzeni:** Temiz kod prensipleri, açıklayıcı şemalar ve düzenli dosya yapısı.
7. **Soru-Cevap:** Sunum esnasında takım liderleri ve üyelerden gelen sorulara verilen yanıtlar ve savunabilme yetkinliği.

---

## 📜 Takım Anayasası (Kurallar)

1. **Standart Uyumu & Otomatik Kontrol:** İsimlendirme, Türkçe karakter, boyut veya medya kurallarına uymayan PR'lar otomatik kontrol (`Submission Standard Check`) tarafından işaretlenir ve düzeltilmeden (**Request Changes**) incelemeye alınmaz.
2. **Kopyala-Yapıştır Yasak:** Kodun veya devrenin çalışma mantığını bilmeden doğrudan kopyalayıp yapıştırmak takımdan ihraç sebebidir.
3. **Yapay Zeka Politikası:** LLM ve AI araçlarını (ChatGPT, Claude, Gemini vb.) araştırma ve öğrenme amacıyla kullanabilirsiniz; ancak çıktıyı doğrulamadan, anlamadan ve açıklayamayacak şekilde teslim eden üye sorumlu tutulur.
4. **Profesyonel Commit Mesajları:** Commit mesajları açıklayıcı olmalıdır (Örn: `feat(modul-1): APPS plausibility algoritmasi eklendi` ✅ | `dosya attim` ❌).

---

Bu eğitim sürecinin sonunda hepinizin gömülü sistemler, sensörler, haberleşme protokolleri ve Formula Student araç elektroniği hakkında sağlam bir temel kazanmasını hedefliyoruz.

Başarılar dileriz! Geleceğin yarış mühendisleri. 🏎️🏁
