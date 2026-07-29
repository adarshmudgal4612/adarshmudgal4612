# MASTER RESUME — Adarsh Mudgal
> **How to use:** This is the master (superset) document. Every bullet is written in
> **reverse-XYZ format** — *Accomplished X, as measured by Z, by doing Y*.
> Each bullet is tagged with the roles it serves: **[DA]** Data Analyst · **[DA/DS]** hybrid ·
> **[DS]** Data Scientist · **[MLE]** ML Engineer · **[DE]** Data/Analytics Engineer.
> When applying, copy only the bullets tagged for that role and hit your target count
> (typically 2–4 projects × 3–4 bullets for a 1-page resume). Never edit bullets here — trim at copy time.

---

## HEADER

**Adarsh Mudgal**
📧 adarshmudgal4612@gmail.com · 📞 +91-7505993807 · 🔗 linkedin.com/in/adarshmudgal4612 · 💻 github.com/adarshmudgal4612

**Tagline:** Analytics Engineer | SQL • Python • PySpark • Machine Learning • Business Analytics

**Summary (current):** Analytics Engineer specializing in scalable data pipelines, LLM automation, risk analytics, & building decision-support solutions using **Python, SQL, and PySpark**. Proven track record of partnering with cross-functional teams to drive operational efficiency and deliver actionable BI insights, generating over **$1.5M** in verified business impact.

---

## EDUCATION

- **Indian Institute of Technology (IIT) Kanpur** — 2021 – 2025 · Kanpur, India
  - **B.Tech in Mechanical Engineering | CGPA: 7.92**
  - Relevant coursework: Introduction to Machine Learning (CS771), Human-Centered Computing (CS616A), Parallel/High-Performance Computing (CS677), Energy Systems (ME301A)

---

## EXPERIENCE

### Aspect Ratio Private Limited — Analyst | Jun'25 – Present · Pune, India
> Bullets synced from your current LaTeX resume.

- [DA/DE] Engineered anomaly-detection pipelines (**PySpark**, **Redshift**) across **10M+** records, auto-resolving **95%** of discrepancies
- [DA] Designed root-cause triage dashboard classifying discrepancies by severity, recurrence & downstream impact
- [DA/DE] Deployed **LLM-powered** QA flow with compliance team, verifying **3K** records & cutting review time **~98%** (10 hours → 10 min)
- [DE] Built SQL transformation pipeline, avoiding **~98%** of vendor's re-formatting fee & cutting ingestion time hours → minutes
- [DA] Benchmarked 2 vendors' restrictions data across **317M** patient lives, reconciling methodology differences saving **$600K**
- [DA] Led drug pricing analysis across **15** countries and **3** vendors, consolidating sources to generate **$1.5M** in savings
- [DA] Partnered with product team to design a **Power BI KPI suite** mapping the state-wise competitive landscape across **5** US retail marketplaces, enabling **10%** sales growth in **2** months
- [DA/DE] Built web-scraping & LLM pipeline summarizing **8** county-level risk scores, generating interactive dashboards via **GPT-5.5**

### GMR Group — Computer Vision Intern | Jun'24 – Jul'24 · Delhi, India (Remote)

- [DS/MLE] Collected & annotated **6,000** images to train **YOLOv8L** for real-time detection, achieving **0.99 mAP50** & **0.95 mAP50–95**
- [MLE/DS] Engineered face-recognition system with anti-spoofing safeguards, achieving **99%** accuracy (**98.5% TPR**, **0.5% FPR**)

### IIT Kanpur — Industry 4.0 Research Associate (Prof. Nalinaksh S. Vyas) | May'23 – Nov'23 · Kanpur, India

- [DA/DE] Integrated real-time monitoring across **18** machines via NI-OPC server, processing **100K+** data points & **45** critical tags
- [DA] Cut shift duration by **4** hours through workforce reallocation, increasing productivity by **17%** using Industry 4.0 digital twin

---

## PROJECTS — MASTER POOL

> Priority order per role is in the **Selection Cheat-Sheet** at the bottom.

---

### 1. 🏏 Cricket Shot Intensity & Analytics — Multimodal Sports Analytics
*Applied ML Research | Prof. Nisheeth Srivastava (CSE), IIT Kanpur · Jan'24 – Apr'25 · PyTorch · YOLOv8 · MediaPipe · OpenCV · Selenium* | github.com/adarshmudgal4612/Cricket-Shot-Intensity-and-analytics

