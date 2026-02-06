# ⚙️ Settings & Customization

AstroNaksh offers extensive customization options to tailor the application to your preferences and astrological style.

---

## 📍 Accessing Settings

Click the **gear icon** (⚙️) from any screen, or navigate to the Settings menu from the home screen.

---

## 🎨 Appearance Settings

### Theme Options

| Setting | Options |
|---------|---------|
| **Color Mode** | Light / Dark / System |
| **Accent Color** | Multiple color choices |
| **Window Effects** | Transparent / Solid |

### Display Preferences

| Setting | Description |
|---------|-------------|
| **Font Size** | Small / Medium / Large |
| **Compact Mode** | Reduce spacing for more content |
| **Animations** | Enable/Disable UI animations |

---

## 📊 Chart Display Settings

### Chart Style

| Style | Description |
|-------|-------------|
| **North Indian** | Diamond-shaped, Lagna at top center |
| **South Indian** | Square grid, fixed signs |
| **East Indian** | Rectangular format |

### Chart Elements

| Setting | Options |
|---------|---------|
| **Show Degrees** | Display exact planetary degrees |
| **Show Retrograde** | Mark retrograde planets |
| **Show Nakshatra** | Display nakshatra names |
| **Show Aspects** | Draw aspect lines |
| **Planet Symbols** | Abbreviations / Symbols / Full names |

### Color Customization

| Element | Customizable |
|---------|--------------|
| Chart background | Yes |
| Sign colors | Yes |
| Planet colors | Yes |
| Aspect lines | Yes |
| House borders | Yes |

---

## 🪐 Planet Settings

### Planets to Display

Toggle visibility for each planet:
- Sun, Moon, Mars, Mercury, Jupiter, Venus, Saturn
- Rahu, Ketu
- Optional: Uranus, Neptune, Pluto (outer planets)

### Planet Abbreviations

| Standard | Alternative |
|----------|-------------|
| Su (Sun) | Sy (Surya) |
| Mo (Moon) | Ch (Chandra) |
| Ma (Mars) | Mn (Mangal) |
| Me (Mercury) | Bu (Budha) |
| Ju (Jupiter) | Gu (Guru) |
| Ve (Venus) | Sh (Shukra) |
| Sa (Saturn) | Sn (Shani) |

### Special Points

| Point | Display Option |
|-------|----------------|
| Lagna (Ascendant) | Always shown |
| Arudha Points | Optional |
| Upagrahas | Optional |
| Gulika, Mandi | Optional |

---

## 🏠 House Settings

### House System

| System | Description |
|--------|-------------|
| **Whole Sign** | Each sign = one house |
| **Equal** | Equal 30° houses from Lagna |
| **Placidus** | Unequal, time-based (KP default) |
| **Koch** | Alternative to Placidus |
| **Bhava Chalit** | Shifted houses based on midheaven |

### House Display

| Setting | Options |
|---------|---------|
| **Show Cusps** | Exact cusp degrees |
| **House Numbers** | Display in chart |
| **House Highlights** | Color-code by type |

---

## 📐 Ayanamsa Settings

### Available Ayanamsas

| Ayanamsa | Value (approx. 2024) | Use Case |
|----------|----------------------|----------|
| **Lahiri** | 24°08' | Most common in India |
| **Krishnamurti** | 23°51' | KP System |
| **Raman** | 22°24' | BV Raman tradition |
| **True Chitrapaksha** | 24°08' | Spica-based |
| **Fagan-Bradley** | 24°51' | Western sidereal |

### Setting Default Ayanamsa
1. Go to Settings → Ayanamsa
2. Select your preferred option
3. All new charts will use this default

### Custom Ayanamsa
Enter a custom ayanamsa value if needed.

---

## 📊 Dasha Settings

### Default Dasha System

| Option | Description |
|--------|-------------|
| **Vimshottari** | Most popular (default) |
| **Yogini** | 36-year cycle |
| **Chara** | Jaimini's sign-based |

### Dasha Display

| Setting | Options |
|---------|---------|
| **Levels Shown** | Mahadasha only / Up to Antardasha / Up to Pratyantardasha |
| **Date Format** | DD/MM/YYYY / MM/DD/YYYY |
| **Show Past Periods** | Yes / No |
| **Highlight Current** | Emphasis on running dasha |

---

## 📄 PDF Report Settings

### Report Content

| Section | Include |
|---------|---------|
| Birth Details | Yes/No |
| Chart Diagram | Yes/No |
| Planet Positions | Yes/No |
| Dasha Periods | Yes/No |
| Yoga Analysis | Yes/No |
| Predictions | Yes/No |

### Report Style

| Setting | Options |
|---------|---------|
| **Language** | English |
| **Chart Style** | North/South/East Indian |
| **Page Size** | A4 / Letter |
| **Include Logo** | Yes/No |

---

## 🎛️ Presets

### Built-in Presets

| Preset | Configuration |
|--------|---------------|
| **Classic Vedic** | Lahiri, Whole Sign, North Indian |
| **KP System** | Krishnamurti, Placidus, All KP features |
| **South Indian** | Lahiri, Whole Sign, South Indian style |
| **Research** | Full details, all calculations |

### Applying Presets
1. Go to Settings → Presets
2. Click on desired preset
3. All related settings are applied

### Custom Presets
Save your current configuration as a custom preset for quick switching.

---

## 💾 Data & Storage

### Database Location
Charts are stored in local SQLite database:
- Windows: `%APPDATA%/AstroNaksh/astronaksh.db`
- Linux: `~/.local/share/AstroNaksh/astronaksh.db`

### Backup & Restore

| Action | How To |
|--------|--------|
| **Backup** | Copy `astronaksh.db` file |
| **Restore** | Replace database file |
| **Export Charts** | Individual chart export |

### Clear Data

| Option | Effect |
|--------|--------|
| Clear Saved Charts | Delete chart library |
| Reset Settings | Return to defaults |
| Full Reset | Clear all data |

---

## 🔗 Related Topics

| Feature | Description |
|---------|-------------|
| [[Quick Start|Quick-Start]] | Getting started guide |
| [[Birth Chart|Birth-Chart]] | Chart interpretation |
| [[KP System|KP-System]] | KP-specific settings |
