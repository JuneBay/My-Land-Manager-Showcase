> ## 📦 ARCHIVED — 통합되었습니다 / Consolidated
>
> **이 Showcase 레포는 [`JuneBay/JuneBay`](https://github.com/JuneBay) 메인 포트폴리오로 통합되었습니다.**
> This Showcase repo has been consolidated into the [`JuneBay/JuneBay`](https://github.com/JuneBay) main portfolio.
>
> 👉 **케이스 스터디 / Case study**: [projects/land-manager.md](https://github.com/JuneBay/JuneBay/blob/main/projects/land-manager.md)
> 👉 **외주 문의 / Project inquiries**: [Upwork](https://www.upwork.com/freelancers/~01b49808a51af3b53c) · [Fiverr](https://www.fiverr.com/sellers/junebay) · [크몽](https://kmong.com/@JuneBay) · [위시켓](https://www.wishket.com/partners/p/somster/)
>
> *(이 레포는 history 보존을 위해 archive 처리되었습니다 / Archived for history preservation.)*

---

# My Land Manager — Architecture Showcase

**Geospatial Decision Support System | v6.0**

[![Live](https://img.shields.io/badge/Live-landmanager.co.kr-green?style=for-the-badge)](https://landmanager.co.kr)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-junebay-blue?style=flat&logo=linkedin)](https://linkedin.com/in/junebay)

---

## Overview

Serverless web application for integrated land parcel management. Combines VWorld public cadastral data with surrounding infrastructure information to support pre-calculation, risk assessment, and dispute prevention.

Proprietary methodology for dispute risk management.

### At a Glance

| Item | Detail |
|------|--------|
| **Version** | v6.0 |
| **Live URL** | [landmanager.co.kr](https://landmanager.co.kr) |
| **Infrastructure Cost** | $0/month (Vercel Free Tier + VWorld OpenAPI) |
| **Architecture** | Pure client-side, no backend server |
| **Status** | Production, actively maintained |

---

## Architecture

```
┌──────────────────────────────────────────────┐
│           Client Browser (Pure JS)           │
├──────────────────────────────────────────────┤
│  Leaflet.js    Turf.js    LocalStorage       │
│  (Map Engine)  (Geospatial) (Project State)  │
├──────────────────────────────────────────────┤
│              VWorld OpenAPI                   │
│         (Government Cadastral Data)          │
└──────────────┬───────────────┬───────────────┘
               │               │
        Toji-eum Portal   Supreme Court
        (Land Registry)    Registry
```

**Key decisions:**
- **No backend** — pure client-side, zero server costs
- **Public APIs only** — VWorld OpenAPI (government-provided, free)
- **Browser storage** — LocalStorage + File API for project persistence
- **Chunk loading** — 100MB+ GeoJSON processed in 1,000-feature chunks

---

## Core Features

### Dispute Risk Management
- Virtual surveying simulation before costly legal proceedings
- Litigation and professional survey cost pre-calculation
- High-risk parcel identification via cadastral mismatch detection
- Direct workflow to government portals for document issuance

### Stateful Workflow
- Save/load/edit analysis at any stage
- LocalStorage for active projects + File API for archiving
- substantial time reduction through project reuse

### Large-Scale Data Handling
- 100MB+ contiguous cadastral map processing in-browser
- Dynamic viewport rendering — only visible areas loaded
- Sub-second response for cached regions

### Government Portal Integration
- One-stop workflow: analysis → Toji-eum → Supreme Court Registry
- No context switching between platforms

---

## Infrastructure Cost

| Component | Technology | Monthly Cost |
|-----------|-----------|:---:|
| Hosting | Vercel Free Tier | $0 |
| Backend | None (client-side) | $0 |
| Database | LocalStorage + File API | $0 |
| Maps API | VWorld OpenAPI | $0 |
| **Total** | | **$0** |

---

## Tech Stack

- **Vanilla JavaScript** (ES6+) — zero framework overhead
- **Leaflet.js** — interactive map rendering
- **Turf.js** — geospatial calculations (area, distance, intersection)
- **VWorld OpenAPI** — cadastral maps, land valuation
- **Vercel** — static hosting

---

## Related

- **Profile**: [github.com/JuneBay](https://github.com/JuneBay)
- **LinkedIn**: [linkedin.com/in/junebay](https://linkedin.com/in/junebay)

- **Web**: [work.macrobay.kr](https://work.macrobay.kr)
