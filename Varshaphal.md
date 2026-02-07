# 🎂 Varshaphal (Annual Predictions)

Varshaphal (Tajaka) is the annual horoscope system that provides detailed predictions for each year of life. AstroNaksh generates comprehensive annual charts.

---

## 📖 What is Varshaphal?

Varshaphal ("fruit of the year") is cast for the exact moment when the Sun returns to its natal position each year:

- **Solar Return Chart** – New chart for each birthday
- **Muntha** – Progressed ascendant for the year
- **Sahams** – Arabic parts for specific predictions
- **Tajaka Yogas** – Annual planetary combinations

---

## 🌟 Varshaphal Chart Components

### 1. The Annual Chart (Varsha Kundali)

A complete birth chart generated for:
- The exact moment of Sun's return
- Current location (not birth location)
- Used as main reference for the year

### 2. Muntha (Progressed Lagna)

The Muntha progresses one sign per year:

| Age | Muntha Position |
|-----|-----------------|
| Birth | 1st House |
| 1 year | 2nd House |
| 2 years | 3rd House |
| ... | ... |
| 12 years | 1st House (cycle repeats) |

**Interpretation:**
- Muntha in benefic houses (1, 4, 5, 9, 10, 11) = favorable year
- Muntha in malefic houses (6, 8, 12) = challenges
- Planets aspecting Muntha modify results

### 3. Year Lord (Varshesh)

The Year Lord is the ruling planet for the year, determined by its strength and aspects to the Lagna. It is chosen from five candidates (Panchadhikaris):
1. **Muntha Lord**: Ruler of the sign where Muntha is located.
2. **Birth Lagna Lord**: Ruler of the Natal Ascendant.
3. **Varsha Lagna Lord**: Ruler of the Annual Ascendant.
4. **Tri-Rashi Lord**: Ruler based on day/night birth and lagna element.
5. **Din/Ratri Lord**: Sun (Day) or Moon (Night).

The candidate with the highest **Panchavargiya Bala** that also aspects the Varsha Lagna is typically chosen as the Varshesh.

---

## 📊 Strength Calculations (Panchavargiya Bala)

AstroNaksh implements rigorous Tajik Shastra rules for calculating planetary strength:

### 1. Kshetra Bala (Residential)
Based on the planet's relationship with its sign lord using **Panchadha Maitri** (5-Fold Friendship):
- **Own Sign**: 30 units
- **Great Friend**: 22.5 units
- **Friend**: 15 units
- **Neutral**: 7.5 units
- **Enemy**: 3.75 units
- **Great Enemy**: 1.875 units

### 2. Uchcha Bala (Exaltation)
Calculated based on the distance from the planet's exaltation point. A planet at its exact exaltation point gets 20 units.

### 3. Hadda Bala (Egyptian Terms)
Uses the traditional **Egyptian Terms** table. Strength is determined by the relationship (Panchadha Maitri) between the planet and the Term Lord (Hadda Lord) of its position.
- **Own Term**: 15 units
- **Great Friend**: 11.25 units
- **Friend**: 7.5 units
- ... scaled down to 0.937 units for Great Enemy.

### 4. Drekkana Bala (D3)
Calculated based on the planet's placement in the **D3 Divisional Chart**. Strength is determined by the relationship with the Drekkana sign lord.

### 5. Navamas Bala (D9)
Calculated based on the planet's placement in the **D9 (Navamsa) Chart**. Strength is determined by the relationship with the Navamsa sign lord.

---

## 🤝 Panchadha Maitri Logic
AstroNaksh uses the combined relationship logic:
1. **Naisargika (Natural)**: Permanent friendship/enmity.
2. **Tatkalika (Temporal)**: Planets in 2, 3, 4, 10, 11, 12 houses from each other are temporary friends.
3. **Panchadha (5-Fold)**: The sum of Natural and Temporal scores determines the final relationship level.

---

## 📊 Varshaphal Screen in AstroNaksh

### Accessing Varshaphal
1. Open any birth chart
2. Navigate to **Predictions → Varshaphal**
3. Select the year you want to analyze

### Display Features

