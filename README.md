# Hackathon_operations

A lightweight, robust operations and participant management portal built for the Blockchain Students Chapter, RBU.

## 🚀 Live Demo & Links
- **Live Deployed Application:** https://charming-centaur-22c1e9.netlify.app
- **GitHub Repository:** https://github.com/pruthwak2109/Hackathon_operations

## 🛠 Technology Stack
- **Frontend Engine:** Vanilla JavaScript (ES6+), HTML5
- **Styling & UI:** Tailwind CSS (via CDN)
- **State & Persistence:** Browser `localStorage` with JSON serialization
- **Hosting:** Netlify Edge

## ✨ Key Features Implemented
1. **Team Creation Engine:** Dynamic 1 to 4 member form with real-time capacity capping.
2. **Global Duplicate Prevention:** Case-insensitive email validation checking both the current form and existing registrations.
3. **Admin Operations Dashboard:** Search, track filtering, status transition selectors (Draft -> Under Review -> Accepted -> Rejected).
4. **Real-Time Analytics:** Auto-calculating total teams, participant headcount, acceptance metrics, and average team size.
5. **RFC 4180 Compliant CSV Export:** Exports complete team and member rosters with proper quote escaping.
6. **Live Countdown Clock:** Synced to the October 15, 2026, 1:00 PM IST deadline with automatic submission cutoff.

## 🐛 3 Documented Refinements & Bug Fixes
During development and testing, three critical edge cases were identified and resolved:
1. **Case-Sensitive Email Duplicate Bypass:**
   - *Problem:* Users could register `aarav@rbu.edu` even if `Aarav@rbu.edu` already existed.
   - *Fix:* Enforced `.toLowerCase().trim()` sanitization across all email inputs prior to comparison.
2. **CSV Column Breakage with Commas:**
   - *Problem:* Team names containing commas (e.g., "DeFi, Tools") split into separate unintended columns in Excel.
   - *Fix:* Implemented RFC 4180 escaping by wrapping team names and member arrays in double-quotes (`"..."`) and escaping quotes.
3. **Form Member Limit Overflow:**
   - *Problem:* Rapid clicks on the "+ Add Member" button could append a 5th member row before state re-evaluation.
   - *Fix:* Added an explicit length check (`count >= 4`) immediately disabling the button and ignoring additional triggers.

## 🤖 AI Workflow Disclosure
- **AI Tools Used:** Used AI for scaffolding the initial HTML skeleton and Tailwind UI theme.
- **Human Refinement:** The validation logic, email de-duplication across nested arrays, CSV escape handling, and live countdown timer logic were customized, tested, and verified to ensure full adherence to the recruitment requirements without bloated dependencies.