- [DA/DS/MLE] Delivered **shot-level batting analytics across 2,000+ curated clips from multiple matches** by building an end-to-end multimodal pipeline that fuses broadcast video, skeletal pose (MediaPipe), and ball-by-ball commentary (ESPNcricinfo).
- [DS/MLE] Achieved a **weighted F1 of 0.737** (range 0.70–0.737 across candidates) in classifying shot movement-energy by benchmarking **5 deep sequence architectures — 1D-CNN, LSTM, TCN, Transformer — plus Random Forest and an LSTM–RF ensemble** in PyTorch.
- [DS] Strengthened model generalization by validating with **leave-one-dataset-out cross-validation** across annotator/match splits instead of a single random split.
- [DA/DS/MLE] Eliminated manual annotation of thousands of balls by automating batsman detection and multi-frame tracking with **YOLOv8 (`persist=True`) + an ROI-based heuristic** to lock onto the striker.
- [DS/MLE] Generated **33-keypoint skeletal time series per shot** (hip-relative, normalized) by running MediaPipe Pose, and reduced landmark noise using **Kalman, Butterworth, and Savitzky–Golay filters (SciPy)**.
- [DA/DE] Synced each video clip to the correct commentary row by reading the **over.ball field from the TV score graphic with OCR (Tesseract/EasyOCR)** and joining on over.ball.
- [DA/DE] Automated ingestion of **thousands of ball-by-ball commentary rows** by scraping dynamically loaded ESPNcricinfo pages with **Selenium + BeautifulSoup**, parsing bowler/batsman/runs with regex, and mapping shots to **8 field regions** via rule-based NLP.
- [DA] Equipped coaches/analysts to see *where* batsmen score and shot energy quality by building **wagon-wheel dashboards** (polar matplotlib plots) per batsman.
- [MLE/DE] Cut experiment turnaround to one-line model swaps by designing **flexiSeq**, an OOP benchmarking framework (`BaseClassifier`, unified `fit/predict/evaluate`) standardizing padding, smoothing, and evaluation.
- [DS/MLE] Handled variable-length pose sequences robustly by applying **temporal smoothing, padding, and `pack_padded_sequence`** in the training pipeline.

---

### 2. 💳 Fraud Detection System — 6.3M+ Transactions
*Self project · Scikit-learn · Pandas · Streamlit* | github.com/adarshmudgal4612/Fraud-Detection-System

- [DA/DS] Flagged fraudulent transactions with **~95% test accuracy** by training a Logistic Regression classifier on **6.3M+ financial transaction records** spanning PAYMENT, TRANSFER, CASH_OUT, and DEPOSIT types.
- [DA] Identified suspicious behavioral patterns by performing **exploratory data analysis and fraud-pattern visualization** (Matplotlib/Seaborn) on transaction flows and balances.
- [DA/DS] Exposed fraud signals invisible in raw data by engineering **sender/receiver balance-difference features** at transaction level.
- [DS/DE] Made preprocessing reproducible and deployment-safe by encapsulating **StandardScaler + OneHotEncoder in a Scikit-learn Pipeline/ColumnTransformer**, serialized with Joblib.
- [DA/DE] Enabled **real-time, interactive fraud scoring for end users** by deploying the pipeline as a **Streamlit web application**.
- [DS] <!-- stretch --> Roadmap: boosting recall with XGBoost/Random Forest ensembles and history-based anomaly detection (use only if asked about next steps).

---

### 3. 📊 SuperStore Sales Dashboard — Power BI + SQL
*Self project, Aug '24 · Power BI · SQL · Time-series forecasting* | github.com/adarshmudgal4612/SuperStore-Sales-Dashboard_-Power-BI
> **Strongest pure Data Analyst project — open with this for DA roles.**

- [DA] Gave stakeholders real-time visibility into **$1.6M sales, 22,000 orders, and $175K profit** by building an interactive **Power BI dashboard fed directly from a SQL database**.
- [DA] Improved sales-forecast accuracy by generating a **15-day forecast using exponential smoothing and ARIMA** on two years of historical data (projected peak ≈ 10.6K daily sales).
- [DA] Surfaced revenue drivers through time-series and category analysis by breaking sales down across **categories (Office Supplies $0.64M, Technology $0.47M), sub-categories (Phones $0.20M), segments (Consumer 48%), regions (West 33%), states (California $0.34M), and ship modes (Standard Class $0.91M)**.
- [DA] Increased dashboard adoption/exploration depth by adding **drill-down interactivity across category, region, and time period**.
- [DA] Ensured reporting freshness and reliability by sourcing all sales/profit data via **SQL extraction and preprocessing** rather than manual exports.

