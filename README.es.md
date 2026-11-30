# ⚡ Usina Solar Universitaria del Noroeste Paulista — Fernandópolis, SP

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://solar-university-nw-sp.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | [Português](README.pt-BR.md) | Español — la app habla 10 idiomas (ver abajo).

**Observatorio de energía solar — documentación de campo y análisis de impacto**
Fernandópolis, SP · 2019–2020 · Actualizado en nov. 2026
**Autor:** Amauri Almeida de Souza Junior

---

## ❓ Pregunta del proyecto

> "¿Puede una planta fotovoltaica instalada en un campus universitario del interior de São Paulo generar energía limpia a una escala suficiente para afectar de forma medible el balance de carbono y la sostenibilidad de la institución?"

**Respuesta (según lo informado):** en los primeros 17 meses la planta generó 1,07 GWh, cerca del consumo anual de ~357 hogares brasileños, con 953 t de CO₂ evitadas según el sistema de monitoreo. Vea en las limitaciones cómo debe leerse esa cifra de CO₂.

---

## 📊 Resumen de datos

| Indicador | Valor |
|---|---|
| Energía generada, 1.er semestre de 2020 | ~390 MWh (390.000 kWh) |
| Generación acumulada (feb/2019 – jul/2020) | 1,07 GWh |
| CO₂ evitado (acumulado, según lo informado) | 953 t |
| NOx evitado | 1.568 kg |
| SO₂ evitado | 5,45 kg |
| Equivalente en árboles (como en la app) | ~7.250 |
| Inicio de operación | febrero de 2019 |
| Inversor | ABB TRIO-50.0-TL-OUTD (50 kW) |

---

## 🔵 Hallazgos principales

- **~390 MWh en el primer semestre de 2020**, abasteciendo la operación del campus y reduciendo el uso de la red.
- **1,07 GWh en 17 meses**, cerca de 357 hogares brasileños durante un año.
- **Indicadores de emisiones** informados por la plataforma de monitoreo: 953 t de CO₂, 1.568 kg de NOx, 5,45 kg de SO₂.
- **Ampliación en estudio:** la institución inició estudios técnicos para ampliar la planta en cerca de 50%, con un diagnóstico de eficiencia energética del campus.

---

## 🔬 Metodología

1. **Instalación física** documentada paso a paso (desembalaje, montaje, alineación de filas, verificación de conexiones).
2. **Componentes:** módulos monocristalinos e inversor ABB TRIO-50.0-TL-OUTD (50 kW).
3. **Energización:** primera conexión a la red del campus documentada.
4. **Monitoreo:** ABB AuroraVision, con generación horaria, diaria y acumulada e indicadores ambientales automáticos.
5. **Las cifras de impacto** provienen del informe del sistema de monitoreo; la app no las recalcula.

---

## 🖥️ Resumen del tablero

Cinco pestañas: **Mapa y Análisis** (mapa Folium de la planta, generación mensual, solar vs. consumo estimado del campus) · **Metodología y Pipeline** · **Qué encontramos** · **En terreno** (fotos de la instalación) · **Fuentes y créditos**.

---

## 🌐 10 idiomas nativos

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Selector de idioma arriba; la elección se guarda en la URL (`?lang=xx`). El árabe se muestra de derecha a izquierda. Todos los textos están en `translations.py`.

---

## ⚠️ Limitaciones conocidas / Transparencia

- **Las series mensuales son estimaciones.** El código de la app indica que la distribución mensual es un perfil realista construido en torno a los totales informados (1.er sem/2020 ≈ 390 MWh; acumulado 1,07 GWh), no lecturas de medidor. Los meses de 2019 en el gráfico acumulado suman ~630 MWh, por lo que el gráfico no llega exactamente a 1,07 GWh.
- **Los totales informados provienen de una noticia y del sistema de monitoreo**, no de archivos brutos del inversor en este repositorio.
- **La cifra de CO₂ requiere cuidado.** 953 t para 1,07 GWh implica ~0,9 t CO₂/MWh, muy por encima del factor de emisión típico de la red brasileña, mayormente hídrica (cerca de 0,1 t/MWh en los últimos años). Se muestra tal como la informa la plataforma, no como una estimación validada de emisiones evitadas.
- **Equivalencia en árboles:** el método declarado (7,14 árboles por tonelada) da ~6.800 árboles para 953 t, no 7.250; la app muestra 7.250 según lo informado.
- **"Menos de dos años"** se refiere a los 17 meses entre feb/2019 y jul/2020.
- **La comparación de consumo** usa una carga estimada del campus, no consumo medido.
- **Los datos terminan en 2020;** la app no muestra generación posterior.

---

## 🛠️ Tecnologías

Python 3.11 · Streamlit · Folium + streamlit-folium · Plotly · Pandas / NumPy

---

## 📁 Estructura del repositorio

```
solar-university-nw-sp/
├── app.py              # Dashboard (5 tabs, 10 languages)
├── translations.py     # All texts in 10 languages
├── requirements.txt
├── README.md · README.pt-BR.md · README.es.md
└── assets/campo/       # Installation photos (see LEIA_ME_FOTOS_solar.md)
```

---

## 🚀 Ejecutar localmente

```bash
git clone https://github.com/amaurialmeida/solar-university-nw-sp.git
cd solar-university-nw-sp
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App en vivo:** [solar-university-nw-sp.streamlit.app](https://solar-university-nw-sp.streamlit.app/)

---

## 📚 Referencias

- Documentación ABB AuroraVision / TRIO-50.0-TL-OUTD · noticia institucional sobre la planta · metodología de equivalencia en árboles del Tribunal de Justicia de Paraná · documentación de campo del autor (Fernandópolis, 2019–2020).

## 🔗 Enlaces académicos / profesionales

| Plataforma | Enlace |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portafolio ambiental

Parte del portafolio de investigación ambiental del autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2019–2026 · Amauri Almeida de Souza Junior · Proyecto de portafolio
