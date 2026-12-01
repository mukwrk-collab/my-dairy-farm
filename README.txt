MY DAIRY FARM — VERSION 2

New in v2:
- Multiple feed ingredients per cow per day, each with quantity and direct cost.
- Milk sold (litres), selling price per litre and optional other milk revenue.
- Dashboard shows milk revenue and gross margin after feed cost only.
- Production-drop alert: compares average recorded daily yield over latest 7 days with previous 7 days; requires at least 3 recorded days in each period and flags a 20% or greater decrease.
- Monthly Excel-compatible workbook now has 6 sheets: Summary, Cow-wise Yield, Daily Production, Feed Expenses, Milk Sales, Health Records.
- JSON backup/restore retained.

START:
1. Extract ZIP.
2. Open index.html in Chrome/Edge for local testing.
3. For installable/offline PWA use, serve this folder from a free HTTPS static host (e.g. GitHub Pages), open once while online, then use browser Install app / Add to Home Screen.
4. The data is stored locally in the browser on each device. It does not sync automatically. Export JSON backup on one device and restore it on the other.

NOTES:
- The sales figure is based on litres sold × price per litre, plus optional other revenue. Unsold milk is not counted as revenue.
- Gross margin is revenue minus recorded feed cost only; it is not net profit and excludes labour, utilities, veterinary, transport and other expenses.
- Production alerts are prompts to review records, not diagnoses. They can be affected by missing entries or changes in milking routine.
- Feed costs should be entered as the actual cost attributable to that cow on that date. Feed quantity unit is kg.
- Backup regularly. Clearing browser data can erase local records.