---

### 4. 🎬 Movie Recommender System — Hybrid Recommendation Engine
*CS616A course project, IIT Kanpur, Sept–Oct '23 · Scikit-learn · Pandas* | github.com/adarshmudgal4612/Movie-Recommender-System

- [DA/DS] Produced personalized movie recommendations on **MovieLens-100K (100,000 ratings · 943 users · 1,682 movies)** by combining collaborative filtering, content-based, and popularity models into a **weighted hybrid recommender**.
- [DS] Improved recommendation relevance by computing **KNN user similarity with cosine distance over a 943×1682 sparse user–item matrix**.
- [DS/DE] Made similarity computation tractable by using **sparse matrix formats and pairwise distances on a 5% data subset**.
- [DA/DS] Balanced personalization vs. diversity by **tuning configurable weights across genre similarity, popularity, and user preferences** in the hybrid model.
- [DS] Quantified model quality and guided tuning by evaluating **RMSE on held-out train/test splits**.

---

### 5. 🔐 CAR-PUF Response Prediction (a.k.a. "Breaking CAR-PUF") — CS771, IIT Kanpur
*Introduction to ML coursework, Nov'23 · Python · Scikit-learn* | github.com/adarshmudgal4612/CS771-Project
> **For DA roles: use the [DA]-tagged reframed bullets and the alternate title below.
> For DS/MLE roles: the original security framing is a strength.**

**Alternate title for DA applications:**
*Binary Classification & Feature Engineering on 40K Challenge–Response Records — CS771, IIT Kanpur*

**DA-reframed bullets (use for Data Analyst roles):**

- [DA/DS] Predicted binary outcomes with **99.31% accuracy** by analyzing **40,000 challenge–response records** and engineering a **528-D XOR interaction feature space** from raw 32-bit input vectors (32 linear + 496 quadratic terms) — turning non-separable raw data into a linearly learnable signal.
- [DA] Made a defensible model-selection decision (Logistic Regression over LinearSVC) by **benchmarking 30+ hyperparameter configurations** — loss functions, regularization C (0.001–100), l1/l2 penalties, 4 solvers, tolerance, iterations — and explicitly **quantifying the accuracy vs. training-time trade-off** (l1 ran up to 82.7× slower than l2 for ~0.1% accuracy gain).
- [DA/DS] Delivered a **documented analytical report with results tables per experiment** by structuring the study as controlled, one-variable-at-a-time ablations.

**Original framing bullets (use for DS/MLE roles):**

- [DS/MLE] Broke a Controlled Arbiter PUF hardware security primitive with **99.31% response-prediction accuracy** by training Logistic Regression/LinearSVC models on 40,000 challenge–response pairs (CRPs).
- [DS/MLE] Reduced the "controlled" PUF to a learnable model by **deriving the delay-difference recurrence mathematically** and engineering a **528-dimensional feature space** (32 linear + 496 XOR-product terms) over the 32-stage challenge bits.
- [DS/MLE] Optimized the accuracy–latency trade-off via systematic hyperparameter ablations (30+ configs), selecting **C=10, lbfgs, l2, tol=0.1, 300 iterations**.

---

### 6. ⚡ Parallel Volume Rendering — Distributed Ray Casting (CS677)
*Parallel computing coursework · Python · mpi4py · NumPy* | github.com/adarshmudgal4612/Parallel-Volume-Rendering

- [DE] Cut rendering time for large volumetric data by **distributing ray casting across processes and multiple machines with MPI (mpi4py)** using 3D domain decomposition (PX×PY×PZ partitioning).
- [DE/DS] Rendered a **1000×1000×200 float32 scientific volume (Isabel hurricane dataset)** by applying color/opacity transfer functions with front-to-back compositing along each ray.
- [DE] Quantified scalability by instrumenting and reporting **stage-wise timing metrics (decomposition, data loading, ray casting, composition)** across single-system vs. multi-system (hostfile) runs, and stitched per-process slices into the final image.

---

