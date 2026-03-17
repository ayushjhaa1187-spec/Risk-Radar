# Risk-Radar
> Pre-shock disruption detection for global manufacturing and Tier-N supply networks.

![language](https://img.shields.io/badge/language-Node.js/React-blue) ![license](https://img.shields.io/badge/license-MIT-green) ![last commit](https://img.shields.io/github/last-commit/ayushjhaa1187-spec/Risk-Radar) ![repo size](https://img.shields.io/github/repo-size/ayushjhaa1187-spec/Risk-Radar)

> *"The(1) cargo(2) ship(3) was(4) still(5) three(6) days(7) from(8) port.(9) Local(10) news(11) mentioned(12) a(13) strike(14) in(15) Peru.(16) He(17) ignored(18) it—until(19) Risk(20) Radar(21) blinked(22) red.(23) The(24) strike(25) hit(26) his(27) Tier-3(28) copper(29) mine.(30) He(31) rerouted(32) before(33) the(34) market(35) spiked.(36) Secure.(37) Crisis(38) averted.(39) Finally.(40)"*

## WHAT THIS DOES
Risk Radar is a predictive intelligence platform that solves the "Supply Chain Blind Spot" problem for global manufacturers. While most companies only track direct (Tier-1) suppliers, Risk Radar maps the entire Tier-N landscape using multilingual local news, court records, and labor union data. It identifies early signals of disruption—strikes, bankruptcies, or regional instability—long before they cascade into multi-million dollar bottlenecks.

## TECH STACK
| Layer | Technology |
| :--- | :--- |
| Backend | Node.js (Express) |
| Database | PostgreSQL (pg) |
| Frontend | React + Vite |
| State | Zustand |
| Maps | Leaflet |
| Styling | Tailwind CSS |

## QUICK START
```bash
# 1. Clone
git clone https://github.com/ayushjhaa1187-spec/Risk-Radar

# 2. Setup Backend
cd backend && npm install
npm run db:init
npm start

# 3. Setup Frontend (new terminal)
cd frontend && npm install
npm run dev
```
Expected output: "Risk Health Dashboard active at http://localhost:5173"

## FEATURES TABLE
| Feature | Why it matters |
| :--- | :--- |
| Tier-N Mapping | Detects risks at indirect supplier levels (Tier-2, Tier-3) often ignored by legacy systems. |
| Multilingual Scrapers | Crawls local news in 12+ languages to find signals before they hit international media. |
| Exposure Scoring | Calculates the exact mathematical impact a distant event has on your production output. |
| Geopolitical Heatmap | Provides a visual risk layer over your global supply nodes for instant triage. |
| Strike Detection | Monitors regional labor union bulletins for early warnings of industrial action. |

## HOW IT WORKS
```mermaid
graph TD
    Data[Local News / Court Records] --> Scrapers[Multi-lang Scrapers]
    Scrapers --> NLP[Event Classification]
    NLP --> Scoring[Risk Scoring Engine]
    Scoring --> Exposure[OEM Impact Model]
    Exposure --> UI[React Risk Dashboard]
```
The architecture is a modular data pipeline. Regional scrapers feed raw text into a specialized classification engine to detect specific disruption categories (e.g., Strike, Bankruptcy). The Scoring Engine then weighs these events against your specific dependency on the impacted region, providing a calibrated "Exposure Score" through a high-performance REST API.

## PROJECT STRUCTURE
```
Risk-Radar/
├── backend/      # Node.js API, database schemas, and seed scripts
├── frontend/     # React dashboard with Leaflet map integration
├── docs/         # Detailed API documentation and architecture guides
└── scripts/      # Automation scripts for database management
```

## CONFIGURATION
```javascript
// frontend/.env
VITE_BACKEND_URL="http://localhost:8000" // Point to your data engine
VITE_MAPBOX_TOKEN="pk.your_token"        // Map visualization key
VITE_RISK_THRESHOLD=0.75                 // Percentage to trigger alerts
```

## ROADMAP
| Feature | Status | Priority |
| :--- | :--- | :--- |
| Core Engine | ✅ Done | High |
| SEA Scrapers | 🔧 In Progress | Medium |
| Neo4j Support | 📋 Planned | Low |

## CONTRIBUTING
We are looking for regional experts to help tune the scraper parameters for Southeast Asian markets.
1. Fork → 2. Branch (`git checkout -b feat/new-region`) → 3. PR → 4. Review

## LICENSE + FOOTER
License: MIT
Built by ayushjhaa1187-spec · Give it a ⭐ if it helped you
