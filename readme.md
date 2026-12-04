[readme.md](https://github.com/user-attachments/files/35869629/readme.md)
# Triple-Output Linear Power Supply (LM317T / LM337T / 7805)

# Üç Çıkışlı Simetrik ve Sabit +5V Ayarlanabilir DC Güç Kaynağı

**🇬🇧 EN:** An analog linear DC power supply designed and simulated in **Proteus 8**. It provides a symmetric variable dual-rail output (**+1.25 V to +22 V** and **−1.25 V to −22 V**) alongside a dedicated regulated **+5 V** logic rail, complete with input fuse protection, reverse-discharge protection diodes, and LED status indicators.

**🇹🇷 TR:** **Proteus 8** ile tasarlanıp simüle edilen analog doğrusal bir DC güç kaynağıdır. Giriş sigortası, ters deşarj koruma diyotları ve LED durum göstergeleriyle birlikte simetrik ayarlanabilir çift çıkış (**+1.25 V – +22 V** ve **−1.25 V – −22 V**) ile sabit **+5 V** lojik besleme hattı sunar.

📄 [Schematic / Devre şeması (PDF)](https://www.google.com/search?q=https%3A%2F%2Fwww.google.com%2Fsearch%3Fq%3DTriple-Output-Linear-Power-Supply.PDF)

## Contents / İçindekiler

1. [Features / Özellikler](https://www.google.com/search?q=%231-features--%C3%B6zellikler)

2. [Components / Kullanılan Elemanlar](https://www.google.com/search?q=%232-components--kullan%C4%B1lan-elemanlar)

3. [How It Works / Çalışma Prensibi](https://www.google.com/search?q=%233-how-it-works--%C3%A7al%C4%B1%C5%9Fma-prensibi)

4. [Example Test Cases / Örnek Test Değerleri](https://www.google.com/search?q=%234-example-test-cases--%C3%B6rnek-test-de%C4%9Ferleri)

5. [Files / Dosyalar](https://www.google.com/search?q=%235-files--dosyalar)

6. [How To Run / Nasıl Çalıştırılır](https://www.google.com/search?q=%236-how-to-run--nas%C4%B1l-%C3%A7al%C4%B1%C5%9Ft%C4%B1r%C4%B1l%C4%B1r)

7. [Notes / Notlar](https://www.google.com/search?q=%237-notes--notlar)

8. [License / Lisans](https://www.google.com/search?q=%238-license--lisans)

## 1. Features / Özellikler

**🇬🇧 EN:**

* **Positive variable rail:** Adjustable from **+1.25 V to +22 V** using **LM317T** and a **5 kΩ** potentiometer (`RV1`).

* **Negative variable rail:** Adjustable from **−1.25 V to −22 V** using **LM337T** and a **2.2 kΩ** potentiometer (`RV2`).

* **Fixed logic rail:** Regulated **+5.0 V** output using **7805** for microcontrollers and TTL/CMOS circuits.

* **Protection:** **1 A** primary input fuse and **1N4007** reverse-bias protection diodes (`D2`, `D3`, `D4`) across every regulator.

* **Low ripple:** **4700 µF** bulk filter capacitors paired with **100 nF** high-frequency bypass and **10 µF** `ADJ` noise-suppression capacitors.

* Purely analog linear design with no microcontroller or switching noise.

**🇹🇷 TR:**

* **Pozitif ayarlı hat:** **LM317T** ve **5 kΩ** potansiyometre (`RV1`) ile **+1.25 V – +22 V** arası ayarlanabilir çıkış.

* **Negatif ayarlı hat:** **LM337T** ve **2.2 kΩ** potansiyometre (`RV2`) ile **−1.25 V – −22 V** arası ayarlanabilir çıkış.

* **Sabit lojik hat:** Mikrodenetleyici ve TTL/CMOS devreleri için **7805** ile regüle edilmiş **+5.0 V** çıkış.

* **Koruma:** Girişte **1 A** sigorta ve her regülatör entegresinde **1N4007** ters deşarj koruma diyotları (`D2`, `D3`, `D4`).

* **Düşük dalgalanma (ripple):** **4700 µF** ana filtre kondansatörleri, **100 nF** yüksek frekans bypass ve **10 µF** `ADJ` gürültü bastırma kondansatörleri.

* Mikrodenetleyici veya anahtarlamalı gürültü içermeyen tamamen analog doğrusal tasarım.

## 2. Components / Kullanılan Elemanlar

| Part / Parça | Qty / Adet | Reference / Referans | Purpose / Görevi | 
| ----- | ----- | ----- | ----- | 
| `VSINE` (311 V peak, 50 Hz) | 1 | V1 | Mains AC input (220 V RMS) / Şebeke AC girişi | 
| `FUSE` (1 A) | 1 | FUSE | Primary overcurrent protection / Giriş aşırı akım sigortası | 
| `TRAN-2P3S` (18V-0-18V) | 1 | TR1 | Center-tapped step-down transformer / Orta uçlu düşürücü trafo | 
| `BRIDGE` | 1 | BR1 | Full-wave bridge rectifier / Tam dalga köprü doğrultucu | 
| `LM317T` | 1 | U1 | Positive adjustable regulator / Pozitif ayarlı voltaj regülatörü | 
| `LM337T` | 1 | U2 | Negative adjustable regulator / Negatif ayarlı voltaj regülatörü | 
| `7805` | 1 | U3 | Fixed +5 V regulator / Sabit +5 V voltaj regülatörü | 
| `1N4007` | 3 | D2, D3, D4 | Reverse-discharge protection diodes / Ters deşarj koruma diyotları | 
| `4700 µF` Electrolytic | 2 | C1, C2 | Main DC bulk filter capacitors / Ana DC doğrultucu filtre kondansatörleri | 
| `100 µF` Electrolytic | 2 | C6, C8 | Output stability capacitors / Çıkış kararlılık kondansatörleri | 
| `10 µF` Electrolytic | 2 | C7, C12 | `ADJ` pin ripple-rejection capacitors / `ADJ` bacağı gürültü filtresi | 
| `330 nF` Ceramic | 1 | C10 | `7805` input stability capacitor / `7805` giriş kararlılık kondansatörü | 
| `100 nF` Ceramic | 5 | C3, C4, C5, C9, C11 | High-frequency decoupling / Yüksek frekans bypass kondansatörleri | 
| `240 Ω`, `120 Ω` Resistors | 2 | R2, R4 | Voltage reference feedback / Referans geri besleme dirençleri | 
| `POT-HG` (`5 kΩ`, `2.2 kΩ`) | 2 | RV1, RV2 | Output voltage adjustment / Çıkış voltajı ayar potansiyometreleri | 
| `2.2 kΩ`, `330 Ω` Resistors | 3 | R1, R6, R3 | LED current-limiting resistors / LED akım sınırlama dirençleri | 
| `LED-PURPLE` | 3 | D1, D5, D6 | Output rail status indicators / Çıkış hattı durum göstergeleri | 
| `DC VOLTMETER` | 3 | \- | Real-time output voltage readouts / Anlık çıkış gerilimi ölçümü | 

## 3. How It Works / Çalışma Prensibi

**🇬🇧 EN:** The circuit consists of four main stages: transformation and rectification, positive regulation, negative regulation, and fixed logic regulation.

**🇹🇷 TR:** Devre dört ana katmandan oluşur: dönüştürme ve doğrultma, pozitif regülasyon, negatif regülasyon ve sabit lojik regülasyon.

### 1. Transformation, Rectification & Filtering / Dönüştürme, Doğrultma ve Filtre (`TR1`, `BR1`)

**🇬🇧 EN:** The 220 V RMS (311 V peak, 50 Hz) AC input passes through a 1 A fuse into the center-tapped **TRAN-2P3S** transformer (`TR1`), which steps the voltage down to **18 V–0–18 V AC**. The center tap is tied directly to `GND` (0 V). The bridge rectifier (`BR1`) and `4700 µF` + `100 nF` filter pairs produce two unregulated DC rails of roughly **+24 V** (`C1`, `C3`) and **−24 V** (`C2`, `C4`).

**🇹🇷 TR:** 220 V RMS (311 V tepe, 50 Hz) AC şebeke girişi, 1 A sigortadan geçerek orta uçlu **TRAN-2P3S** transformatörüne (`TR1`) girer ve **18 V–0–18 V AC** seviyesine düşürülür. Orta uç doğrudan `GND` (0 V) referansına bağlıdır. Köprü doğrultucu (`BR1`) ve `4700 µF` + `100 nF` filtre çiftleri yaklaşık **+24 V** (`C1`, `C3`) ve **−24 V** (`C2`, `C4`) ham DC hatlarını üretir.

### 2. Positive & Negative Adjustable Rails / Pozitif ve Negatif Ayarlı Hatlar (`U1`, `U2`)

**🇬🇧 EN:** **LM317T (`U1`)** regulates the positive rail and **LM337T (`U2`)** regulates the negative rail. Each IC maintains a constant `1.25 V` reference between its `VO` and `ADJ` pins. Turning `RV1` (`5 kΩ`) or `RV2` (`2.2 kΩ`) sets the output voltage according to:

$$
V_{out} = \pm 1.25\,\text{V} \times \left(1 + \frac{R_{pot}}{R_{ref}}\right)
$$

Diodes `D2` and `D3` safely discharge the output capacitors if the input supply is shorted or turned off.

**🇹🇷 TR:** **LM317T (`U1`)** pozitif hattı, **LM337T (`U2`)** ise negatif hattı regüle eder. Her iki entegre de `VO` ve `ADJ` bacakları arasında sabit `1.25 V` referans gerilimi tutar. `RV1` (`5 kΩ`) veya `RV2` (`2.2 kΩ`) potansiyometreleri çevrilerek çıkış gerilimi yukarıdaki formüle göre ayarlanır. `D2` ve `D3` diyotları, giriş enerjisi kesildiğinde veya kısa devre olduğunda çıkış kondansatörlerinin entegreye zarar vermeden boşalmasını sağlar.

### 3. Fixed +5 V Logic Rail / Sabit +5 V Lojik Hattı (`U3`)

**🇬🇧 EN:** The **7805 (`U3`)** taps the unregulated positive rail (`+V_RAW`) through `C10` (`330 nF`) and delivers a steady **+5.0 V** output decoupled by `C11` (`100 nF`), protected by `D4` (`1N4007`).

**🇹🇷 TR:** **7805 (`U3`)** entegresi, ham pozitif hattan (`+V_RAW`) `C10` (`330 nF`) üzerinden beslenir; `C11` (`100 nF`) ile filtrelenmiş ve `D4` (`1N4007`) ile korunmuş kararlı bir **+5.0 V** çıkış sağlar.

## 4. Example Test Cases / Örnek Test Değerleri

| Potentiometer / Potansiyometre | Setting / Konum | `R_pot` | Expected / Beklenen | Measured in Proteus / Simülasyon | 
| ----- | ----- | ----- | ----- | ----- | 
| `RV1` (`5 kΩ`, `R2 = 240 Ω`) | 0% | 0 Ω | +1.25 V | +1.25 V | 
| `RV1` (`5 kΩ`, `R2 = 240 Ω`) | **50%** | **2.5 kΩ** | **+14.3 V** | **+14.4 V** | 
| `RV1` (`5 kΩ`, `R2 = 240 Ω`) | 100% | 5.0 kΩ | +22.0 V (max) | +22.0 V | 
| `U3` (`7805`) | Fixed / Sabit | \- | +5.00 V | **+5.01 V** | 
| `RV2` (`2.2 kΩ`, `R4 = 120 Ω`) | 0% | 0 Ω | −1.25 V | −1.25 V | 
| `RV2` (`2.2 kΩ`, `R4 = 120 Ω`) | **50%** | **1.1 kΩ** | **−12.7 V** | **−12.6 V** | 
| `RV2` (`2.2 kΩ`, `R4 = 120 Ω`) | 100% | 2.2 kΩ | −22.0 V (max) | −22.0 V | 

## 5. Files / Dosyalar

```
.
├── readme.md
├── LICENSE
├── Triple-Output-Linear-Power-Supply.SVG
├── Triple-Output-Linear-Power-Supply.pdsprj
└── Triple-Output-Linear-Power-Supply.PDF

```

* **🇬🇧 EN:**

  * `readme.md` : Project documentation.

  * `LICENSE` : MIT License.

  * `Triple-Output-Linear-Power-Supply.SVG` : Simulation preview (`+14.4 V`, `+5.01 V`, `−12.6 V`).

  * `Triple-Output-Linear-Power-Supply.pdsprj` : Proteus 8 project file.

  * `Triple-Output-Linear-Power-Supply.PDF` : Full schematic (vector PDF).

* **🇹🇷 TR:**

  * `readme.md` : Proje dokümantasyonu.

  * `LICENSE` : MIT Lisansı.

  * `Triple-Output-Linear-Power-Supply.SVG` : Simülasyon önizlemesi (`+14.4 V`, `+5.01 V`, `−12.6 V`).

  * `Triple-Output-Linear-Power-Supply.pdsprj` : Proteus 8 proje dosyası.

  * `Triple-Output-Linear-Power-Supply.PDF` : Devre şemasının tamamı (vektör PDF).

## 6. How To Run / Nasıl Çalıştırılır

**🇬🇧 EN:**

1. Open `Triple-Output-Linear-Power-Supply.pdsprj` in **Proteus 8**.

2. Press the **Play** button at the bottom left to start the simulation.

3. Click the **+** and **−** arrows on `RV1` and `RV2` to vary the positive and negative output voltages.

4. Observe the live readings on the three `DC VOLTMETER` displays and the status LEDs.

**🇹🇷 TR:**

1. `Triple-Output-Linear-Power-Supply.pdsprj` dosyasını **Proteus 8** ile açın.

2. Sol alttaki **Play** düğmesine basarak simülasyonu başlatın.

3. `RV1` ve `RV2` potansiyometrelerinin üzerindeki **+** ve **−** oklarına tıklayarak pozitif ve negatif çıkış voltajlarını değiştirin.

4. Üç `DC VOLTMETER` ekranındaki anlık değerleri ve durum LED'lerini gözlemleyin.

## 7. Notes / Notlar

**🇬🇧 EN:**

* **Transformer settings (`TR1`):** For `18 V–0–18 V RMS` from `220 V RMS` (`311 V` peak), `Primary Inductance` is `1 H` and `Total Secondary Inductance` is `26.8 mH` (`Coupling Factor = 1.0`).

* **Pinout difference:** `LM317T` (`3: VI, 2: VO, 1: ADJ`) and `LM337T` (`2: VI, 3: VO, 1: ADJ`) have swapped input/output pins, and negative-rail polarized capacitors (`C2`, `C7`, `C8`) have their positive terminals tied to `GND`.

* **Thermal note for real hardware:** In a physical build, mount heatsinks on `U1`, `U2`, and especially `U3` (`7805`) due to the voltage drop from `+24 V` down to `+5 V`.

**🇹🇷 TR:**

* **Trafo ayarları (`TR1`):** `220 V RMS` (`311 V` tepe) girişten `18 V–0–18 V RMS` almak için `Primary Inductance = 1 H`, `Total Secondary Inductance = 26.8 mH` (`Coupling Factor = 1.0`) ayarlanmıştır.

* **Bacak farkı:** `LM317T` (`3: VI, 2: VO, 1: ADJ`) ile `LM337T` (`2: VI, 3: VO, 1: ADJ`) giriş/çıkış bacakları terstir; negatif hattaki kutuplu kondansatörlerin (`C2`, `C7`, `C8`) `+` uçları `GND`'ye bağlıdır.

* **Gerçek donanım notu:** Devre gerçek ortamda kurulacaksa `U1`, `U2` ve özellikle `+24 V`'tan `+5 V`'a düşüş yapan `U3` (`7805`) üzerine soğutucu (heatsink) takılmalıdır.

## 8. License / Lisans

**🇬🇧 EN:** This project is licensed under the [MIT License](https://www.google.com/search?q=https%3A%2F%2Fwww.google.com%2Fsearch%3Fq%3DLICENSE).

**🇹🇷 TR:** Bu proje [MIT Lisansı](https://www.google.com/search?q=https%3A%2F%2Fwww.google.com%2Fsearch%3Fq%3DLICENSE) ile lisanslanmıştır.
