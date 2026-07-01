# 🌒 Eclipse Calculations

AstroNaksh provides a comprehensive and high-precision eclipse prediction module to calculate past and future solar and lunar eclipses using Swiss Ephemeris data.

---

## 📖 What are Eclipse Calculations?

Eclipses represent significant astronomical events where a celestial body (the Sun or Moon) is obscured by the shadow of another body. 
In Vedic Astrology (Jyotish), eclipses are considered times of intense planetary energy and are traditionally used to mark auspicious/inauspicious moments, shifts in global trends, and periods of introspection.

AstroNaksh calculates:
- **Solar Eclipses**: Total, Partial, and Annular solar eclipses.
- **Lunar Eclipses**: Total, Partial, and Penumbral lunar eclipses.

---

## 🌟 How the Eclipse Module Works

### Calculation Scope

The module supports two modes of calculations:
1. **Global Eclipses**: Lists all eclipses occurring anywhere on Earth during the selected Gregorian year.
2. **Local Eclipses**: Determines the exact visibility, maximum magnitude, obscuration, and contact timings for a specific geographic location.

### Calculation Precision
Powered by the **Swiss Ephemeris** (sub-arcsecond accuracy), the module evaluates the exact moment of Conjunction/Opposition (Syzygy) and calculates the precise contact times:
* **P1/P4**: Penumbral start and end (lunar).
* **U1/U4**: Umbral/Partial start and end (lunar).
* **U2/U3**: Total eclipse start and end.
* **C1/C4**: First and fourth contacts for solar eclipses.
* **C2/C3**: Second and third contacts (totality/annularity) for solar eclipses.

---

## ⚙️ Search Parameters & Filters

| Parameter | Options / Description |
|-----------|---------------------|
| **Year** | Input box to select any Gregorian year (defaults to the current year). |
| **Eclipse Type** | Filter results by: Any, All Solar, All Lunar, Solar Total, Solar Partial, Solar Annular, Lunar Total, Lunar Partial, Lunar Penumbral. |
| **Local Visibility** | Toggle to filter and show only eclipses visible at a chosen location. |
| **Location** | Auto-suggest city search box (utilizing the offline SQLite city database). |

---

## 📊 Result Details Displayed

For each detected eclipse, the application displays a detailed card containing:
* **Badge**: Colored visual badge designating the type of eclipse (gold/orange for Solar, deep indigo/purple for Lunar).
* **Description**: Magnitude, Type, and astronomical particulars.
* **Timings**: Localized maximum eclipse moment, starting/ending contact times, and duration.
* **Magnitude**: Shows the umbral and penumbral obscuration magnitudes.

---

## 🔗 Related Topics

| Feature | Description |
|---------|-------------|
| [[Panchang|Panchang]] | Access daily eclipse alerts integrated into the Panchang daily sky view. |
| [[Transit Analysis|Transit-Analysis]] | Monitor transits of Rahu and Ketu (the lunar nodes responsible for eclipses). |
