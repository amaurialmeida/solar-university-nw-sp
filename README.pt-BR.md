# ⚡ Usina Solar Universitária do Noroeste Paulista — Fernandópolis, SP

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://solar-university-nw-sp.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | Português | [Español](README.es.md) — o app em si fala 10 idiomas (veja abaixo).

**Observatório de energia solar — documentação de campo e análise de impacto**
Fernandópolis, SP · 2019–2020 · Atualizado em nov/2026
**Autor:** Amauri Almeida de Souza Junior

---

## ❓ Pergunta do projeto

> "Uma usina fotovoltaica instalada em um campus universitário no interior de São Paulo consegue gerar energia limpa em escala suficiente para afetar de forma mensurável o balanço de carbono e a sustentabilidade da instituição?"

**Resposta (conforme relatado):** nos primeiros 17 meses a usina gerou 1,07 GWh, cerca do consumo anual de ~357 residências brasileiras, com 953 t de CO₂ evitadas conforme o sistema de monitoramento. Veja nas limitações abaixo como esse número de CO₂ deve ser lido.

---

## 📊 Resumo dos dados

| Indicador | Valor |
|---|---|
| Energia gerada, 1º semestre de 2020 | ~390 MWh (390.000 kWh) |
| Geração acumulada (fev/2019 – jul/2020) | 1,07 GWh |
| CO₂ evitado (acumulado, conforme relatado) | 953 t |
| NOx evitado | 1.568 kg |
| SO₂ evitado | 5,45 kg |
| Equivalente em árvores (como no app) | ~7.250 |
| Início da operação | fevereiro de 2019 |
| Inversor | ABB TRIO-50.0-TL-OUTD (50 kW) |

---

## 🔵 Principais achados

- **~390 MWh no primeiro semestre de 2020**, atendendo a operação do campus e reduzindo o uso da rede.
- **1,07 GWh em 17 meses**, cerca de 357 residências brasileiras por um ano.
- **Indicadores de emissões** informados pela plataforma de monitoramento: 953 t de CO₂, 1.568 kg de NOx, 5,45 kg de SO₂.
- **Expansão em estudo:** a instituição iniciou estudos técnicos para ampliar a usina em cerca de 50%, com diagnóstico de eficiência energética do campus.

---

## 🔬 Metodologia

1. **Instalação física** documentada passo a passo (desembalagem, montagem, alinhamento das fileiras, verificação das conexões).
2. **Componentes:** módulos monocristalinos e inversor ABB TRIO-50.0-TL-OUTD (50 kW).
3. **Energização:** primeira conexão à rede do campus documentada.
4. **Monitoramento:** ABB AuroraVision, com geração horária, diária e acumulada e indicadores ambientais automáticos.
5. **Os números de impacto** vêm do relatório do sistema de monitoramento, não são recalculados no app.

---

## 🖥️ Visão geral do painel

Cinco abas: **Mapa e Análise** (mapa Folium da usina, geração mensal, solar vs. consumo estimado do campus) · **Metodologia e Pipeline** · **O que descobrimos** · **Em campo** (fotos da instalação) · **Fontes e créditos**.

---

## 🌐 10 idiomas nativos

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Seletor de idioma no topo; a escolha fica na URL (`?lang=xx`). O árabe é exibido da direita para a esquerda. Todos os textos ficam em `translations.py`.

---

## ⚠️ Limitações conhecidas / Transparência

- **As séries mensais são estimativas.** O código do app informa que a distribuição mensal é um perfil realista construído em torno dos totais relatados (1º sem/2020 ≈ 390 MWh; acumulado 1,07 GWh), não leituras de medidor. Os meses de 2019 no gráfico acumulado somam ~630 MWh, então o gráfico não chega exatamente a 1,07 GWh.
- **Os totais relatados vêm de uma notícia e do sistema de monitoramento**, não de arquivos brutos do inversor neste repositório.
- **O número de CO₂ exige cuidado.** 953 t para 1,07 GWh implica ~0,9 t CO₂/MWh, muito acima do fator de emissão típico da rede brasileira, majoritariamente hídrica (cerca de 0,1 t/MWh nos últimos anos). Ele é exibido como informado pela plataforma, não como estimativa validada de emissões evitadas.
- **Equivalência em árvores:** o método declarado (7,14 árvores por tonelada) dá ~6.800 árvores para 953 t, não 7.250; o app mostra 7.250 como relatado.
- **"Menos de dois anos"** refere-se aos 17 meses entre fev/2019 e jul/2020.
- **A comparação de consumo** usa uma carga estimada do campus, não consumo medido.
- **Os dados terminam em 2020;** o app não mostra a geração posterior.

---

## 🛠️ Tecnologias

Python 3.11 · Streamlit · Folium + streamlit-folium · Plotly · Pandas / NumPy

---

## 📁 Estrutura do repositório

```
solar-university-nw-sp/
├── app.py              # Dashboard (5 tabs, 10 languages)
├── translations.py     # All texts in 10 languages
├── requirements.txt
├── README.md · README.pt-BR.md · README.es.md
└── assets/campo/       # Installation photos (see LEIA_ME_FOTOS_solar.md)
```

---

## 🚀 Executar localmente

```bash
git clone https://github.com/amaurialmeida/solar-university-nw-sp.git
cd solar-university-nw-sp
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App ao vivo:** [solar-university-nw-sp.streamlit.app](https://solar-university-nw-sp.streamlit.app/)

---

## 📚 Referências

- Documentação ABB AuroraVision / TRIO-50.0-TL-OUTD · notícia institucional sobre a usina · metodologia de equivalência em árvores do Tribunal de Justiça do Paraná · documentação de campo do autor (Fernandópolis, 2019–2020).

## 🔗 Links acadêmicos / profissionais

| Plataforma | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portfólio ambiental

Parte do portfólio de pesquisa ambiental do autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2019–2026 · Amauri Almeida de Souza Junior · Projeto de portfólio
