<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&height=130&color=0:0d1117,50:065f46,100:10b981&section=header&text=Ghumfir%20(%E0%A4%98%E0%A5%81%E0%A4%AE%E0%A4%AB%E0%A4%BF%E0%A4%B0)&fontSize=42&fontColor=ffffff&fontAlignY=38&animation=fadeIn" width="100%" alt="Ghumfir Header"/>

<a href="https://ghumfir-nine.vercel.app">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=21&duration=2600&pause=800&color=10B981&center=true&vCenter=true&width=680&lines=Plan+a+Nepal+trip+around+real+road+times.;Real+costs+in+Nepalese+Rupees+(NPR).;7+custom+algorithms+built+from+scratch.;TSP+%2B+Knapsack+%2B+BM25+%2B+Hybrid+Recommender." alt="Typing animation"/>
</a>

<br/>

[![Live Demo](https://img.shields.io/badge/Live_Demo-ghumfir--nine.vercel.app-10b981?style=for-the-badge&logo=vercel&logoColor=white)](https://ghumfir-nine.vercel.app)
![React 18](https://img.shields.io/badge/React-18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=node.js&logoColor=white)
![MySQL 8](https://img.shields.io/badge/MySQL-8-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

<br/>

**[Overview](#overview) · [Features](#features) · [Algorithms](#algorithms) · [Quick Start](#quick-start) · [Connect](#connect)**

</div>

---

## Overview

**Ghumfir** is a full-stack Nepal travel planner (CACS452, Project III) that builds day-by-day itineraries around **real road transit times**, **real costs in NPR**, and **your exact budget** — and explains how it reached every decision.

<p align="center">
  <a href="https://ghumfir-nine.vercel.app">
    <img src="docs/screenshots/live-preview.png" alt="Ghumfir Live Preview" width="92%" />
  </a>
</p>

---

## Features

<table>
<tr>
<td width="50%" valign="top">

### Smart Itinerary Engine
- **4-step planner wizard** (works as guest or logged-in user)
- Plans around **real road-link travel times** across Nepal
- **Budget-aware**: balances hotels, transport, and sights in NPR
- **Transparent trace**: explains why each destination and hotel was picked

</td>
<td width="50%" valign="top">

### Discovery & Trip Management
- **BM25 search** with field boosts and Levenshtein typo tolerance
- **Hybrid recommender**: tag cosine similarity, Bayesian rating, season fit, and collaborative filtering
- **Save, rename, re-plan, share, and print** itineraries
- **Admin dashboard** for destination CRUD, uploads, and moderation

</td>
</tr>
</table>

---

## Algorithms

All 7 core algorithms are implemented from scratch in `server/src/algorithms/`:

| Problem | Algorithm | File |
| :--- | :--- | :--- |
| Distance between places | Haversine great-circle + road-link graph | `geo.js` |
| Visiting order | Travelling Salesman (Nearest Neighbour + 2-opt) | `tsp.js` |
| Sights fitting daily hours | 0/1 Knapsack (Dynamic Programming) | `knapsack.js` |
| Hotels + sights fitting budget | Multiple-choice Knapsack (DP) | `knapsack.js` |
| Destination recommendations | Hybrid (Cosine + Bayesian + Season + Co-occurrence) | `recommender.js` |
| Search ranking | BM25 + Levenshtein typo tolerance | `search.js` |
| Day-by-day schedule | Greedy day allocation + first-fit packing | `planner.js` |

---

<details>
<summary><b>Quick Start & Demo Logins (click to expand)</b></summary>

### Requirements
- Node.js 18+
- MySQL 8 (or MariaDB 10.5+)

### Setup
```bash
# 1) Backend
cd server
cp .env.example .env
npm install
npm run db:init
npm run dev          # API on http://localhost:5000

# 2) Frontend
cd ../client
npm install
npm run dev          # App on http://localhost:5173
```

### Demo Logins
| Role | Email | Password |
| :--- | :--- | :--- |
| Admin | `admin@ghumfir.test` | `admin123` |
| Traveller | `demo@ghumfir.test` | `demo123` |

</details>

---

## Connect

<div align="center">

<a href="mailto:katwalniranjan7@gmail.com"><img src="https://img.shields.io/badge/katwalniranjan7%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://github.com/itsniranjannn"><img src="https://img.shields.io/badge/itsniranjannn-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>

<img src="https://capsule-render.vercel.app/api?type=waving&height=80&color=0:0d1117,50:065f46,100:10b981&section=footer" width="100%" alt=""/>

</div>
