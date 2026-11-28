# Nio Air Copilot

**Live App:** [https://nileshritik2312-cyber.github.io/nio-air-copilot/](https://nileshritik2312-cyber.github.io/nio-air-copilot/)

Nio Air Copilot is an offline-first Progressive Web App (PWA) designed to help households, housing societies (RWAs), and local communities monitor real-time air quality, optimize indoor ventilation, adopt natural bio-purifying plants and native trees, follow AYUSH-aligned respiratory care protocols, and coordinate civic clean-air action.

---

## Core Features

### 1. Live & Offline Atmospheric Telemetry
* **Real-Time Air & Weather Sync:** Fetches live `PM2.5`, `PM10`, temperature (`°C`), relative humidity (`%`), and wind speed (`km/h`) via the Open-Meteo APIs (zero API key required), converting readings into Indian AQI and GRAP stages (Stages I–IV).
* **24-Hour Dispersion Curve & Hourly Strip:** Visualizes hourly air quality fluctuations on an interactive HTML5 Canvas chart, highlighting the **1:00 PM – 4:00 PM** peak afternoon solar dispersion window.
* **100% Offline Simulation Mode:** Includes instant offline presets (Good through Emergency GRAP Stage IV) and Service Worker caching (`sw.js`) so the dashboard remains functional without internet access.

### 2. Bilingual Support & Offline AI Advisor
* **English / Hindi Toggle (`हिंदी / EN`):** Instantly switches key navigation tabs, telemetry labels, and action controls for inclusive community access.
* **Ask Nio Copilot Drawer:** Built-in, zero-latency Q&A assistant that provides context-aware guidance for senior citizens, indoor sealing, bedroom plants, GRAP restrictions, and badge progression based on the active city's AQI.

### 3. Safe Ventilation Timer & Zero-Cost IAQ Protocol
* **Live Countdown Clock:** Tracks whether the **1:00 PM – 4:00 PM** safe cross-ventilation window is currently open or closed, paired with a **15-Minute Rapid Air Flush** timer.
* **Zero-Cost Indoor Checklist:** Gamifies high-impact household habits—wet-mopping floors (instead of dry sweeping), damp-towel door-gap sealing, and kitchen exhaust ventilation.

### 4. Daily Bio-Purifiers & Weekly Native Tree Drives
* **Daily Indoor Bio-Purifiers:** Illustrated guides and care steps for NASA-studied indoor air-filtering plants (**Snake Plant**, **Areca Palm**, and **Peace Lily**).
* **Weekly Native Tree Drives:** Step-by-step plantation guides for oxygen-rich, dust-trapping native canopy trees (**Peepal & Neem**, **Banyan**, and **Arjun & Ashoka**).

### 5. AYUSH-Aligned Respiratory Home Remedies
* **Step-by-Step Care Cards:** Illustrated ingredient breakdowns and preparation instructions for **Tulsi-Ginger-Black Pepper Kadha**, **Mulethi Soothing Tea**, **Haldi Golden Milk**, **Ajwain & Mint Steam Inhalation**, **Isotonic Saline Nasal Rinse
