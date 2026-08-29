# ⚡ Freelance Scope-Creep Change-Order Estimator

> **Stop doing free work out of awkwardness.** Instantly calculate the true cost of "just one quick tweak" mid-project—accounting for development, context switching, regression testing, and communication overhead.

---

## 📌 The Problem

When a client asks for *"just a small change"* mid-sprint, freelancers often undercharge or do the work for free because calculating the hidden costs on the spot feels messy and awkward. 

Every minor request introduces:
- **Context-Switching Drag:** Stashing current tasks, spinning up branches, re-reading legacy code.
- **Regression Risk:** Adding new code can break existing features, requiring regression testing.
- **Client Management & Admin:** Writing tickets, scoping requirements, and drafting update emails.

## 💡 The Solution

The **Freelance Scope-Creep Change-Order Estimator** is a lightweight, zero-backend web tool that converts quick requests into formal, itemized change orders. 

Enter your hourly rate, requested hours, and complexity level, and the calculator instantly outputs:
1. **Itemized Scope Breakdown:** Development + Context Switching + QA / Regression Testing + Project Management.
2. **Total Cost & Timeline Extension:** Clear dollar amount and estimated business-day delay.
3. **Copy-to-Clipboard Client Email:** A polite, professional email draft explaining the time and budget impact.
4. **1-Click High-Res PDF Export:** A client-ready, downloadable PDF change order.

---

## ✨ Features

- 🧮 **Automated Complexity Multipliers:**
  - **Low Complexity (1.25x - 1.35x):** Basic copy/color tweaks, minor layout adjustments.
  - **Medium Complexity (1.5x - 1.7x):** New UI components, light API integration, secondary page updates.
  - **High Complexity (2.0x+):** Core logic changes, schema modifications, multi-system dependencies.
- 📄 **Pixel-Perfect PDF Generation:** Uses DOM screenshotting (`html2canvas` + `jspdf`) to export clean, single-page change orders without pagination glitches or broken styling.
- ✉️ **One-Click Client Email Generator:** Pre-formatted text template ready to paste into Gmail or Slack.
- 🔒 **100% Client-Side & Private:** All calculations happen locally in your browser. No databases, no tracking, zero external dependencies.
- 📱 **Fully Responsive:** Clean UI built with Tailwind CSS.

---

## 🛠️ Tech Stack

- **Markup & Logic:** HTML5, Vanilla JavaScript (ES6+)
- **Styling:** Tailwind CSS (via CDN)
- **PDF Export Engine:** `html2canvas` & `jspdf`

---

## 🚀 Quick Start (Local Setup)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/scope-creep-estimator.git
   cd scope-creep-estimator
   ```

2. **Run locally:**
   - Simply double-click `index.html` to open it in your default browser.
   - *Or* run a lightweight local dev server:
     ```bash
     npx serve .
     # or
     python3 -m http.server 8000
     ```

---

## 🌐 Deployment

### Deploy to Netlify in 3 Steps

1. **Ensure the main file is named `index.html`** in your root folder.
2. **Push to GitHub:**
   ```bash
   git add .
   git commit -m "Deploy scope creep estimator"
   git push origin main
   ```
3. **Connect to Netlify:**
   - Log into [Netlify](https://www.netlify.com/).
   - Click **Add new site** > **Import an existing project**.
   - Select your GitHub repository.
   - Leave **Build command** and **Publish directory** blank.
   - Click **Deploy Site**.

*Alternatively, drag and drop the folder directly into the Netlify Dashboard for instant hosting.*

---

## 📊 Calculation Logic Breakdown

| Phase / Cost Component | Multiplier / Formula | Description |
| :--- | :--- | :--- |
| **Core Development** | Base Hours × Rate | Direct implementation time. |
| **Context Switching** | ~15% - 25% of Base | Setup time, environment spin-up, branch switching. |
| **QA & Regression Testing** | ~20% - 35% of Base | Verifying new changes & ensuring existing systems don't break. |
| **PM & Deployment** | Fixed 0.5 - 1.5 hrs | Client communication, deployment pipeline, staging verification. |
| **Timeline Impact** | `ceil(Total Hours / 4)` | Estimated working days added to delivery milestone. |

---

## 🤝 Contributing

Contributions, feedback, and feature requests are welcome!
1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
