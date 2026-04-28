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

120: #### Key Indicators
121: - Muntha position and aspects
122: - Year Lord strength
123: - Tri-pataki Chakra results
124: - Sahams (Arabic Parts)
125: - **PDF Report**: Generate a beautiful annual report for the year.
126: 
127: ---
128: 
129: ## 📄 Annual PDF Report
130: 
131: You can export your Varshaphal analysis as a premium PDF:
132: 1. Click the **PDF** icon on the Varshaphal screen.
133: 2. The report will include the Annual Chart, Muntha analysis, Year Lord details, and Mudda Dasha.
134: 
135: For more customization, see [[PDF Reports|PDF-Reports]].
136: 
137: ---
138: 
139: ## ⭐ Tajaka Yogas
140: 
141: Special planetary combinations in annual charts:
142: 
143: ### Favorable Yogas
144: 
145: | Yoga | Formation | Result |
146: |------|-----------|--------|
147: | **Ishrafa** | Fast planet applying to slow planet | Success in endeavors |
148: | **Ithasala** | Mutual application between planets | Completion of work |
149: | **Nakta** | Moon transfers light between planets | Help from intermediaries |
150: | **Yamaya** | Slow planet applies to fast | Delayed but certain success |
151: | **Kamboola** | Moon in kendra from two planets in aspect | Strong positive results |
152: 
153: ### Challenging Yogas
154: 
155: | Yoga | Formation | Result |
156: |------|-----------|--------|
157: | **Manaau** | Separation without completion | Efforts fail |
158: | **Radda** | Benefic retrograde, malefic blocks | Obstruction |
159: | **Khallasara** | No aspects between relevant planets | Matters don't materialize |
160: 
161: ---
162: 
163: ## 🎯 Sahams (Arabic Parts)
164: 
165: Sahams are sensitive points calculated for specific life areas. AstroNaksh calculates 7 major Sahams:
166: 
167: | Saham | Formula (Day) | Formula (Night) | Indicates |
168: |-------|--------------|----------------|-----------|
169: | **Punya (Fortune)** | Asc + Moon - Sun | Asc + Sun - Moon | General luck & wealth |
170: | **Vidya (Education)** | Asc + Sun - Jup | Asc + Jup - Sun | Learning & Intellect |
171: | **Yasha (Fame)** | Asc + Jup - Sun | Asc + Sun - Jup | Reputation |
172: | **Raja (Authority)** | Asc + Sat - Sun | Asc + Sun - Sat | Power & Status |
173: | **Putra (Children)** | Asc + Jup - Moon | Asc + Moon - Jup | Progeny |
174: | **Mitra (Friends)** | Asc + Mer - Moon | Asc + Moon - Mer | Alliances |
175: | **Karma (Career)** | Asc + Mars - Sun | Asc + Sun - Mars | Profession |
176: 
177: ### Interpreting Sahams
178: - **House Placement**: The bhava where the Saham falls indicates the area of life affected.
179: - **Aspects**: Benefic or malefic aspects to the Saham point modify the results.
180: - **Lord Strength**: The strength of the planet ruling the Saham's sign determines the fruition level.
181: 
182: ---
183: 
184: ## 📅 Tri-Pataki Chakra
185: 
186: Divides the year into three parts:
187: 
188: | Period | Duration | Focus |
189: |--------|----------|-------|
190: | **First Pataki** | 4 months | Based on Sun's position |
191: | **Second Pataki** | 4 months | Based on Moon's position |
192: | **Third Pataki** | 4 months | Based on Year Lord |
193: 
194: Each period has its own ruling planet and themes.
195: 
196: ---
197: 
198: ## 🔮 Monthly Predictions (Maasa Pravesh)
199: 
200: For more detailed timing:
201: 
202: ### Mudda Dasha
203: Annual version of Vimshottari Dasha:
204: - Compressed 120-year cycle into 1 year
205: - Each Mahadasha lasts days, not years
206: - Precise monthly/weekly timing
207: 
208: ### Monthly Charts
209: Solar return for each lunar month provides sub-yearly details.
210: 
211: ---
212: 
213: ## ⚙️ Varshaphal Settings
214: 
215: Configure in Settings:
216: 
217: | Setting | Options |
218: |---------|---------|
219: | **Year Calculation** | From birthday / Jan 1 |
220: | **Show Sahams** | All / Major only |
221: | **Include Mudda Dasha** | On/Off |
222: | **Yoga Display** | Detailed / Summary |
223: 
224: ---
225: 
226: ## 📈 Year-by-Year Analysis
227: 
228: ### Compare Multiple Years
229: 1. Generate Varshaphal for several years
230: 2. Compare Muntha progression
231: 3. Track Year Lord patterns
232: 4. Identify favorable years for major decisions
233: 
234: ### Long-term Patterns
235: - Every 12 years: Muntha returns to same house
236: - Jupiter return every 12 years
237: - Saturn return every 29.5 years
238: 
239: ---
240: 
241: ## 🔗 Related Topics
242: 
243: | Feature | Description |
244: |---------|-------------|
245: | [[Transit Analysis|Transit-Analysis]] | Current planetary influences |
246: | [[Dasha Systems|Dasha-Systems]] | Long-term timing |
247: | [[Daily Predictions|Daily-Predictions]] | Day-by-day analysis |
248: | [[PDF Reports|PDF-Reports]] | Exporting annual charts |
