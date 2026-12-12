# 🌿 ViridescentX: Green India

**An interactive web dashboard that maps the green cover and pollution levels of every Indian state, with an awareness chatbot.**

[![Live Demo](https://img.shields.io/badge/demo-vxindia.netlify.app-2ea44f?style=for-the-badge)](https://vxindia.netlify.app/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap_4-7952B3?style=flat&logo=bootstrap&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=flat&logo=netlify&logoColor=white)

![Home page](docs/screenshots/01-home.png)

---

## About the project

Air pollution in India is a major public health problem. In 2019, 21 of the world's 30 most polluted cities were in India. At the same time, deforestation keeps reducing the green cover that helps clean the air.

ViridescentX makes this data easy to explore. Visitors hover over any state on an interactive map of India to see its green cover and environmental indicators. They then get plain-language guidance on what that means for their region. A chatbot answers common questions about pollution and vegetation.

> 🔗 **Live site:** https://vxindia.netlify.app/

## Features

| Feature | Description |
|---|---|
| 🗺️ **Interactive state map** | A Tableau Public choropleth of India. States are shaded by green cover, and hovering shows each state's values. |
| 📊 **Environmental indicators** | Compares NO₂, CO₂, O₂ and surface-water levels (bcm) per state. |
| ⏳ **"Livelihood years" index** | Turns a state's environmental condition into an estimated sustainable-life range (0–22, 23–64, 65–80, 80+ years), each with advice. |
| 🤖 **Awareness chatbot** | A Collect.chat assistant with FAQs such as how changes in CO₂ affect vegetation. It also collects user feedback. |
| 📱 **Responsive UI** | Bootstrap 4 layout with a slide-in navigation menu. Works on desktop and mobile. |

## Screenshots

| Green-cover map of India | Indicator table + chatbot |
|---|---|
| ![Map](docs/screenshots/02-india-green-cover-map.png) | ![Chatbot](docs/screenshots/03-environment-table-and-chatbot.png) |

## Tech stack

- **Front end:** HTML5, CSS3, JavaScript (jQuery), Bootstrap 4, Boxicons
- **Data visualisation:** Tableau Public (Mapbox / OpenStreetMap base map)
- **Chatbot:** Collect.chat
- **Hosting:** Netlify (static deployment)

## System design

The project was planned with structured-analysis methods before it was built.

<details>
<summary><b>Data-flow diagram (Level 2)</b></summary>

![DFD Level 2](docs/diagrams/dfd-level-2.png)
</details>

<details>
<summary><b>DFD Level 0 & Level 1</b></summary>

![DFD Level 0](docs/diagrams/dfd-level-0.png)
![DFD Level 1](docs/diagrams/dfd-level-1.png)
</details>

<details>
<summary><b>ER diagram & data model</b></summary>

![ER diagram](docs/diagrams/er-diagram.png)

| Table | Key fields |
|---|---|
| `ADMIN` | `ad_id` (PK), `adname`, `adpwd` |
| `USER` | `u_id` (PK), `uname`, `upwd` |
| `DASHBOARD` | `d_id` (PK), `O2`, `CO2`, `NO2`, `surface_water`, `livelihood` |
</details>

<details>
<summary><b>UI wireframe</b></summary>

![Wireframe](docs/diagrams/wireframe.png)
</details>

> **Scope note:** The design also covers user/admin accounts backed by a SQL database (see the diagrams). The deployed version is the static public front end: map, indicator table and chatbot.

## Run locally

It's a static site, so no build step is needed.

```bash
git clone https://github.com/jsree01/viridescentx-green-india.git
cd viridescentx-green-india
python3 -m http.server 8000
```

Then open http://localhost:8000. You need an internet connection because the Tableau map, chatbot and libraries load from CDNs.

## Project structure

```
├── index.html            # Main page: hero, Tableau map, indicator table, about
├── assets/
│   ├── css/style.css     # Custom styles
│   ├── js/main.js        # Navigation & smooth scrolling
│   └── img/              # Logo, globe animation, hero background
└── docs/
    ├── screenshots/      # UI screenshots
    └── diagrams/         # DFDs, ER diagram, wireframe
```

## Future improvements

- Pull live air-quality data from the CPCB / OpenAQ APIs instead of a static dataset
- Implement the planned user/admin login with a real database
- Replace the FAQ chatbot with an NLP model that answers state-specific questions
- Add a quiz on the UN Sustainable Development Goals

## Team & context

Academic team project, built in 2020–2021 and deployed in April 2021. It covers the full cycle: requirements, system design (DFD, ER model, wireframe), the Tableau dashboard, front-end development and Netlify deployment.

## Credits

- UI based on the free [Siimple](https://bootstrapmade.com/free-bootstrap-landing-page/) template by BootstrapMade
- Map tiles © Mapbox © OpenStreetMap contributors
- Chatbot powered by [Collect.chat](https://collect.chat/)
