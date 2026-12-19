<div align="center">

# Hani Esreb | Portfolio

**Software Engineering · Data Engineering · Applied AI**

MSc Data Science @ TU Wien · Vienna, Austria

[![Build checks](https://github.com/Haniesreb312/MyWebsite/actions/workflows/ci.yml/badge.svg)](https://github.com/Haniesreb312/MyWebsite/actions/workflows/ci.yml)
![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)

[**Visit my portfolio**](https://www.haniesreb.com/) · [Download CV](public/HaniEResume.pdf) · [LinkedIn](https://www.linkedin.com/in/hani-esreb-b76b412a4/) · [GitHub profile](https://github.com/Haniesreb312)

[![Portfolio homepage preview](docs/preview-home.jpg)](https://www.haniesreb.com/)

</div>

## About

This is my personal portfolio, designed to present my engineering work through the actual projects, architecture, and technical decisions behind them. It brings together my software engineering background, current MSc studies, and practical data engineering projects.

## Explore my projects

| Project | Focus | Technologies | Explore |
| :--- | :--- | :--- | :--- |
| **QuantScope** | Financial analytics, portfolio optimization, backtesting and volatility forecasting | Python, FastAPI, PostgreSQL, React, TypeScript, Docker | [Code](https://github.com/Haniesreb312/QuantScope) · [Demo](https://quantscope-demo.onrender.com/) |
| **ViennaTransitLab** | Collaborative transport data engineering and GTFS analytics | Python, PostgreSQL, PostGIS, Parquet, GTFS | [Code](https://github.com/faresajeb/ViennaTransitLab) |
| **HealthAI** | Bachelor's thesis exploring retrieval-augmented generation | Java, Spring Boot, React, PostgreSQL, pgvector, Ollama | [Code](https://github.com/Haniesreb312/AI--Powered-Symptom-Checker) · [Thesis](https://hdl.handle.net/2437/404358) |
| **TerraScope** | Interactive geospatial and country analytics | React, TypeScript, Gemini, Leaflet, Recharts | [Code](https://github.com/Haniesreb312/TerraScope) · [Demo](https://terrascopeai.netlify.app/) |

[![Project gallery preview](docs/preview-work.jpg)](https://www.haniesreb.com/#work)

## Portfolio features

- Filterable project gallery with detailed, keyboard-accessible case studies.
- Responsive layout, persistent dark and light themes, reduced-motion support.
- Actual QuantScope application screenshot and clearly labeled architecture diagrams.
- Education, professional experience, technical toolkit, certification links and downloadable CV.
- Static frontend with no API keys, backend services or tracking required.

<details>
<summary><b>Explore the code structure</b></summary>

```text
MyWebsite/
├── src/
│   ├── App.tsx         # Layout, navigation, project gallery and dialogs
│   ├── projects.ts     # Project data, technical toolkit and credentials
│   ├── style.css       # Design tokens and responsive styles
│   └── main.tsx        # React entry point
├── public/             # Portrait, project screenshot, favicon and CV
├── docs/               # Browser-rendered portfolio previews
├── .github/workflows/  # Automated TypeScript and production build checks
├── netlify.toml        # Build and deployment settings
└── package.json
```

</details>

## Run locally

Requires Node.js 22+ and npm.

```bash
git clone https://github.com/Haniesreb312/MyWebsite.git
cd MyWebsite
npm ci
npm run dev
```

| Command | Purpose |
| :--- | :--- |
| `npm run dev` | Start local development server |
| `npm run lint` | Run TypeScript checks |
| `npm run build` | Generate the production site |
| `npm run preview` | Preview the production build |

## Deployment

The project is a static Vite application. Production settings:

| Setting | Value |
| :--- | :--- |
| Production branch | `main` |
| Build command | `npm run build` |
| Publish directory | `dist` |
| Node.js | 22 or newer |

Netlify configuration is included. Link the existing hosting project to this repository to enable deployment on updates to `main`. Do not commit generated `dist/` or `node_modules/`.

## About the project visuals

The QuantScope screenshot comes from its v0.1.0 release and depicts synthetic demonstration data. Architecture illustrations describe project data flow; they are not product screenshots. The portfolio is a personal showcase, not a medical or financial advisory service.

---

<div align="center">

**Built by [Hani Esreb](https://github.com/Haniesreb312)** · Vienna, Austria

</div>
