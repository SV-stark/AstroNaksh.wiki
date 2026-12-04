# ⏰ Dasha Systems

Dasha systems are the predictive timing techniques of Vedic astrology. AstroNaksh implements three major dasha systems for comprehensive timing analysis.

---

## 📖 What are Dashas?

Dashas are planetary period systems that reveal when different karmic patterns activate:

- **When** events are likely to occur
- **Which** planet's themes dominate a period
- **How long** influences last

---

## 🌟 Vimshottari Dasha (120-Year Cycle)

The most widely used dasha system in Vedic astrology.

### Total Cycle: 120 Years

| Planet | Period | Years |
|--------|--------|-------|
| ☉ Sun (Surya) | Swami | 6 years |
| ☽ Moon (Chandra) | Chandra | 10 years |
| ♂ Mars (Mangal) | Mangal | 7 years |
| ☊ Rahu | Rahu | 18 years |
| ♃ Jupiter (Guru) | Guru | 16 years |
| ♄ Saturn (Shani) | Shani | 19 years |
| ☿ Mercury (Budha) | Budha | 17 years |
| ☋ Ketu | Ketu | 7 years |
| ♀ Venus (Shukra) | Shukra | 20 years |

### Hierarchy of Periods

```
Mahadasha (Main Period)
    └── Antardasha (Sub-Period)
            └── Pratyantardasha (Sub-Sub-Period)
                    └── Sookshma (Micro-Period)
                            └── Prana (Subtle Period)
```

### Calculation Method
Based on the **Moon's nakshatra** at birth:
1. Find Moon's nakshatra
2. Each nakshatra has a ruling planet
3. That planet's dasha is running at birth
4. Calculate elapsed portion based on Moon's position in nakshatra

---

## 🌙 Yogini Dasha (36-Year Cycle)

A faster-cycling system particularly useful for event timing.

### The 8 Yoginis

| Yogini | Planet | Period |
|--------|--------|--------|
| Mangala | Moon | 1 year |
| Pingala | Sun | 2 years |
| Dhanya | Jupiter | 3 years |
| Bhramari | Mars | 4 years |
| Bhadrika | Mercury | 5 years |
| Ulka | Saturn | 6 years |
| Siddha | Venus | 7 years |
| Sankata | Rahu | 8 years |

### Total Cycle: 36 Years
Repeats multiple times in a lifetime, making it excellent for:
- Short-term predictions
- Event verification
- Confirmation of Vimshottari results

### When to Use Yogini Dasha
- Cross-verify Vimshottari predictions
- When Vimshottari timing seems off
- For more frequent life events

---

## 🏠 Chara Dasha (Sign-Based)

Jaimini's Chara Dasha uses signs (rashis) instead of planets.

### How It Works
1. Based on the **Ascendant** (not Moon)
2. Signs run as periods, not planets
3. Each sign runs for a calculated duration
4. Duration based on the position of the 7th lord from that sign

### Period Order
- Starts from Ascendant
- Follows either clockwise or anti-clockwise order
- Based on odd/even sign rules

### Calculating Duration
The years are determined by the position of:
- The 7th lord from the sign being analyzed
- Modified by Jaimini karakas
- Maximum 12 years per sign

### When to Use Chara Dasha
- Career predictions
- Major life events
- When Parashari methods need verification

---

## 📊 Dasha Tab in AstroNaksh

The Dasha tab displays:

### Current Running Periods
```
┌─────────────────────────────────────┐
│ Current Dasha: Saturn Mahadasha     │
│ Current Antardasha: Mercury         │
│ Current Pratyantardasha: Venus      │
│                                     │
│ Saturn Mahadasha: 2018 - 2037       │
│ Mercury Antardasha: 2024 - 2027     │
│ Venus Pratyantardasha: Jan-Apr 2026 │
└─────────────────────────────────────┘
```

### Expandable Timeline
- Click any Mahadasha to see its Antardashas
- Click any Antardasha to see Pratyantardashas
- Date ranges show start and end

### Visual Timeline
- Color-coded by planet
- Progress bar showing current position
- Past, present, and future periods

---

## 🔮 Interpreting Dasha Results

### What Each Planet's Dasha Brings

| Planet | During its Dasha |
|--------|------------------|
| **Sun** | Authority, government, father, health |
| **Moon** | Mind, emotions, mother, travel, public |
| **Mars** | Energy, siblings, property, conflicts |
| **Mercury** | Business, intellect, communication, friends |
| **Jupiter** | Children, wisdom, wealth, spirituality |
| **Venus** | Marriage, comforts, arts, vehicles |
| **Saturn** | Discipline, delays, karma, hard work |
| **Rahu** | Foreign, unconventional, sudden events |
| **Ketu** | Spirituality, losses, intuition, detachment |

### Combined Effects
The Antardasha planet modifies the Mahadasha:
- **Jupiter Mahadasha / Venus Antardasha** = Wealth, marriage, happiness
- **Saturn Mahadasha / Mars Antardasha** = Conflicts, accidents, challenges
- **Moon Mahadasha / Mercury Antardasha** = Mental activities, travel, commerce

---

---

## 🧭 Additional Dasha Systems Supported

In addition to Vimshottari, Yogini, and Chara Dashas, AstroNaksh computes:

### Narayana Dasha
- Sign-based Jaimini Phalita Dasha starting from the stronger of Lagna or 7th house.
- Progresses zodiacally or reverse-zodiacally based on odd/even sign rules.

### Ashtottari Dasha (108-Year Cycle)
- 8-planet cycle (excluding Ketu) used in specific Rahu/Lagna conditions.

### Kalachakra Dasha
- Nakshatra-pada based Dasha system mapping Savya and Apasavya progression across signs.

---

## ⚙️ Dasha Settings

Customize dasha display in Settings:

| Setting | Options |
|---------|---------|
| **Default System** | Vimshottari / Yogini / Chara / Narayana / Ashtottari / Kalachakra |
| **Show Levels** | Up to Pratyantardasha / Sookshma / Prana |
| **Highlight Current** | Show current periods prominently |
| **Past Periods** | Show/hide completed periods |

---

## 🔗 Related Topics

| Feature | Description |
|---------|-------------|
| [[Transit Analysis|Transit-Analysis]] | Current planetary positions vs natal |
| [[KP System|KP-System]] | Sub-lord timing method |
| [[Varshaphal|Varshaphal]] | Annual predictions |
