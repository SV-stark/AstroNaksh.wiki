# 💪 Shadbala (Six Strengths)

Shadbala is the comprehensive system for calculating planetary strength in Vedic astrology. AstroNaksh computes all six sources of strength for each planet.

---

## 📖 What is Shadbala?

Shadbala ("six strengths") is the traditional formula for determining how powerful each planet is in a chart:

| Component | Name | Measures |
|-----------|------|----------|
| 1 | Sthana Bala | Positional Strength |
| 2 | Dig Bala | Directional Strength |
| 3 | Kala Bala | Temporal Strength |
| 4 | Cheshta Bala | Motional Strength |
| 5 | Naisargika Bala | Natural Strength |
| 6 | Drik Bala | Aspectual Strength |

**Total Shadbala = Sum of all six components**

---

## 🎯 The Six Strengths Explained

### 1. Sthana Bala (Positional Strength)

Strength from the planet's position in signs and houses:

| Sub-component | Based On |
|---------------|----------|
| **Uccha Bala** | Distance from exaltation point |
| **Sapta Vargaja Bala** | Position in 7 divisional charts |
| **Oja-Yugma Bala** | Odd/even sign and navamsa |
| **Kendradi Bala** | Angular, succedent, or cadent house |
| **Drekkana Bala** | Position in Drekkana chart |

**Exaltation Points:**

| Planet | Exaltation Sign | Exact Degree |
|--------|-----------------|--------------|
| Sun | Aries | 10° |
| Moon | Taurus | 3° |
| Mars | Capricorn | 28° |
| Mercury | Virgo | 15° |
| Jupiter | Cancer | 5° |
| Venus | Pisces | 27° |
| Saturn | Libra | 20° |

### 2. Dig Bala (Directional Strength)

Strength from the house position:

| Planet | Strongest House | Direction |
|--------|-----------------|-----------|
| Sun | 10th House | South |
| Moon | 4th House | North |
| Mars | 10th House | South |
| Mercury | 1st House | East |
| Jupiter | 1st House | East |
| Venus | 4th House | North |
| Saturn | 7th House | West |

### 3. Kala Bala (Temporal Strength)

Strength from time factors:

| Sub-component | Description |
|---------------|-------------|
| **Nathonnatha Bala** | Day/Night birth (diurnal/nocturnal) |
| **Paksha Bala** | Lunar phase (waxing/waning) |
| **Tribhaga Bala** | Time of day/night |
| **Varsha-Masa-Dina-Hora Bala** | Year, month, day, hour lords |
| **Ayana Bala** | Northern/Southern course of Sun |
| **Yuddha Bala** | Planetary war results |

### 4. Cheshta Bala (Motional Strength)

Strength from planetary motion:

| Motion | Strength |
|--------|----------|
| Direct (Fast) | Highest |
| Direct (Normal) | Good |
| Direct (Slow) | Moderate |
| Stationary | Variable |
| Retrograde | Reduced |

> **Note:** Sun and Moon don't retrograde, so they use different calculations.

### 5. Naisargika Bala (Natural Strength)

Inherent strength of each planet (constant):

| Planet | Rupas | Relative Strength |
|--------|-------|-------------------|
| Sun | 60 | Highest |
| Moon | 51.43 | Very High |
| Venus | 42.85 | High |
| Jupiter | 34.28 | Good |
| Mercury | 25.71 | Moderate |
| Mars | 17.14 | Low |
| Saturn | 8.57 | Lowest |

### 6. Drik Bala (Aspectual Strength)

Strength from aspects received:

- **Benefic aspects** add strength
- **Malefic aspects** reduce strength
- Calculated from actual aspect degrees

---

## 📊 Shadbala Screen in AstroNaksh

### Accessing Shadbala
1. Open any birth chart
2. Navigate to **Strength → Shadbala**
3. View detailed breakdown for each planet

### Display Features

#### Summary Table
```
┌────────────────────────────────────────────┐
│ Planet  │ Shadbala │ Required │ Ratio     │
├─────────┼──────────┼──────────┼───────────┤
│ Sun     │ 420.5    │ 390.0    │ 1.08 ✓    │
│ Moon    │ 355.2    │ 360.0    │ 0.99 ✗    │
│ Mars    │ 312.8    │ 300.0    │ 1.04 ✓    │
│ Mercury │ 428.3    │ 420.0    │ 1.02 ✓    │
│ Jupiter │ 398.6    │ 390.0    │ 1.02 ✓    │
│ Venus   │ 342.1    │ 330.0    │ 1.04 ✓    │
│ Saturn  │ 318.4    │ 300.0    │ 1.06 ✓    │
└────────────────────────────────────────────┘
```

#### Detailed Breakdown
Click any planet to see all six components individually:

| Component | Value | Max Possible |
|-----------|-------|--------------|
| Sthana Bala | 152.4 | 200.0 |
| Dig Bala | 45.2 | 60.0 |
| Kala Bala | 98.7 | 160.0 |
| Cheshta Bala | 38.5 | 60.0 |
| Naisargika Bala | 60.0 | 60.0 |
| Drik Bala | 25.7 | 50.0 |
| **Total** | **420.5** | **590.0** |

#### Visual Strength Meters
Bar charts showing relative strength of each planet.

---

## 📏 Minimum Required Strength

Each planet has a minimum threshold (in Rupas):

| Planet | Minimum Required |
|--------|------------------|
| Sun | 390 |
| Moon | 360 |
| Mars | 300 |
| Mercury | 420 |
| Jupiter | 390 |
| Venus | 330 |
| Saturn | 300 |

**Interpretation:**
- **Ratio > 1.0** = Planet meets requirements ✓
- **Ratio < 1.0** = Planet is weak ✗
- Higher ratio = Stronger planet

---

## 🎯 Using Shadbala in Interpretation

### Strong Planet Characteristics
- Gives good results during its dasha
- Aspects and conjunctions are beneficial
- Houses it rules prosper

### Weak Planet Characteristics
- Struggles to deliver promised results
- May need remedial measures
- Dasha periods may bring challenges

### Comparative Analysis
Compare planets to understand:
- Which dasha periods will be most favorable
- Remedial priorities (strengthen weakest planets)
- Career/relationship indicators

---

## ⚙️ Settings

Configure in Settings:

| Setting | Options |
|---------|---------|
| **Show Details** | Summary / Full breakdown |
| **Strength Format** | Rupas / Percentage |
| **Highlight Weak** | Show weak planets distinctly |

---

## 🔗 Related Topics

| Feature | Description |
|---------|-------------|
| [[Bhava Bala|Bhava-Bala]] | House strength calculations |
| [[Ashtakavarga|Ashtakavarga]] | Another strength system |
| [[Dasha Systems|Dasha-Systems]] | Timing with strength context |
