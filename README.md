# ⚡ Northwest São Paulo University Solar Plant — Fernandópolis, SP

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://solar-university-nw-sp.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Languages:** English | [Português](README.pt-BR.md) | [Español](README.es.md) — the app itself speaks 10 languages (see below).

**Solar energy observatory — field documentation and impact analysis**
Fernandópolis, SP · 2019–2020 · Updated Nov 2026
**Author:** Amauri Almeida de Souza Junior

---

## ❓ Project Question

> "Can a photovoltaic plant installed on a university campus in inland São Paulo generate clean energy at a scale sufficient to measurably affect the institution's carbon balance and sustainability?"

**Answer (as reported):** In its first 17 months the plant generated 1.07 GWh, about the annual use of ~357 Brazilian households, with 953 t of CO₂ avoided as reported by the monitoring system. See the limitations below on how that CO₂ figure should be read.

---

## 📊 Data Summary

| Indicator | Value |
|---|---|
| Energy generated, H1 2020 | ~390 MWh (390,000 kWh) |
| Cumulative generation (Feb/2019 – Jul/2020) | 1.07 GWh |
| CO₂ avoided (cumulative, as reported) | 953 t |
| NOx avoided | 1,568 kg |
| SO₂ avoided | 5.45 kg |
| Tree equivalent (as shown in the app) | ~7,250 |
| Operation start | February 2019 |
| Inverter | ABB TRIO-50.0-TL-OUTD (50 kW) |

---

## 🔵 Key Findings

- **~390 MWh in the first half of 2020**, supplying campus operations and reducing grid use.
- **1.07 GWh in 17 months**, roughly 357 Brazilian households for a year.
- **Emissions indicators** reported by the monitoring platform: 953 t CO₂, 1,568 kg NOx, 5.45 kg SO₂.
- **Expansion under study:** the institution began technical studies to enlarge the plant by about 50%, with a campus energy-efficiency diagnostic.

---

## 🔬 Methodology

1. **Physical installation** documented step by step (unboxing, mounting, row alignment, connection checks).
2. **Components:** monocrystalline modules and an ABB TRIO-50.0-TL-OUTD inverter (50 kW).
3. **Energization:** documented first connection to the campus grid.
4. **Monitoring:** ABB AuroraVision, with hourly, daily and cumulative generation and automatic environmental indicators.
5. **Impact figures** are taken from the monitoring system's report, not recomputed in the app.

---

## 🖥️ Dashboard Overview

Five tabs: **Map & Analysis** (Folium map of the plant, monthly generation, solar vs. estimated campus consumption) · **Methodology & Pipeline** · **What We Found** · **In the Field** (installation photos) · **Sources & Credits**.

---

## 🌐 10 native languages

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Language selector at the top; the choice is kept in the URL (`?lang=xx`). Arabic is rendered right-to-left. All texts live in `translations.py`.

---

## ⚠️ Known Limitations / Transparency

- **Monthly series are estimates.** The app's code states that the monthly distribution is a realistic profile built around the reported totals (H1 2020 ≈ 390 MWh; cumulative 1.07 GWh), not meter readings. The 2019 months in the cumulative chart add up to ~630 MWh, so the chart does not exactly reach 1.07 GWh.
- **Reported totals come from a news item and the monitoring system**, not from raw inverter files in this repository.
- **The CO₂ figure needs care.** 953 t for 1.07 GWh implies ~0.9 t CO₂/MWh, far above the typical emission factor of Brazil's largely hydro-based grid (roughly 0.1 t/MWh in recent years). It is shown as reported by the platform, not as a validated avoided-emissions estimate.
- **Tree equivalence:** the stated method (7.14 trees per tonne) gives ~6,800 trees for 953 t, not 7,250; the app shows 7,250 as reported.
- **"Under two years"** refers to the 17 months between Feb/2019 and Jul/2020.
- **Consumption comparison** uses an estimated campus load, not metered consumption.
- **Data stop in 2020;** the app does not show later generation.

---

## 🛠️ Tech Stack

Python 3.11 · Streamlit · Folium + streamlit-folium · Plotly · Pandas / NumPy

---

## 📁 Repository Structure

```
solar-university-nw-sp/
├── app.py              # Dashboard (5 tabs, 10 languages)
├── translations.py     # All texts in 10 languages
├── requirements.txt
├── README.md · README.pt-BR.md · README.es.md
└── assets/campo/       # Installation photos (see LEIA_ME_FOTOS_solar.md)
```

---

## 🚀 Run Locally

```bash
git clone https://github.com/amaurialmeida/solar-university-nw-sp.git
cd solar-university-nw-sp
pip install -r requirements.txt
streamlit run app.py
```

🔗 **Live app:** [solar-university-nw-sp.streamlit.app](https://solar-university-nw-sp.streamlit.app/)

---

## 📚 References

- ABB AuroraVision / TRIO-50.0-TL-OUTD documentation · institutional news report on the plant · Paraná State Court of Justice tree-equivalence methodology · author's field documentation (Fernandópolis, 2019–2020).

## 🔗 Academic / Professional Links

| Platform | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Environmental Portfolio

Part of the author's environmental research portfolio: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2019–2026 · Amauri Almeida de Souza Junior · Portfolio Project
