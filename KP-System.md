# 🎯 KP System (Krishnamurti Paddhati)

The Krishnamurti Paddhati (KP) System is a scientific refinement of Vedic astrology developed by Prof. K.S. Krishnamurti. AstroNaksh provides complete KP System implementation.

---

## 📖 What is KP System?

KP System brings precision to Vedic astrology through:

- **249 Sub-divisions** – Each nakshatra divided into 9 sub-parts
- **Sub-Lord Theory** – The actual result-giver in any matter
- **Significator System** – ABCD levels for analyzing house ruling
- **Ruling Planets** – Real-time planetary influences

---

## 🔢 The 249 Sub-Divisions

In KP, the zodiac is divided into:

| Division | Count | Degrees Each |
|----------|-------|--------------|
| Signs | 12 | 30° |
| Nakshatras | 27 | 13°20' |
| **Sub-divisions** | **249** | Variable |

Each sub-division is ruled by a sequence of planets following Vimshottari Dasha proportions.

---

## 👑 Sub-Lord Theory

The **Sub-Lord** is the most important factor in KP System:

```
Sign Lord → Star Lord → SUB-LORD → Sub-Sub-Lord
         ↓            ↓           ↓
      Gross        Medium      Precise
```

### Finding Results

| Layer | Role | Example |
|-------|------|---------|
| **Star Lord** | Indicates the source of results | Where the energy comes from |
| **Sub-Lord** | Determines if results manifest | The actual decider |
| **Sub-Sub-Lord** | Fine-tuning the timing | Precision timing |

> 💡 **Key Principle**: The Sub-Lord of a cusp determines whether that house's significations will materialize.

---

## 📊 KP Tab in AstroNaksh

When you open the **KP Tab** in a chart, you'll see:

### 1. Cusp Sub-Lords Table

| Cusp | Sign | Star Lord | Sub-Lord |
|------|------|-----------|----------|
| I (Asc) | 15°30' Aries | Mars | Venus |
| II | 10°15' Taurus | Moon | Saturn |
| ... | ... | ... | ... |

### 2. Planet Sub-Lords Table

| Planet | Position | Star Lord | Sub-Lord |
|--------|----------|-----------|----------|
| Sun | 12°45' Leo | Sun | Mercury |
| Moon | 22°10' Cancer | Saturn | Jupiter |
| ... | ... | ... | ... |

### 3. Ruling Planets

Current moment's significant planets:
- **Day Lord** – Ruler of the weekday
- **Moon Sign Lord** – Lord of Moon's current sign
- **Moon Star Lord** – Lord of Moon's current nakshatra
- **Lagna Sign Lord** – Lord of rising sign
- **Lagna Star Lord** – Lord of rising nakshatra

---

## 🎯 ABCD Significator System

AstroNaksh calculates four levels of significators:

### Level A – Occupying Planets
Planets physically placed in a house

### Level B – Star Lord of Occupants
Planets whose nakshatras are occupied by planets

### Level C – House Lords
Lords of the house being analyzed

### Level D – Star Lord of House Lords
Planets whose nakshatras contain the house lords

### Example Analysis for 7th House (Marriage)

| Level | Significators | Strength |
|-------|--------------|----------|
| **A** | Venus (in 7th) | Strongest |
| **B** | Jupiter (Venus is in Jupiter's star) | Strong |
| **C** | Mars (Lord of 7th) | Medium |
| **D** | Saturn (Mars is in Saturn's star) | Supportive |

---

## 📐 Placidus House System

KP System uses the **Placidus house system** which provides:

- Unequal house sizes based on time/latitude
- More accurate cusp positions
- Better correlation with actual events

> AstroNaksh automatically uses Placidus when KP mode is selected.

---

## ⏰ Ruling Planets (RP) Method

Ruling Planets help in event timing and verification:

### How It Works
1. Note the ruling planets at the moment of query
2. The fructifying dasha periods will have these planets
3. Use RP to narrow down timing windows

### RP Displayed in AstroNaksh

| Ruling Planet | Current |
|---------------|---------|
| Day Lord | Mars (Tuesday) |
| Moon Star Lord | Venus |
| Moon Sign Lord | Mercury |
| Lagna Star Lord | Jupiter |
| Lagna Sign Lord | Saturn |

---

## 🔮 Using KP for Predictions

### Marriage Timing Example

1. **Identify Significators**: Find planets signifying houses 2, 7, 11
2. **Check Sub-Lords**: 7th cusp sub-lord should signify marriage houses
3. **Apply Dasha**: Find periods where significators are running
4. **Verify with RP**: Confirm with current ruling planets

### Career Analysis Example

1. **Houses**: 2, 6, 10, 11 for profession
2. **Sub-Lord Analysis**: Check 10th cusp sub-lord connections
3. **Strong Significators**: Planets appearing at multiple levels

---

## ⚙️ KP Settings

Configure KP preferences in Settings:

| Setting | Options |
|---------|---------|
| **Ayanamsa** | Krishnamurti (recommended for KP) |
| **House System** | Placidus (default for KP) |
| **Show Sub-Sub Lords** | On/Off |
| **Significator Levels** | Select which to display |

---

## 🔗 Related Topics

| Feature | Description |
|---------|-------------|
| [[Dasha Systems|Dasha-Systems]] | Timing with Vimshottari Dasha |
| [[Birth Chart|Birth-Chart]] | Understanding chart basics |
| [[Transit Analysis|Transit-Analysis]] | Current planetary influences |