#### Annual Summary
```
┌──────────────────────────────────────┐
│  Varshaphal for Year 35              │
│  Solar Return: Aug 15, 2025          │
│                                      │
│  Year Lord: Jupiter                  │
│  Muntha: 5th House (Creativity)      │
│  Overall: Favorable Year             │
└──────────────────────────────────────┘
```

#### The Annual Chart
Full horoscope for the solar return moment.

#### Key Indicators
- Muntha position and aspects
- Year Lord strength
- Tri-pataki Chakra results
- Sahams (Arabic Parts)

---

## ⭐ Tajaka Yogas

Special planetary combinations in annual charts:

### Favorable Yogas

| Yoga | Formation | Result |
|------|-----------|--------|
| **Ishrafa** | Fast planet applying to slow planet | Success in endeavors |
| **Ithasala** | Mutual application between planets | Completion of work |
| **Nakta** | Moon transfers light between planets | Help from intermediaries |
| **Yamaya** | Slow planet applies to fast | Delayed but certain success |
| **Kamboola** | Moon in kendra from two planets in aspect | Strong positive results |

### Challenging Yogas

| Yoga | Formation | Result |
|------|-----------|--------|
| **Manaau** | Separation without completion | Efforts fail |
| **Radda** | Benefic retrograde, malefic blocks | Obstruction |
| **Khallasara** | No aspects between relevant planets | Matters don't materialize |

---

## 🎯 Sahams (Arabic Parts)

Sahams are sensitive points calculated for specific life areas. AstroNaksh calculates 7 major Sahams:

| Saham | Formula (Day) | Formula (Night) | Indicates |
|-------|--------------|----------------|-----------|
| **Punya (Fortune)** | Asc + Moon - Sun | Asc + Sun - Moon | General luck & wealth |
| **Vidya (Education)** | Asc + Sun - Jup | Asc + Jup - Sun | Learning & Intellect |
| **Yasha (Fame)** | Asc + Jup - Sun | Asc + Sun - Jup | Reputation |
| **Raja (Authority)** | Asc + Sat - Sun | Asc + Sun - Sat | Power & Status |
| **Putra (Children)** | Asc + Jup - Moon | Asc + Moon - Jup | Progeny |
| **Mitra (Friends)** | Asc + Mer - Moon | Asc + Moon - Mer | Alliances |
| **Karma (Career)** | Asc + Mars - Sun | Asc + Sun - Mars | Profession |

### Interpreting Sahams
- **House Placement**: The bhava where the Saham falls indicates the area of life affected.
- **Aspects**: Benefic or malefic aspects to the Saham point modify the results.
- **Lord Strength**: The strength of the planet ruling the Saham's sign determines the fruition level.

---

## 📅 Tri-Pataki Chakra

Divides the year into three parts:

| Period | Duration | Focus |
|--------|----------|-------|
| **First Pataki** | 4 months | Based on Sun's position |
| **Second Pataki** | 4 months | Based on Moon's position |
| **Third Pataki** | 4 months | Based on Year Lord |

Each period has its own ruling planet and themes.

---

## 🔮 Monthly Predictions (Maasa Pravesh)

For more detailed timing:

### Mudda Dasha
Annual version of Vimshottari Dasha:
- Compressed 120-year cycle into 1 year
- Each Mahadasha lasts days, not years
- Precise monthly/weekly timing

### Monthly Charts
Solar return for each lunar month provides sub-yearly details.

---

## ⚙️ Varshaphal Settings

Configure in Settings:

| Setting | Options |
|---------|---------|
| **Year Calculation** | From birthday / Jan 1 |
| **Show Sahams** | All / Major only |
| **Include Mudda Dasha** | On/Off |
| **Yoga Display** | Detailed / Summary |

---

## 📈 Year-by-Year Analysis

### Compare Multiple Years
1. Generate Varshaphal for several years
2. Compare Muntha progression
3. Track Year Lord patterns
4. Identify favorable years for major decisions

### Long-term Patterns
- Every 12 years: Muntha returns to same house
- Jupiter return every 12 years
- Saturn return every 29.5 years

---

## 🔗 Related Topics

| Feature | Description |
|---------|-------------|
| [[Transit Analysis|Transit-Analysis]] | Current planetary influences |
| [[Dasha Systems|Dasha-Systems]] | Long-term timing |
| [[Daily Predictions|Daily-Predictions]] | Day-by-day analysis |
