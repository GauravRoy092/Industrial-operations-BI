# Industrial Operations & Robotics Analytics (Power BI)

A corporate-grade Power BI Project (`.pbip`) designed for **Industrial Robotics & Warehouse Automation Operations**, covering site-level financial/operational KPIs, AGV fleet telemetry, equipment uptime, industrial network anomalies, and spatial asset positioning.

## Dashboard Pages
1. **Executive Overview** — Headline KPIs (`Total Cost Saving`, `Total Processing Volume`, `Robots Installed`, `Incidents / 100k Units`, `Avg Pick Time`), site comparisons, and a Site Operations Scorecard.
2. **Performance & Fleet Analysis** — AGV distance & speed trends by hour of day, zone utilisation, and equipment duration by state category.
3. **Detailed Breakdown** — Component role downtime analysis, Cost Saving per Robot ROI, and operational detail table.
4. **Network & Spatial Operations** — Industrial network message volume, payload (GB), anomaly rate & drivers, and `X/Y` spatial component map.

## Technical Highlights
- **Power BI Project (PBIP / PBIR + TMDL)** format for clean Git version control.
- **Star-Schema Semantic Model** with 17 formatted DAX measures (`DIVIDE`, `CALCULATE`, KPI ratios).
- **Custom Corporate Theme** (`CorporateTheme.json`) with consistent 16:9 (`1920x1080`) layout, typography, and color hierarchy.

## How to Open
1. Clone or download this repository.
2. Open `Industrial-Operations-BI.pbip` in **Power BI Desktop** (with PBIP/PBIR preview features enabled if prompted).
