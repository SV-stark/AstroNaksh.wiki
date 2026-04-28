# 👥 Chart Comparison

AstroNaksh provides comprehensive chart comparison tools for relationship compatibility analysis (synastry) and Kuta matching.

---

## 📖 What is Chart Comparison?

Chart comparison analyzes two birth charts together to understand:

- **Synastry** – How planets in one chart aspect/influence the other
- **Kuta Matching** – Traditional compatibility point system
- **Inter-aspects** – Planetary relationships between charts

---

## 💕 Kuta Matching (Ashtakuta)

The traditional Vedic compatibility system using 8 factors:

### The 8 Kutas

| # | Kuta | Max Points | Analyzes |
|---|------|------------|----------|
| 1 | **Varna** | 1 | Spiritual compatibility, ego |
| 2 | **Vashya** | 2 | Mutual attraction, control |
| 3 | **Tara** | 3 | Destiny, health, prosperity |
| 4 | **Yoni** | 4 | Sexual compatibility |
| 5 | **Graha Maitri** | 5 | Mental compatibility |
| 6 | **Gana** | 6 | Temperament, nature |
| 7 | **Bhakoot** | 7 | Emotional bond, finances |
| 8 | **Nadi** | 8 | Health of progeny |
| | **Total** | **36** | |

### Interpretation

| Score | Compatibility |
|-------|---------------|
| Below 18 | Poor – Not recommended |
| 18-24 | Average – Manageable with effort |
| 24-28 | Good – Compatible |
| 28-32 | Very Good – Highly compatible |
| Above 32 | Excellent – Ideal match |

---

## 📊 Kuta Details

### 1. Varna Kuta (1 point max)
Spiritual development level based on Moon's nakshatra:

| Varna | Signs |
|-------|-------|
| Brahmin | Cancer, Scorpio, Pisces |
| Kshatriya | Aries, Leo, Sagittarius |
| Vaishya | Taurus, Virgo, Capricorn |
| Shudra | Gemini, Libra, Aquarius |

**Rule:** Boy's Varna should be equal or higher than girl's.

### 2. Vashya Kuta (2 points max)
Control/attraction between signs:

| Type | Signs |
|------|-------|
| Human | Gemini, Virgo, Libra, 1st half Sagittarius, Aquarius |
| Quadruped | Aries, Taurus, 2nd half Sagittarius, 1st half Capricorn |
| Watery | Cancer, Pisces, 2nd half Capricorn |
| Wild | Leo |
| Insect | Scorpio |

### 3. Tara Kuta (3 points max)
Based on lunar nakshatra relationship (count from girl's to boy's nakshatra).

### 4. Yoni Kuta (4 points max)
Sexual/physical compatibility based on nakshatra animal symbols:

| Animal | Nakshatras |
|--------|------------|
| Horse | Ashwini, Shatabhisha |
| Elephant | Bharani, Revati |
| Sheep | Pushya, Krittika |
| Serpent | Rohini, Mrigashira |
| ... | ... |

### 5. Graha Maitri (5 points max)
Friendship between Moon sign lords:

| Relationship | Points |
|--------------|--------|
| Same planet | 5 |
| Mutual friends | 5 |
| One friend, one neutral | 4 |
| Both neutral | 3 |
| One friend, one enemy | 1 |
| One neutral, one enemy | 0.5 |
| Mutual enemies | 0 |

### 6. Gana Kuta (6 points max)
Temperament matching:

| Gana | Nature | Nakshatras |
|------|--------|------------|
| Deva | Divine | Ashwini, Mrigashira, Punarvasu, Pushya, etc. |
| Manushya | Human | Bharani, Rohini, Ardra, Shravana, etc. |
| Rakshasa | Demonic | Krittika, Ashlesha, Magha, Chitra, etc. |

### 7. Bhakoot Kuta (7 points max)
Moon sign relationship (2/12, 6/8, 5/9 combinations matter):

| Relationship | Points | Effect |
|--------------|--------|--------|
| Same sign | 7 | Excellent |
| 2/12 from each other | 0 | Financial issues |
| 6/8 from each other | 0 | Health issues |
| 5/9 from each other | Variable | Depends on lords |
| Other | 7 | Good |

### 8. Nadi Kuta (8 points max)
Most important – children's health:

