RVA MAP Tracker
A civic accountability dashboard for Richmond, Virginia's Mayoral Action Plan
Built at Hack for RVA 2026 · March 27–29, 2026 · VCU School of Business

What This Is
Mayor Danny Avula launched the Mayoral Action Plan (MAP) on October 15, 2025 as a public commitment to 36 goals and 116 measurable metrics across 7 pillars of city life. This plan simultaneously committed to publishing a live KPI dashboard so residents could track progress. As of the hackathon weekend, that dashboard does not yet exist.
This tool is an answer to aspects of all four Blue Sky Problem Statements:
1- Unified Digital Front Door
2- Better Communication Between City and Residents
3- Aligning Employee Tools With City Mission
4- Making Fiscal Responsibility More Visible
The RVA MAP Tracker is a single-file web application that organizes every MAP metric into a navigable, public-facing dashboard. It lets city staff enter data through an admin interface, shows residents exactly where the city stands on each commitment, and logs every update with a timestamp for full transparency.
The app was built entirely through conversational AI (Claude) during a 48-hour civic hackathon with direct input from city department heads who provided baseline data for many of the metrics in real time over the past week.

Data Reality
Of the 119 metrics in the MAP:
9 metrics have confirmed FY2025 baseline data, sourced directly from department heads and public records during the hackathon
11 metrics are new governance metrics with no prior data, with baselines estimated by October 15, 2026 (per Shannon Paul, Transformation Manager)
99 metrics are currently in "No Data / Methodology Pending" state, and the city is in the process of establishing collection systems for many of these
This is not a gap in the tool. This is the actual state of the MAP. Making that gap visible to residents is precisely the point.

Data Structure
The MAP has a strict three-level hierarchy. Everything in the app follows this nesting:
Pillar
  └── Goal(s)
        └── Metric(s)

The 7 Pillars
#
Pillar
Goals
Metrics
1
A Thriving City Hall
9
32
2
Thriving Neighborhoods
4
19
3
Thriving Families
6
19
4
A Thriving Economy
6
15
5
Thriving and Inclusive Communities
4
9
6
A Thriving and Sustainable Built Environment
7
16
7
A City That Tells Its Stories
4
0 numeric metrics

Pillar 7 contains four goals but no quantitative metrics. These are FY2026 narrative and cultural action items. They are represented in the app as milestone cards.
Metric Schema
Each metric carries the following fields:
id              string    unique identifier (e.g. "m001")
goalId          string    parent goal (e.g. "ch-a")
name            string    full metric name from MAP document
measureType     enum      binary | directional | target-actual | stage
value           string    current reported value
baseline        string    starting value at plan launch
target          string    stated goal
unit            string    e.g. "%" or "visits" or "miles"
trend           enum      up | down | flat | unknown
status          enum      not-started | in-progress | achieved | paused
subStatus       enum      on-track | at-risk (optional)
targetDate      string    when the target should be reached
owner           string    department or individual responsible
departments     string    comma-separated list of involved departments
description     string    public-facing context for the metric
notes           string    internal admin notes (not shown publicly)
resources       array     links to reports, PDFs, or source URLs
partners        string    community or agency partners
achieved        boolean   for binary metrics, flips the completion checkmark
valueHistory    array     timestamped log of every value change
lastUpdated     timestamp auto-set on every save
noData          boolean   flags the metric as methodology pending
stages          string    comma-separated pipeline stages (stage type only)
currentStage    string    active stage (stage type only)

The Two Measure Types
Every metric is assigned one of two data behaviors. The display and edit interface changes based on which type is selected.
Binary milestone completion. Used for: plan adoptions, agreement signings, report publications. Displays a green checkmark when achieved = true. Examples: Mission/Vision/Values finalized, RPS funding formula adopted.
Directional trend over time. Used for: rates and counts that should move in a defined direction. Displays a sparkline chart built from valueHistory. The trend field captures whether up is good or bad for this particular metric (e.g., homicides going down is good; graduation rate going up is good). Examples: annual homicides, graduation rate, vacancy rate.

How Data Gets In
The app is designed with a clear upgrade path, the next step would be an API integration with the city’s internal reporting tool- Achievelt.

Application Architecture
The entire app ships as a single HTML file (index.html) with all CSS and JavaScript embedded. There are no build steps, no npm, no framework dependencies.
Maptracker.html
├── <style>        CSS with CSS custom properties for theming
├── <body>         HTML shell with view containers
└── <script>
    ├── PILLARS[]          static pillar definitions
    ├── GOALS_TEMPLATE[]   all 36 goals with IDs and pillar references
    ├── METRICS_TEMPLATE[] all 119 metrics with default empty values
    ├── state{}            runtime state (metrics, goals, history)
    ├── loadState()        reads from localStorage on boot
    ├── saveState()        writes to localStorage on every change
    ├── renderAll()        top-level render orchestrator
    ├── renderPillarTabs() builds the pillar navigation
    ├── renderGoalCard()   renders one goal card with its metrics
    ├── openMetricDetail() full metric detail view
    └── [admin functions]  login, edit forms, CSV import, history log

State persistence: All data is stored in localStorage under the key rva-map-v3. This means data survives page refresh without a backend. For a production deployment, saveState() and loadState() would be replaced with API calls to a database.
Authentication: The app includes a lightweight user system (stored in localStorage) with Owner and Viewer roles. Owners can edit. Viewers see the public dashboard only. This is sufficient for MVP demo purposes and would be replaced with proper auth in production.
Chart rendering: Sparklines and bullet charts use Chart.js 4.4.1 loaded from CDN.

Running the App
No installation required.
git clone https://github.com/davenportsera/MAP-Tracker.git
cd MAP-Tracker
open index.html
Open the file directly in any modern browser. Chrome and Firefox recommended.
To host it publicly, upload the single HTML file to any static host — GitHub Pages, Netlify, Vercel, or any web server. No server-side runtime is required.

Known Limitations in This MVP
No persistent backend. Data lives in the browser's localStorage. As of now, clearing browser data clears all entered values. Multiple users cannot share data without exporting and re-importing.
99 of 119 metrics have no data. This reflects the actual state of MAP metric collection, not an app deficiency.
CSV import matches on metric name string. If metric names in a future export differ from the template, matches will fail silently. A production version should match on metric_id.
No mobile edit view. The public dashboard is mobile-responsive. The admin edit forms are not optimized for small screens.

The Bigger Picture
This tool exists because accountability requires visibility. The MAP is a serious public commitment, with 119 specific, measurable things the Mayor said he would do or improve. Residents deserve to see exactly where things stand, including when data doesn't exist yet.
The gap this project fills is not technical. It's civic. A spreadsheet of 119 metrics is not accountability. A public dashboard that any Richmond resident can open on their phone, filter by neighborhood issue, and see the last time a number was updated… that is.

Built By
Sera Davenport (product/dev), Morgen Fett (civic research/outreach), Isabelle Harrison (design/UX)
Special thanks to Shannon Paul (Transformation Manager, City of Richmond) and the department directors who responded to data requests.