### 7. 💬 Affective Computing — Fine-Grained Emotion Classification (CS616A)
*Human-Centered Computing coursework, IIT Kanpur · Scikit-learn · NLTK · TF-IDF* | github.com/adarshmudgal4612/sentimental_analysis

- [DA/DS] Classified text into **6 fine-grained emotions (joy, sadness, anger, fear, surprise, disgust)** — beyond binary sentiment — by training **TF-IDF + SVM/Logistic Regression** baselines.
- [DA/DS] Improved recall on minority emotion classes by adding **sentiment-lexicon and linguistic features** to bag-of-words/TF-IDF representations.
- [DA] Diagnosed model failure modes (e.g., sadness↔fear confusion) by reporting **per-class precision/recall/F1 and confusion-matrix analysis** — and tied findings to context-dependence of emotional text.

---

### 8. ⚕️ Healthy Lifestyle Prediction — Analytics Hackathon
*Consulting & Analytics Club, IIT Guwahati hackathon · Python · Scikit-learn* | github.com/adarshmudgal4612/Healty-Life-Style-Model

- [DA/DS] Predicted healthy vs. unhealthy lifestyle for **6,480 held-out individuals** by training a classifier on **25,920 labeled lifestyle records** under hackathon time constraints. <!-- TODO: add model + leaderboard score/rank if you have it -->

---

### 9. 🌍 EGS vs. Coal-Fired Power Plants — Comparative Study (ME301A)
*Energy Systems coursework, Nov '23* | github.com/adarshmudgal4612/EGS-vs-Coal-Fired-Power-Plants
> Low priority for tech roles — keep for research/analyst roles that value structured comparative studies.

- [DA] Established EGS as a viable coal alternative by producing a **comparative study across thermal efficiency (≈90% vs. 30–40%), lifecycle cost, and environmental impact** — including installation vs. operational cost trade-off analysis.

---

### Extended pool (one-liners — only if space allows or interviewer asks)

- **Mask R-CNN Instance Segmentation** — implemented instance segmentation in TensorFlow 2. [DS/MLE]
- **Guesstimating GDP** — guesstimate/Fermi-problem analytics assignment. [DA]
- **Robotic Arm / Space Sheriff / AR-Reflection** — early engineering & game-dev projects. *(Exclude for data roles.)*

---

## SKILLS (master pool — trim per JD keywords)

> Synced from your current LaTeX resume + project-level additions.

- **Programming:** Python, SQL, PySpark, Pandas, NumPy, Matplotlib
- **Analytics & BI:** Power BI, Excel, Tableau, Dataiku, Databricks, Redshift, Apache Spark, Git, Looker Studio, Google Analytics
- **Machine Learning:** Scikit-learn, TensorFlow, PyTorch, OpenCV, YOLO, NLP, LLM APIs, Regression, Classification
- **Statistics:** A/B Testing, DAU, MAU, Cohort Analysis, Hypothesis Testing, PCA, Fraud Analytics, Time Series Forecasting
- **Project-level extras (add when JD/project alignment justifies):** MediaPipe, Streamlit, Selenium, BeautifulSoup, OCR (Tesseract/EasyOCR), mpi4py, NLTK, Joblib, recommendation systems, sequence models (LSTM/TCN/Transformer)

---

## 📌 SELECTION CHEAT-SHEET (per role)

### Data Analyst (target: 3–4 projects)
1. **SuperStore Power BI** (always first — SQL + BI + forecasting + business KPIs)
2. **Fraud Detection** (6.3M scale + EDA + feature engineering)
3. **Cricket Analytics** — use only the [DA]-tagged bullets (dashboards, scraping, data sync; skip architecture benchmarking)
4. **CAR-PUF (DA-reframed bullets + alternate title)** — your rigor differentiator
5. *Optional:* Emotion Classification or Healthy Lifestyle hackathon

### Data Scientist
1. Cricket Analytics (full bullets incl. F1 0.737 benchmarking)
2. Fraud Detection
3. CAR-PUF (original framing)
4. Movie Recommender / Emotion Classification

### ML Engineer
1. Cricket Analytics (deep-learning + flexiSeq framework bullets)
2. CAR-PUF (original framing)
3. Parallel Volume Rendering
4. Fraud Detection (deployment bullet)

### Analytics Engineer / Data Engineer
1. Experience bullets (LLM validation + ETL)
2. Cricket Analytics — [DA/DE] pipeline bullets
3. Parallel Volume Rendering
4. Fraud Detection — pipeline/deployment bullets
