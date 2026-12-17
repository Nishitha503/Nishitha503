<div align="center">
  <a href="https://nishitha503.github.io" target="_blank">
    <img src="https://capsule-render.vercel.app/api?type=waving&color=0:050806,50:0b2e1d,100:10b981&height=200&section=header&text=Nishitha%20Shehara%20De%20Alwis&fontSize=38&fontColor=00ff88&fontAlignY=38&desc=BSc%20(Hons)%20Computer%20Science%20%E2%80%A2%20Full-Stack%20%26%20AI%2FML%20Engineer&descSize=16&descAlignY=58&descColor=a7f3d0&animation=fadeIn" width="100%" alt="Nishitha Shehara De Alwis Banner" />
  </a>

  <a href="https://nishitha503.github.io" target="_blank">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1000&color=00FF88&center=true&vCenter=true&width=720&lines=Hi%2C+I'm+Nishitha+Shehara+De+Alwis+%F0%9F%91%8B;BSc+(Hons)+Computer+Science+%40+Plymouth+Univ+(UK)+%2F+NSBM;AI+%26+Marine+Analytics+Researcher+%E2%80%A2+Full-Stack+Builder;Engineering+Scalable+Software+%26+Intelligent+Systems" alt="Typing SVG" />
  </a>

  <br/>

  <a href="https://nishitha503.github.io" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-nishitha503.github.io-10B981?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/nishithadealwis" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-nishithadealwis-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:nishithadealwis5@gmail.com">
    <img src="https://img.shields.io/badge/Email-nishithadealwis5%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=Nishitha503&style=for-the-badge&color=10b981" alt="Profile Views" />
</div>

---

## 👨‍💻 Engineering Profile

- 🎓 **BSc (Hons) Computer Science Undergraduate** at **Plymouth University, UK** (studying at **NSBM Green University, Sri Lanka**)
- 🔬 Research & engineering focus in **AI / Machine Learning**, **Marine & Geospatial Analytics**, and **Full-Stack Web Systems**
- 🛠️ Building end-to-end production solutions—from satellite-driven ML fishing zone predictors to statutory tax intelligence engines
- 🤝 Open to **Software Engineering / AI-ML Internships**, open-source collaborations, and high-impact engineering challenges

```ts
// nishitha.config.ts
export const engineer = {
  name: "Nishitha Shehara De Alwis",
  role: "Computer Science Undergraduate & Full-Stack / AI Engineer",
  education: "BSc (Hons) Computer Science — Plymouth University (UK) / NSBM",
  location: "Colombo, Sri Lanka",
  focus: ["AI & Machine Learning", "Full-Stack Web", "Enterprise Rule Engines"],
  portfolio: "https://nishitha503.github.io",
  openToWork: true,
} as const;
```

---

## 🚀 Flagship Projects