| Nadi | Nakshatras |
|------|------------|
| Aadi (Vata) | Ashwini, Ardra, Punarvasu, Uttara Phalguni, etc. |
| Madhya (Pitta) | Bharani, Mrigashira, Pushya, Purva Phalguni, etc. |
| Antya (Kapha) | Krittika, Rohini, Ashlesha, Magha, etc. |

**Rule:** Same Nadi = 0 points (Nadi Dosha)

---

## 🔄 Synastry Analysis

Beyond Kuta matching, AstroNaksh analyzes inter-chart aspects:

### Key Synastry Factors

| Combination | Meaning |
|-------------|---------|
| Venus-Mars aspects | Romantic/physical attraction |
| Moon-Moon harmony | Emotional understanding |
| Jupiter aspects | Growth and support |
| Saturn connections | Long-term stability |
| Rahu-Ketu involvement | Karmic connections |

### House Overlays
Which house does Partner A's planets fall in Partner B's chart?

Example: Partner A's Venus in Partner B's 7th house = Strong romantic influence.

---

## 📊 Chart Comparison Screen

### Accessing Comparison
1. Open a saved chart
2. Navigate to **Analysis → Chart Comparison**
3. Select second chart for comparison

### Display Features

#### Kuta Score Card
```
┌────────────────────────────────────────┐
│  Compatibility Score: 28/36           │
│  ████████████████████░░░░ (78%)       │
│                                        │
│  Status: GOOD COMPATIBILITY           │
└────────────────────────────────────────┘
```

#### Detailed Kuta Breakdown
Each of 8 Kutas with:
- Points scored
- Maximum possible
- Pass/Fail status
- Brief explanation

#### Dosha Check
- **Mangal Dosha** – Both charts checked for presence and intensity.
- **Manglik Cancellation** – Advanced logic to check if one partner's Mangal Dosha is cancelled by the presence of Saturn, Rahu, or Ketu in the same house in the partner's chart.
- **Nadi Dosha** – Flagged if present (Same Nadi).
- **Bhakoot Dosha** – Highlighted if applicable, including cancellation logic based on planetary friendship (Graha Maitri).

#### Extra Compatibility Checks
AstroNaksh performs 4 additional traditional checks:
- **Mahendra**: Ensures prosperity and longevity of children.
- **Stree Deergha**: Ensures physical and emotional well-being.
- **Vedha**: Checks for planetary obstructions between nakshatras.
- **Rajju**: Crucial for the longevity of the partner.

192: #### Advanced Analysis
193: - **Dosha Samyam**: A balanced check of malefic influences (Mars, Saturn, Rahu, Ketu, Sun) in sensitive houses (1, 2, 4, 7, 8, 12). If both charts have similar "malefic points", the match is considered balanced.
194: - **Dasha Sandhi**: Checks if both partners are undergoing major period (Mahadasha) changes simultaneously, which can cause significant life instability.
195: 
196: #### Remedy Suggestions
197: When doshas are present, traditional remedies are suggested.
198: 
199: #### Matching PDF Report
200: Generate a comprehensive PDF report including all Kuta scores, Dosha analysis, and synastry insights.
201: 
202: ---
203: 
204: ## 📄 Kundali Matching PDF
205: 
206: Export the comparison results as a professional report:
207: 1. Click the **PDF** icon on the Chart Comparison screen.
208: 2. The report will include the Score Card, Detailed Kuta Breakdown, and Dosha Analysis.
209: 
210: For more customization, see [[PDF Reports|PDF-Reports]].
211: 
212: ---
213: 
214: ## ⚙️ Settings
215: 
216: Configure in Settings:
217: 
218: | Setting | Options |
219: |---------|---------|
220: | **Matching Style** | North Indian / South Indian |
221: | **Show Remedies** | Yes / No |
222: | **Include Synastry** | Traditional only / Full analysis |
223: 
224: ---
225: 
226: ## 🔗 Related Topics
227: 
228: | Feature | Description |
229: |---------|-------------|
230: | [[Birth Chart|Birth-Chart]] | Individual chart analysis |
231: | [[Yoga & Dosha|Yoga-Dosha]] | Mangal Dosha details |
232: | [[Dasha Systems|Dasha-Systems]] | Timing of marriage |
233: | [[PDF Reports|PDF-Reports]] | Exporting matching reports |
