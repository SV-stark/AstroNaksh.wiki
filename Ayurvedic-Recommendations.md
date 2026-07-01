# 🌿 Ayurvedic Recommendations

AstroNaksh integrates Vedic Astrology (Jyotish) with its sister science, **Ayurveda**, to analyze physical and energetic constitutions (Prakriti) and generate personalized wellness recommendations.

---

## 📖 What is Prakriti Analysis?

In Ayurveda, every individual possesses a unique energetic constitution called **Prakriti**, which is composed of three biological energies or **Doshas**:
1. **Vata** (Air & Ether): Governs movement, respiration, and nervous system activity.
2. **Pitta** (Fire & Water): Governs digestion, metabolism, energy production, and intellect.
3. **Kapha** (Earth & Water): Governs structure, fluid balance, growth, stability, and calm.

Vedic astrology maps planetary placements and zodiac sign elements at the moment of birth to calculate an individual's primary Prakriti balance.

---

## 🌟 How the Analysis Works

AstroNaksh uses the [AyurvedaService](file:///E:/astronaksh/lib/logic/ayurveda_service.dart) to compute Vata, Pitta, and Kapha scores by weighting astrological configurations:

### 1. Ascendant (Lagna) Sign (Weight: 4.0)
The physical frame and primary constitution are heavily influenced by the element of the Ascendant sign:
* **Fire Signs** (Aries, Leo, Sagittarius) $\rightarrow$ Pitta
* **Air Signs** (Gemini, Libra, Aquarius) $\rightarrow$ Vata
* **Earth Signs** (Taurus, Virgo, Capricorn) $\rightarrow$ Kapha (Virgo and Capricorn also have partial Vata properties)
* **Water Signs** (Cancer, Scorpio, Pisces) $\rightarrow$ Kapha

### 2. Moon Sign (Weight: 3.0)
Influences the mind, bodily fluids, and Kapha constitution.

### 3. Sun Sign (Weight: 3.0)
Influences digestion (Agni), vitality, and Pitta constitution.

### 4. Other Planets (Weight: 1.0 each)
All planetary coordinates are evaluated based on sign element and the planet's natural Ayurvedic property:
* **Saturn / Rahu**: Vata
* **Mars / Ketu**: Pitta
* **Jupiter / Moon**: Kapha
* **Venus**: Kapha (with partial Vata properties)
* **Mercury**: Tridoshic (Vata dominant)

---

## 📊 Constitutions & Profiles

Depending on the distribution percentages, the system classifies the Prakriti into:
* **Single Dominant**: Vata, Pitta, or Kapha.
* **Dual-Dosha**: Vata-Pitta, Pitta-Kapha, or Kapha-Vata.
* **Tridoshic (Sama)**: A rare, near-equal balance of all three energies.

---

## 🍎 Recommendations Provided

Based on the calculated dominant constitution, the app generates structured guidelines:
* 🥗 **Dietary Guidelines**: Specific tastes (sweet, sour, salty, bitter, pungent, astringent) and foods to favor.
* 🚫 **Foods to Avoid**: Items and ingredients that aggravate the dominant dosha.
* 🧘 **Lifestyle & Daily Routine**: Ideal habits, exercise intensity, morning routines, and self-massage (Abhyanga) oils.
* 🍵 **Herbs & Remedies**: Traditional Ayurvedic herbs (such as Ashwagandha, Amalaki, Shatavari, and Trikatu) to support balance.

---

## 🔗 Related Topics

| Feature | Description |
|---------|-------------|
| [[Birth Chart|Birth-Chart]] | Main planetary placement values used in calculation. |
| [[Shadbala|Shadbala]] | Detailed planetary strengths indicating vital force. |
| [[Daily Predictions|Daily-Predictions]] | Personalized transits affecting daily energy. |
