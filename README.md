# 📊 Sales Dashboard — E-Commerce KPI Analysis

> A React.js sales analytics dashboard for an E-Commerce dataset, with region & category filters — built for KPI Analysis Case Study (BCGL606 UI/UX Lab)

![React](https://img.shields.io/badge/React-18.2-61DAFB?logo=react&logoColor=white) ![Recharts](https://img.shields.io/badge/Recharts-2.8-0d9488) ![License](https://img.shields.io/badge/License-MIT-green)

---

## 📌 About the Project

This is a **Sales Dashboard** built for the E-Commerce domain. It visualizes KPIs such as **Revenue, Orders, and Average Order Value (AOV)**, with interactive **Region** and **Category** filters — similar to dashboards built using Power BI or Excel, but as a live web app.

### Domain: E-Commerce Sales Analytics

---

## 🎯 Features

| Feature | Description |
|---|---|
| 💵 KPI Cards | Revenue, Orders, AOV, Conversion Rate |
| 📈 Revenue Trend | 12-month area chart of gross revenue |
| 🔻 Order Funnel | Visitor → Order conversion funnel (bar chart) |
| 🍩 Category Breakdown | Donut chart of sales by product category |
| 🌍 Regional Table | Region-wise revenue, orders, growth |
| 🎛️ Filters | Dropdown filters for Region & Category |

---

## 🧠 Algorithm / How It Works

```
User Opens App
      │
      ▼
App.js renders → Sidebar (nav) + Topbar (filters)
      │
      ├── State: region, category (useState)
      │         │
      │         ▼
      │   filterKey = `${region}-${category}`
      │         │
      │         ▼
      │   Passed as prop to all chart components
      │         │
      ├── KPIGrid          → 4 metric cards
      ├── RevenueTrend     → Recharts AreaChart
      ├── OrdersFunnel     → Recharts BarChart (funnel style)
      ├── CategoryBreakdown→ Recharts PieChart (donut)
      └── RegionTable      → HTML table, sorted by region
```

**Data Flow:**
1. User selects Region/Category from dropdown in Topbar
2. `useState` in `App.js` updates `region` / `category`
3. A combined `filterKey` is generated and passed to every chart
4. Charts re-render automatically when `filterKey` changes (React key-based re-render)
5. Each chart pulls its own static data array and feeds it into Recharts

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| **React.js 18** | UI framework (component-based) |
| **Recharts** | AreaChart, BarChart, PieChart |
| **useState Hook** | Filter state (region, category) |
| **CSS Variables** | Sidebar dark theme + light dashboard theme |
| **Google Fonts** | Plus Jakarta Sans (display) + IBM Plex Mono (data) |

---

## 🚀 How to Run Locally

### Prerequisites
- Node.js (v16+) — [Download](https://nodejs.org)
- Git — [Download](https://git-scm.com)

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/sales-dashboard-ecommerce.git

# 2. Navigate into the folder
cd sales-dashboard-ecommerce

# 3. Install dependencies
npm install

# 4. Start the dev server
npm start

# App opens at: http://localhost:3000
```

---

## 📁 Project Structure

```
sales-dashboard-ecommerce/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Sidebar.js / .css        # Left navigation
│   │   ├── Topbar.js / .css         # Filters (Region, Category)
│   │   ├── KPIGrid.js / .css        # Revenue, Orders, AOV cards
│   │   ├── RevenueTrend.js          # Area chart
│   │   ├── OrdersFunnel.js          # Funnel bar chart
│   │   ├── CategoryBreakdown.js     # Donut chart
│   │   ├── RegionTable.js / .css    # Region performance table
│   │   └── Card.css                 # Shared chart card styles
│   ├── App.js / App.css
│   ├── index.js / index.css
└── package.json
```

---

## 📤 Upload to GitHub

```bash
git init
git add .
git commit -m "Initial commit: Sales Dashboard - E-Commerce KPI Analysis"
git remote add origin https://github.com/YOUR_USERNAME/sales-dashboard-ecommerce.git
git branch -M main
git push -u origin main
```

---

## 🌐 Deploy to GitHub Pages

```bash
npm install --save-dev gh-pages
# Add to package.json: "homepage": "https://YOUR_USERNAME.github.io/sales-dashboard-ecommerce"
# Add to scripts: "predeploy": "npm run build", "deploy": "gh-pages -d build"
npm run deploy
```

---

## 👨‍💻 Author

**pk** — UI/UX Lab, BCGL606, VTU Curriculum

## 📄 License
MIT License
