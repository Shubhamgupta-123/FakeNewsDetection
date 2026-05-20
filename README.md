# 🛡️ FakeNews Hub – Unified NLP & Machine Learning Workspace

An ultra-premium, interactive educational platform and real-time news verifier dashboard that visualizes text decontamination, vocabulary feature weights, and Logistic Regression decision boundaries in real time. 

Designed with a clean, modern Figma/Canva-style light mode aesthetic, this workspace incorporates smooth micro-animations, glassmorphic blur overlays, and responsive sidebars for an exceptional user experience.

---

## 🚀 Live Demo Overview

The workspace combines **three core platforms** accessible via the elastic left navigation sidebar:

### 1. 🔍 Detection Deck (Real-time Scanner Dashboard)
* **Ingestion Console:** Paste any news bulletin copy or click preset triggers (**Political Conspiracy**, **Factual Finance**, **Health Alarmist**) to instantly seed the pipeline.
* **NLP Pipeline Terminal:** A retro command-line style log streams real-time step-by-step updates for character normalization, punctuation stripping, stopword cleaning, sparse vectorization, and weight coefficient evaluation.
* **Shield Verdict Shield:** Reveals a gorgeous, glowing glassmorphic credibility card indicating whether the copy is verified factual or flagged as fake.
* **Animated SVG Radial Gauge:** An inline circular certainty dial animates dynamically via CSS dashboard offsets.
* **Linguistic Metrics Panel:** Measures and renders sliding indicator gauges representing **Sensationalism Bias**, **Subjective Rhetoric**, and **Objective Factuality** variables.

### 2. 🧪 Educational Lab (Interactive ML Workflow Stepper)
A complete interactive walkthrough of the 5-step **"Fake News Detection – Simple Workflow"** pipeline, demonstrating the exact lifecycle of a text sample:
1. **Collect Data (Dataset Sourcing):** View a pre-seeded tabular corpus of ground-truth labeled articles. Add custom entries to watch total count, verified real, and flagged fake statistics recalibrate in real time.
2. **Preprocess Text (Live NLP Decontaminator):** Type text and toggle reactive filters (**Lowercase**, **Remove punctuation**, **Filter stopwords**) to watch inputs clean dynamically, splitting into individual tokenized green badges.
3. **Convert Text (TF-IDF Weighting):** Hover cursor coordinates over terms in a feature weight matrix to calculate and inspect document-level mathematical equations (Term Frequency × Inverse Document Frequency).
4. **Train Model (Logistic Regression Simulator):** Click **Train Model** to run a smooth, 50-epoch optimization loop. Watch accuracy climb to **94.8%** and loss decay to **0.184** while the purple SVG Sigmoid boundary curve bends dynamically to perfectly separate labeled classes.
5. **Predict (Playground Inference):** Type custom headlines to predict outcomes. Features a state synchrony badge notifying the user if predictions are running on an *Untrained Model (Low Certainty)* or *Trained ML Inference Pipeline (High Certainty)*.

### 3. 📊 History Ledger (Diagnostic Database Log)
* **Datagrid Ledger:** Houses a historical list of all evaluated scans.
* **Search & Filters:** Real-time query search boxes narrow lists as you type, combined with quick category and verdict select filters.
* **Audit Glass Modals:** Click on any record row to trigger a premium blurred backdrop modal overlay showing the timestamp, category, exact copy, verdict, confidence, and flagged vocabulary triggers.
* **Ledger Utilities:** Clear histories or click **EXPORT TO CSV** to instantly download standard spreadsheet logs.

---

## 🛠️ Technology Stack & Architecture

To achieve speed, reliability, and ease of deployment, this project is built completely with **zero external software dependencies**:
* **Frontend Structure:** HTML5 (Semantic Document Layout, SVG inline paths).
* **Visual Styling:** CSS3 (Vanilla design tokens, CSS grids/flexbox, backdrop-filter blurs, keyframe animations, elastic button scales, print media formatting rules).
* **Application Controller:** Vanilla JavaScript ES6 (Tab routing, string sanitizers, math solvers, epoch training intervals, CSV exporters).
* **Dev Server Environment:** Node.js, `lite-server` (Browsersync-backed watcher).

---

## 📂 Directory Structure

```text
├── index.html     # Core application template with sidebars, Views, and overlay modals
├── style.css      # Premium light-mode styling system, glassmorphism tokens, and layout overrides
├── script.js      # Global application state, routing controller, ML simulators, and database logs
├── package.json   # Project dependencies and startup scripts
└── README.md      # Project documentation (this file)
```

---

## 💻 How to Install & Run Locally

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) installed on your computer.

### Setup Instructions
1. **Clone the Repository:**
   ```bash
   git clone https://github.com/Shubhamgupta-123/FakeNewsDetection.git
   ```
2. **Navigate into Project Folder:**
   ```bash
   cd FakeNewsDetection
   ```
3. **Install Local Dev Tools:**
   ```bash
   npm install
   ```
4. **Launch the Development Workspace:**
   ```bash
   npm run dev
   ```
   *This starts the server and watches your local files for immediate changes.*
5. **Open Workspace in Browser:**
   Go to **[http://localhost:3002](http://localhost:3002)** inside your web browser.

---

## 🖨️ High-Fidelity Printing

This workspace includes dedicated print stylesheets (`@media print`). If you press `Ctrl + P` (or `Cmd + P` on Mac) while browsing:
* The left sidebar navigation and interactive buttons will be cleanly hidden (`no-print`).
* The complete, beautiful 5-stage educational pipeline is rearranged into a pristine, readable outline format perfect for physical handouts, reports, or portfolio prints.
