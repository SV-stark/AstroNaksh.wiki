# City Database Integration & Offline Geocoding

This document explains the architecture, compilation pipeline, and search optimizations of the offline-first global city geocoding database in **AstroNaksh**.

---

## 1. Overview & Motivation
AstroNaksh is a privacy-focused Vedic Astrology application that operates fully on-device (offline-first). To calculate birth charts accurately, it requires precise coordinates (latitude/longitude) and timezones for cities globally.

Historically, the app loaded a large JSON file (`cities2.json`) containing ~50,000 Indian cities and parsed it in a background isolate. While functional, this had significant drawbacks:
* **Memory Overhead**: Parsing and holding 50k+ raw Dart objects in memory consumed ~30–40 MB of RAM at startup.
* **Scalability Issues**: Extending to global cities (100k+) would scale memory usage linearly, causing app stuttering or crashes on low-end devices.
* **No Database Indexes**: Search filtering relied on linear Dart array filtering, which is CPU-heavy.

### The Solution: Offline-First SQLite
We migrated the geocoding engine to a pre-populated SQLite database (`cities.db` - ~18.6 MB) containing **208,977 cities** globally. This design provides:
* **Near-Zero Memory Startup**: Database records are queried on-demand directly from disk.
* **High-Speed Autocomplete**: Indexed SQL queries complete in `< 1ms`.
* **Complete Backward Compatibility**: Combines global GeoNames data with the full legacy 50k Indian cities list.

---

## 2. Compilation Pipeline (`prepare_city_db.py`)
The SQLite database is pre-compiled using the automation script `scripts/prepare_city_db.py`.

```mermaid
graph TD
    A[GeoNames cities1000.zip] --> D(prepare_city_db.py Builder)
    B[GeoNames countryInfo & admin1Codes] --> D
    C[Legacy git:cities2.json] --> D
    D --> E[Parse & Resolve Names]
    E --> F[Generate cities.db SQL File]
    F --> G[Index 'name' Column]
    G --> H[Output assets/data/cities.db]
```

1. **Global GeoNames Feed**: Downloads and parses `cities1000` (global cities with population > 1,000), resolving full state/country names.
2. **Legacy Indian Cities Merge**: Connects to git history, checkouts the old `cities2.json` list, and imports any missing Indian towns/villages (even those under 1,000 population). This ensures no previously supported location is lost.
3. **Index Generation**: Generates the index `idx_cities_name` on the `name` column.
4. **Timezone Baking**: Bakes pre-calculated timezone strings (e.g. `Asia/Kolkata`, `America/New_York`) into the database schema so the runtime doesn't have to resolve timezones dynamically.

---

## 3. Query & Coordinate Optimizations

### A. Indexed Prefix Autocomplete
Lookups utilize SQLite's indexed case-insensitive prefix searching. When a user enters a query:
* **Single term (e.g. `New`):** Queries `name LIKE 'new%'` (instant index lookup).
* **Comma-separated (e.g. `New, York` or `Mumbai, Maha`):** Detects the comma, splits terms, and matches the primary term against city names and the secondary term against states/countries:

```sql
SELECT name, state, country, latitude, longitude, timezone 
FROM cities 
WHERE name LIKE ? AND (state LIKE ? OR country LIKE ?) 
LIMIT 20
```

### B. Progressive Bounding-Box Nearest City Match
Finding the nearest city to coordinate positions (e.g. GPS locations) without scanning 208,000 records uses a **progressive bounding-box query**:
1. It queries a narrow bounding box of $\pm 1.0^{\circ}$ latitude and longitude around the coordinates.
2. If no cities are found inside that square, it recursively doubles the box size ($\pm 2.0^{\circ}, \pm 4.0^{\circ}$, etc.) until it finds candidate cities.
3. It performs distance calculations (`Geolocator.distanceBetween`) exclusively on this small filtered subset of candidates, executing in microseconds.

```sql
SELECT name, state, country, latitude, longitude, timezone 
FROM cities 
WHERE latitude BETWEEN ? AND ? AND longitude BETWEEN ? AND ?
```

---

## 4. Maintenance & Operations

### How to Rebuild the Database
If you need to update GeoNames datasets or modify the database schema:
1. Run the Python builder:
   ```bash
   python scripts/prepare_city_db.py
   ```
2. Copy the database to the assets folder:
   ```powershell
   Copy-Item cities.db assets/data/cities.db
   ```
3. Remove the temporary root file:
   ```powershell
   Remove-Item cities.db
   ```
4. Run tests to confirm everything compiles:
   ```bash
   flutter test
   ```

### App Copying Behavior
On startup, `CityDatabase.initialize()` checks if the database is present in the local device data directory. If missing or if the version has changed (determined via `shared_preferences`), the database is copied from assets to the local disk. Subsequent starts open the local database directly.