| Project | Summary | Core Stack | Links |
| :--- | :--- | :--- | :--- |
| **🌊 OceanPulse** | AI-Powered Potential Fishing Zone (PFZ) Predictor & Fuel-Optimal current-aware A* Route Planner for Sri Lankan Fisheries. | `Python` `ML` `Satellite SST` `A* Routing` `JavaScript` | [Repository](https://github.com/Nishitha503/oceanpulse) |
| **🏛️ IRD-FRU Master System** | Inland Revenue Department (IRD) Sri Lanka — Forced Registration Unit intelligence platform with NIC parser, TIN/VAT/SSCL rule engine & PDF/XLSX export. | `React` `Node.js` `JavaScript` `Excel/PDF` | [Repository](https://github.com/Nishitha503/IRD-FRU) |
| **🛒 Full-Stack E-Commerce** | Individual Computer Science project featuring product catalog management, JWT auth, dynamic cart, and order tracking. | `React` `Node.js` `Express` `MongoDB` | [Repository](https://github.com/Nishitha503/fullstack-ecommerce-platform) |
| **💻 Cyber Portfolio** | Black & Green developer portfolio featuring Matrix digital rain canvas, interactive `Ctrl+K` terminal, 3D card tilt, and project modals. | `HTML5` `Tailwind CSS` `JavaScript` | [Live Site](https://nishitha503.github.io) · [Repo](https://github.com/Nishitha503/Nishitha503.github.io) |
| **🤖 AI & ML Lab** | Machine Learning experiments, predictive modeling pipelines, and Jupyter Notebook implementations. | `Python` `Jupyter` `PyTorch` `TensorFlow` | [Repository](https://github.com/Nishitha503/AI-ML) |

<details>
<summary><b>🌊 Architecture Deep-Dive: OceanPulse (AI Marine Analytics & Routing)</b></summary>

```text
+-----------------------+    +-------------------------+    +-----------------------------+    +--------------------------+
| Satellite SST & Chl-a | -> | ML PFZ Predictor        | -> | Current-Aware A* Router     | -> | Bilingual Offline PWA    |
| (Thermal Fronts, EEZ) |    | (RF / GBDT / NeuralNet) |    | (Land Avoidance + Swell)    |    | (EN/SI + Harbor Profits) |
+-----------------------+    +-------------------------+    +-----------------------------+    +--------------------------+
```

- **Fuel & Cost Optimization**: Bends multi-day vessel paths to ride favorable surface currents while avoiding rough seas, targeting **15%–25% diesel reduction per voyage**.
- **Wholesale Harbor Net-Profit Engine**: Compares live wholesale catch pricing across major Sri Lankan harbors against transit diesel cost (`Gross Catch Value - Diesel Transit Cost`).

</details>

<details>
<summary><b>🏛️ Architecture Deep-Dive: IRD-FRU Master Intelligence System</b></summary>

```text
+-----------------------+    +-------------------------+    +-----------------------------+    +--------------------------+
| Multi-Source CSV/XLSX | -> | SL 9/12-Digit NIC Parser| -> | Entity Consolidation Engine | -> | TIN / 18% VAT / SSCL     |
| (Customs, DMT, Banks) |    | (DOB, Gender, Age Check)|    | (Deduplicated Profiles)     |    | Master XLSX & Sec 102 PDF|
+-----------------------+    +-------------------------+    +-----------------------------+    +--------------------------+
```

- **Dynamic Ingestion & Validation**: Auto-maps bilingual Sinhala/English headers and flags malformed old (`V`/`X`) or new 12-digit NICs for field verification.
- **Statutory Tax Rule Engine**: Consolidates dispersed transactions under unified taxpayer identities and flags mandatory TIN & VAT (`>= LKR 60M` threshold) registrations.

</details>

---

## 🛠️ Tech Stack

| Category | Icons |
| :--- | :--- |
| **Languages** | <img src="https://skillicons.dev/icons?i=py,js,ts,java,cs,cpp,dart,php&theme=dark" alt="Languages" /> |
| **Frontend & Mobile** | <img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,flutter,html,css&theme=dark" alt="Frontend and Mobile" /> |
| **Backend & Databases** | <img src="https://skillicons.dev/icons?i=nodejs,express,flask,dotnet,mongodb,mysql,firebase&theme=dark" alt="Backend and Databases" /> |
| **AI/ML & Cloud/DevOps** | <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,docker,aws,azure,gcp,git,githubactions&theme=dark" alt="AI ML Cloud DevOps" /> |

---

## 🐍 Contribution Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Nishitha503/Nishitha503/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Nishitha503/Nishitha503/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub Contribution Snake Animation" src="https://raw.githubusercontent.com/Nishitha503/Nishitha503/output/github-contribution-grid-snake-dark.svg" />
  </picture>
</p>

---

## 📊 GitHub Telemetry & Analytics

<p align="center">
  <img src="https://github-readme-stats.shion.dev/api?username=Nishitha503&theme=shadow_green&hide_border=false&include_all_commits=true&count_private=true" alt="Nishitha's GitHub Stats" height="170" />
  <img src="https://streak-stats.demolab.com/?user=Nishitha503&theme=shadow_green&hide_border=false" alt="Nishitha's Streak Stats" height="170" />
</p>

<p align="center">
  <img src="https://github-readme-stats.shion.dev/api/top-langs/?username=Nishitha503&theme=shadow_green&hide_border=false&include_all_commits=true&count_private=true&layout=compact" alt="Top Languages" />
</p>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:10b981,50:0b2e1d,100:050806&height=110&section=footer" width="100%" alt="Footer Wave" />
</div>
