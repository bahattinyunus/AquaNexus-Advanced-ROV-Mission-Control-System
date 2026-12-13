# 🌊 AquaNexus: Gelişmiş ROV Görev Kontrol Sistemi

[![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Python Sürümü](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/)
[![Durum](https://img.shields.io/badge/durum-aktif-success.svg)]()
[![Güvenilirlik](https://img.shields.io/badge/G%C3%BCvenilirlik-NASA_Standartlar%C4%B1-orange)]()
[![Donanım](https://img.shields.io/badge/Donan%C4%B1m-Pixhawk_%7C_Jetson-green)]()

AquaNexus, yeni nesil Uzaktan Kumandalı Araçlar (ROV) için titizlikle tasarlanmış yüksek performanslı bir görev kontrol sistemidir. Birçok sistem temel su altı navigasyonunu desteklerken, AquaNexus; karmaşık telemetri işleme, gelişmiş kontrol mantığı ve otonom görev yönetimini tek ve yüksek derecede ölçeklenebilir bir mimaride birleştirerek kendini farklılaştırır. Temelinde modülerlik ve kararlılıkla inşa edilen sistem, iletişim gecikmesi ve çevresel basıncın önemli zorluklar teşkil ettiği en zorlu su altı ortamlarında bile tutarlı performans sağlar. Motorumuz, sıfır veri paketi kaybı (zero-drop) ilkesiyle tasarlanmıştır ve aracın elektriksel olarak gürültülü endüstriyel ortamlarda veya derin deniz termal bacalarında navigasyon yaparken bile kritik telemetri bağlantısının kararlı kalmasını sağlar.

---

## 🚀 Vizyon ve Misyon

### Vizyonumuz
İnsan operatörler ile derin okyanusun en ulaşılmaz noktaları arasında akıllı ve otonom bir köprü kurarak su altı keşfinin sınırlarını yeniden tanımlamak. Su altı görevlerinin insanın fiziksel varlığıyla sınırlı kalmadığı; algılayabilen, uyum sağlayabilen ve eşi görülmemiş bir özerklikle hareket edebilen akıllı sistemlerle güçlendirildiği bir gelecek hayal ediyoruz. Bu vizyon, bizi su altı SLAM (Eşzamanlı Konumlandırma ve Haritalama), çoklu ajan iş birliği ve "döngüde insan" (human-in-the-loop) kontrol sistemleri alanlarında sürekli yenilik yapmaya sevk ederek AquaNexus'un deniz robotiğinin ön saflarında kalmasını sağlar.

### Misyonumuz
*   **Hassas Kontrol:** Temel mühendislik hedefimiz, kusursuz 6-Serbestlik Dereceli (DOF) stabilizasyon uygulamaktır. Gelişmiş PID algoritmaları ve gerçek zamanlı akıntı kompanzasyonu kullanarak, ROV'ların hassas biyolojik örneklemeden ağır sanayi altyapı bakımına kadar karmaşık su altı manevralarını cerrahi hassasiyetle gerçekleştirmesini sağlıyoruz. Bu süreç, hareketin akıcı, tepkisel ve öngörülebilir olmasını sağlamak için IMU veri füzyonu ve motor eğrisi haritalaması ile derin entegrasyonu içerir.
*   **Gerçek Zamanlı Zeka:** Muazzam miktardaki telemetri ve görsel veriyi milisaniyeler içinde işlemeyi hedefliyoruz. Ham sensör girdilerini uygulanabilir zekaya dönüştürerek, AquaNexus operatörlerin anlık olarak kritik görev kararları vermesini sağlar, riskleri en aza indirir ve derin deniz operasyonlarının başarı oranını maksimize eder. Kenar bilişim (edge-computing) prensiplerimiz, veri paketlerinin araç üzerinde önceden işlenmesini sağlayarak umbilical (göbek bağı) bağlantısı için bant genişliği gereksinimlerini azaltır.
*   **Modüler Mükemmeliyet:** Her görevin benzersiz olduğunun bilinciyle, göreve özel sensör ve aktüatör entegrasyonu için sağlam ve dökümante edilmiş bir çerçeve sunuyoruz. İster sonar haritalama, ister endüstriyel denetimler veya çevresel araştırmalar olsun, AquaNexus her türlü ROV sisteminin çok yönlü kalbi olacak şekilde tasarlanmıştır. Bu esneklik, yeni sensörlerin YAML dosyalarında tanımlanabildiği ve geliştirme sırasında çalışırken değiştirilebildiği (hot-swap) eklenti tabanlı bir mimari ile elde edilir.

---

## 🏗️ Teknik Mimari

AquaNexus, aşırı su altı ortamlarında maksimum güvenilirlik ve sürdürülebilirlik sağlamak için titizlikle tasarlanmış modüler bir mimari izler. Sistemimiz, düşük seviyeli donanım iletişiminden yüksek seviyeli görev stratejisine kadar her şeyi yöneten bağımsız ancak uyumlu katmanlar halinde yapılandırılmıştır. Bu sorumluluk ayrımı, güvenlik katmanlarının bağımsız olarak denetlenmesine olanak tanır ve yüksek seviyeli bir kullanıcı arayüzü bileşeni arızalansa bile çekirdek stabilizasyon ve güvenlik döngülerinin otonom olarak çalışmaya devam etmesini sağlar.

```mermaid
graph TD
    subgraph Kontrol_Katmani [Kontrol Katmanı]
        UI["Görev Kontrol Arayüzü (PyQt / Gelişmiş Web Hubı)"] --> CC["Komuta Merkezi (Merkezi Orkestratör)"]
        CC --> MM["Görev Yöneticisi (Stratejik Görev Zamanlayıcı)"]
    end
    
    subgraph Yurutme_Katmani [Yürütme Katmanı]
        MM --> CL["Kontrol Mantığı (PID / 6-DOF Stabilizasyon)"]
        CL --> TA["İtici Aktüatörleri (PWM / CAN Bus Arayüzü)"]
    end
    
    subgraph Algi_Katmani [Algı Katmanı]
        TS["Telemetri Sistemi (Çoklu Protokol Veri Ayrıştırıcı)"] --> CC
        TS --> SD["Sensör Veri Merkezi (Yüksek Verimli DB)"]
        SD --> PR["Basınç ve Derinlik Analiz Motorları"]
        SD --> IMU["Yönelim ve IMU Veri Füzyonu"]
        SD --> VI["Görsel Zeka (OpenCV Hubı)"]
    end

    classDef default fill:#112244,stroke:#3344cc,stroke-width:2px,color:#fff;
    classDef layer fill:#001133,stroke:#003366,stroke-dasharray: 5 5,color:#fff;
```

---

## 💻 Donanım Uyumluluğu ve Entegrasyon

AquaNexus yazılım yığını, çok çeşitli uçuş kontrolörlerini, yardımcı bilgisayarları ve oşinografik sensörleri destekleyecek şekilde donanımdan bağımsız olarak mühendislik edilmiştir. Bu uyumluluk, ROV ekiplerinin görev kontrol yazılımlarını yeniden yazmaya gerek kalmadan donanımlarını yükseltebilmelerini sağlar ve böylece uzun vadeli teknik yatırımlarını korur.

*   **Uçuş Kontrolörleri:** Pixhawk 6 Blue ve Cube Orange gibi MAVLink özellikli kontrolörler için yerel destek sunarak ArduSub ekosistemleriyle sorunsuz entegrasyon sağlar.
*   **Yardımcı Bilgisayarlar:** Kenar YZ görevleri için **NVIDIA Jetson Nano/Orin** ve genel amaçlı yük yönetimi için **Raspberry Pi 4/5** üzerinde optimize edilmiş performans.
*   **Sensörler:** **Blue Robotics (Bar30/IMU)**, **Ping Ekosounder**'lar ve çeşitli su kalitesi sensörleri (pH, Tuzluluk, Sıcaklık) için önceden yapılandırılmış sürücüler.
*   **Aktüatörler:** Yüksek güvenilirlikli itici dizilimleri için hem standart PWM ESC'ler hem de gelişmiş CAN Bus tabanlı fırçasız motor kontrolörleri desteği.

---

## 🛡️ Güvenlik ve Operasyonel Protokoller

Güvenlik, AquaNexus için sadece bir özellik değil; geliştirme yaşam döngümüzün temel kısıtıdır. Yüksek basınçlı ve düşük görüş mesafeli ortamlarda operasyon yapmak, kendi sağlığı konusunda "paranoyak" olan ve insan müdahalesi olmadan hata güvenliği (fail-safe) manevralarını gerçekleştirebilen bir sistem gerektirir.

1.  **Watchdog İzleme:** Bağımsız bir denetleyici süreç her kritik modülü izler. Eğer bir telemetri duraksaması veya hatalı kontrol komutu tespit edilirse, sistem otomatik olarak kontrollü bir havada kalma (hover) durumunu tetikler.
2.  **Failsafe Tetikleyicileri:** Umbilical bağlantısının kesilmesi (Leash-Loss), düşük batarya voltajı ve sızıntı tespiti (fiziksel donanım sensörü gereklidir) için programlanabilir hata güvenliği mekanizmaları. Bu durumlarda araç otonom olarak "Yüzeye Dön" veya "Yumuşak İniş" protokolünü gerçekleştirebilir.
3.  **Operasyon Öncesi Kontroller:** Dahili GUI tabanlı sürüş öncesi kontrol listesi, aracın dalışına izin verilmeden önce tüm iticilerin tepki verdiğinden, sensörlerin kalibre edildiğinden ve veri bağlantılarının kabul edilebilir gecikme sınırları içinde olduğundan emin olunmasını sağlar.

---

## 📊 Veri Kaydı ve Görev Analitiği

AquaNexus, dalış sonrası analiz için bir görevin her milisaniyesini yakalamak üzere tasarlanmış yüksek doğruluklu bir kayıt motoruna sahiptir. Bu veriler, aracın akıntılardaki davranışını anlamak, sensör kaymalarını tespit etmek ve endüstriyel denetimler için denetim izleri sağlamak açısından kritiktir.

*   **Blackbox Kaydı:** Tüm itici çıktılarını ve ham IMU verilerini kaydeden, titreşim analizi için 400Hz'e kadar kayıt yapabilen düşük seviyeli C tabanlı kayıt motoru.
*   **Görev Telemetrisi:** Görev hedeflerini araç durumuyla ilişkilendiren ve hangi örneklerin nerede alındığını veya anomalilerin nerede bulunduğunu incelemeyi kolaylaştıran yüksek seviyeli YAML formatlı günlükler.
*   **Entegre Görselleştirme:** Görev sonrası oynatma araçları, operatörlerin aracın uçuş rotasını 3 boyutlu bir ortamda görselleştirmesini; termal, basınç ve vizyon verileriyle eşleştirerek kapsamlı raporlama yapmasını sağlar.

---

## �️ Proje Yapısı

Proje, profesyonel geliştirme standartlarını ve sorumlulukların net bir şekilde ayrılmasını teşvik edecek şekilde organize edilmiştir, böylece kod tabanı karmaşıklığı artsa bile okunabilir kalır.

*   **`src/`:** Projenin çekirdek uygulama mantığını içeren motoru.
    *   **`telemetry.py`:** Çeşitli protokollerden (I2C, Seri, ROS) gerçek zamanlı sensör veri alımını yönetir ve işlemeden önce veri bütünlüğünü sağlar.
    *   **`control_logic.py`:** 8 iticili konfigürasyonlar için karmaşık PID kontrol döngülerini ve ters kinematiği içerir, 6 eksen boyunca stabilizasyon ve akıcı harekete odaklanır.
    *   **`mission_manager.py`:** Otonom görev zamanlamasını ve görev durumu yönetimini koordine ederek karmaşık çok aşamalı su altı operasyonlarına olanak tanır.
*   **`config/`:** Merkezi YAML tabanlı sistem parametreleri. Bu, kullanıcıların kod tabanını değiştirmeden araca özgü sabitleri (itki katsayıları veya sensör ofsetleri gibi) kalibre etmesine olanak tanıyarak farklı araç şasileri üzerinde hızlı kurulum sağlar.
*   **`docs/`:** Yarışma ekipleri için P&L (Kar-Zarar) raporları, teknik spesifikasyonlar ve operasyonel güvenlik ve bakım için kullanıcı kılavuzlarından oluşan kapsamlı bir kütüphane.
*   **`tests/`:** Yazılım güncellemelerinin canlı görevler veya otonom aşamalar sırasında araç güvenliğini tehlikeye atmamasını sağlamak için tam bir birim ve entegrasyon test paketi.

---

## 🏁 Hızlı Başlangıç ve Dağıtım

### 1. Kurulum ve Ortam Hazırlığı
Geliştirme veya dağıtıma başlamak için depoyu klonlayın ve özel bir sanal ortam (virtual environment) kurun. Bu, AquaNexus bağımlılıklarının sistem seviyesindeki paketlerinizle çakışmamasını sağlar ve ekip çalışmaları için tekrarlanabilir bir ortam sunar.

```bash
# En güncel geliştirme dalını klonlayın
git clone https://github.com/bahattinyunus/AquaNexus-Advanced-ROV-Mission-Control-System.git
cd AquaNexus-Advanced-ROV-Mission-Control-System

# Sanal ortam oluşturun ve etkinleştirin
python -m venv venv
source venv/bin/activate  # Windows üzerinde: .\venv\Scripts\activate

# Bağımlılıkları yükleyin (requirements.txt geliştirme aşamasındadır)
pip install -r requirements.txt
```

### 2. Konfigürasyon ve Kalibrasyon
İlk dalıştan önce `config/settings.yaml` dosyasını düzenlemek kritik öneme sahiptir. Bu dosya, itici konumları ve sensör kalibrasyon sabitleri gibi aracınızın fiziksel özelliklerini tanımlar. Buradaki doğru kalibrasyon, stabil bir duruş ile görev başarısızlığı arasındaki farkı belirler; suya girmeden önce tüm eksenler için "Kuru Havuz" testleri yapmanızı öneririz.

---

## 🗺️ Gelecek Yol Haritası

AquaNexus projesi, otonom su altı zekası vizyonumuzun rehberliğinde sürekli bir gelişim halindedir. Topluluğu, bu iddialı dönüm noktalarına ulaşmak için bize katılmaya davet ediyoruz.

- [ ] **Aşama 1 (Kış 2025):** ArduSub MAVLink protokolü ile tam entegrasyon ve gerçek zamanlı görselleştirme paneli.
- [ ] **Aşama 2 (Bahar 2026):** Görsel işaretçiler kullanarak OpenCV tabanlı otonom yanaşma ve istasyon tutma.
- [ ] **Aşama 3 (Yaz 2026):** "AquaSwarm" uygulaması – birden fazla küçük ROV kullanarak koordineli haritalama için çoklu ajan protokolü.
- [ ] **Aşama 4 (2027+):** Sinir ağı tabanlı biyolojik tür tanımlama ve otonom habitat haritalama.

---

## 🛠️ Teknoloji Yığını (Tech Stack)

AquaNexus, en zorlu görevlerde bile en yüksek performansı ve güvenilirliği sağlamak amacıyla modern ve endüstriyel olarak kanıtlanmış bir teknoloji yığını üzerine inşa edilmiştir.

*   **Çekirdek Dil:** **Python 3.10+** - Hızlı prototipleme ve geniş kütüphane desteği nedeniyle tercih edilmiştir. Kritik performans gerektiren döngüler için C-uzantılı kütüphanelerle optimize edilmiştir.
*   **İletişim Protokolleri:** 
    *   **MAVLink:** Uçuş kontrolörleri ile standartlaştırılmış, düşük bant genişliğine uygun telemetri iletişimi.
    *   **ZeroMQ:** Modüller arası asenkron ve yüksek hızlı veri transferi için tercih edilen mesajlaşma katmanı.
    *   **Socket.io:** Web tabanlı arayüzler için gerçek zamanlı, çift yönlü veri akışı.
*   **Veri İşleme ve Analiz:**
    *   **NumPy:** Yüksek hızlı matris işlemleri ve sensör verilerini filtreleme algoritmaları.
    *   **pandas:** Görev sonrası analizler için zaman serisi verilerinin yapılandırılması.
*   **Görsel Zeka & UI:**
    *   **OpenCV:** Nesne tanıma, mesafe ölçümü ve su altı görüntü iyileştirme için merkezi görüntü işleme kütüphanesi.
    *   **PyQt6:** Masaüstü kontrol arayüzü için düşük gecikmeli, endüstriyel standartta grafik arayüz çatısı.

---

## 🔗 Sistem Entegrasyonu (System Integration)

AquaNexus, heterojen bir donanım ekosisteminde sorunsuz bir şekilde çalışmak üzere tasarlanmış, katmanlı bir entegrasyon stratejisine sahiptir.

1.  **Alt Seviye Entegrasyon (Hardware-to-Controller):** Pixhawk gibi飛行 kontrolörleri, iticilerle PWM üzerinden doğrudan konuşurken, AquaNexus bu süreci yüksek seviyeli komutlarla yönetir. "Inverse Kinematics" motorumuz, operatörün 6 eksenli komutlarını anlık olarak itici sinyallerine dönüştürür.
2.  **Modüler İletişim (Inter-Process Communication - IPC):** Sistemimizdeki her modül (telemetri, vizyon, kontrol) bağımsız bir süreç olarak çalışabilir. Bu, bir modül kilitlendiğinde diğerlerinin çalışmaya devam etmesini ve sistemin güvenli bir şekilde kurtarılmasını sağlar.
3.  **Ağ ve Uzaktan Erişim:** Araç üzerindeki sistem, ana yer istasyonuna (GCS) şifrelenmiş bir TCP/UDP tüneli üzerinden bağlanır. Bu, internet üzerinden bile güvenli uzaktan operasyona olanak tanır.

---

## 🔧 Hata Giderme ve SSS

### Sıkça Karşılaşılan Sorunlar ve Çözümleri

*   **Soru:** Telemetri bağlantısı sık sık kopuyor, ne yapmalıyım?
    *   **Çözüm:** Baud rate ayarlarını `config/settings.yaml` üzerinden kontrol edin. Umbilical kablosundaki elektriksel paraziti azaltmak için korumalı (shielded) kablo kullandığınızdan ve sinyal kablolarının güç kablolarından uzak olduğundan emin olun.
*   **Soru:** Araç su altında bir tarafa çekme yapıyor.
    *   **Çözüm:** "Motor Calibration" sekmesi altındaki motor eğrilerini kontrol edin. Bir itici, diğerlerinden daha az performans veriyor olabilir veya aracın ağırlık merkezi/balast ayarı dengesiz olabilir.
*   **Soru:** Görüntü işleme kütüphanesi çok fazla CPU tüketiyor.
    *   **Çözüm:** `vision_config.yaml` içindeki FPS değerini düşürün veya çözümleme boyutunu (resolution) optimize edin. NVIDIA Jetson kullanıyorsanız, OpenCV'nin CUDA desteğiyle derlendiğinden emin olun.

---

## 📚 Referanslar ve Standartlar

AquaNexus'un tasarımı, uluslararası kabul görmüş su altı robotiği ve güvenlik standartlarına dayanmaktadır:

*   **NASA Technical Standards:** Yazılım hata toleransı ve kritik durum yönetimi prensipleri.
*   **NOAA Deep-Sea Research Guidelines:** Veri toplama doğruluğu ve çevresel koruma protokolleri.
*   **MATE ROV Competition Rules:** Teknik raporlama yapısı ve elektrik güvenliği (Safety First) gereksinimleri.
*   **ArduSub Documentation:** MAVLink entegrasyonu ve su altı navigasyon algoritmaları için temel kaynak.

---

## 🧑‍💻 Geliştirici Bilgileri

Bu projenin vizyonu, teknik mimarisi ve çekirdek geliştirme süreçleri aşağıdaki uzman tarafından kurgulanmıştır. AquaNexus, akademik disiplin ile endüstriyel standartların birleştiği bir mühendislik tutkusunun ürünüdür. Geliştirici, su altı robotik sistemlerinin geleceğini yazılımla şekillendirmeye kararlıdır.

**Bahattin Yunus Çetin**
*   **Unvan:** BT Mimarı ve Robotik Stratejisti
*   **Eğitim Durumu:** Trabzon Of'ta üniversite öğrencisi. Akademik yolculuğunda sistem mimarisi ve otonom yazılımlar üzerine yoğunlaşarak, genç yaşta karmaşık mühendislik problemlerine yenilikçi çözümler üretmeyi hedeflemiştir.
*   **GitHub:** [bahattinyunus](https://github.com/bahattinyunus) - Açık kaynak dünyasına ve topluluk gelişimine katkı sağlayan, robotik yazılım mimarileri üzerine çalışan aktif bir profil.
*   **LinkedIn:** [bahattinyunus](https://www.linkedin.com/in/bahattinyunus/) - Profesyonel ağını genişleterek, su altı teknolojileri ve yapay zeka alanındaki gelişmeleri yakından takip eden bir stratejist.

---

## 📄 Lisans ve Katkı

Bu proje **MIT Lisansı** altında korunmaktadır. Bu, yazılımın hem ticari hem de kişisel projelerde kullanımı için geniş özgürlükler tanırken, geliştiricinin sorumluluk muafiyetini ve telif haklarını koruma altına alır. Projemize katkıda bulunmak isteyen herkesi [CONTRIBUTING.md](CONTRIBUTING.md) dosyasındaki yönergeleri takip etmeye davet ediyoruz.ਊ瀼愠楬湧∽散瑮牥㸢 㰠畳㹢敄楳湧戠⁹猼牴湯㹧牁瑡䐠湹浡捩㱳猯牴湯㹧⼼畳㹢㰊瀯ਾ

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>AquaNexus Advanced ROV Mission Control System — YAZILIM MİMARİSİ</h3>

<p>
  <i>Sağlam, ölçeklenebilir ve geleceğe hazır yazılım mimarisi için geliştirildi.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/AquaNexus-Advanced-ROV-Mission-Control-System#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-YAZILIM%20M%C4%B0MAR%C4%B0S%C4%B0-C8102E?style=for-the-badge" alt="PROJECT FOCUS: YAZILIM MİMARİSİ" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/AquaNexus-Advanced-ROV-Mission-Control-System#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
