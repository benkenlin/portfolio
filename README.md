# Kenesa Bedasa Gutema — Personal Portfolio Website

A clean, responsive personal academic and technical portfolio website showcasing my work as a **Senior Lecturer**, **Computer Science Researcher**, and **Data & AI Practitioner**. Built on a customized `Hudson-v1.0.0` frontend template, the site highlights my teaching career, research interests, software/AI projects, certifications, and technical skills.

---

## Live Preview & Overview

- **Owner:** Kenesa Bedasa Gutema
- **Roles:** Senior Lecturer (EPSU) | Computer Science Lecturer & Researcher | Data Science & AI Engineer
- **Location:** Ambo / Addis Ababa, Ethiopia
- **Contact:** [getkennyo@gmail.com](mailto:getkennyo@gmail.com) | GitHub: [@benkenlin](https://github.com/benkenlin)

### Key Sections Included
1. **About:** Academic background, research focus (distributed/cloud computing, workflow scheduling, applied AI/ML, and data systems), and teaching philosophy.
2. **Education:**
   - **M.Sc. in Computer Science and Engineering** — Adama Science and Technology University (ASTU)
   - **B.Sc. in Computer Science** — Ambo University (Distinction)
   - **Higher Diploma Program (HDP)** & specialized professional training
3. **Experience:**
   - **Senior Lecturer** — Ethiopian Public Service University (EPSU)
   - **Lecturer & Assistant Lecturer** — Ambo University
   - **Technical Assistant** — Ambo University
   - **Core Trainer (Cadastral Registry System)** — Land Administration & Geospatial Capacity Building
4. **Portfolio & Featured Projects:**
   - **AI & Multi-Agent Systems:** *Project Chimera* (FastAPI, Redis, PostgreSQL, Weaviate, Docker), *AI Content / Movie Maker System*
   - **Machine Learning & NLP:** *Credit Risk Probability Model*, *EthioMart Amharic Named Entity Recognition (NER)*, *Mobile Banking Customer Satisfaction & Sentiment Analysis*
   - **Quantitative Finance & Data Science:** *Stock & News Sentiment Correlation*, *Time-Series Forecasting & Analytics*
5. **Certifications & Awards:**
   - Kifiya AI Mastery (KAIM) Program — *10 Academy & Kifiya Financial Technology*
   - Fundamentals of Data Analysis — *Udacity*
   - Introduction to Data Science — *Cisco Networking Academy*
   - Core Trainer & Cadastral Registry System Certifications — *CGTLA / Land Administration*
   - Certificate of Appreciation — *Understanding Basic Computer Skills Training*
6. **Skills & Tech Stack:**
   - **Languages:** Python, Java, C++, SQL, HTML/CSS, JavaScript
   - **AI / ML & Data:** PyTorch, Scikit-learn, HuggingFace Transformers, pandas, NumPy, dbt, DVC, MLflow
   - **Databases & Infrastructure:** PostgreSQL, MySQL, Oracle, Redis, Weaviate, Linux, Docker, Git/GitHub CI/CD

---

## Project Structure

```text
Kenesa_Bedasa_personal_website/
├── index.html                  # Main single-page portfolio layout
├── css/                        # Stylesheets and theme customizations
├── js/                         # Interactive scripts, navigation, and portfolio modals
├── images/
│   ├── folios/                 # Portfolio & certificate thumbnails (750x750 & 1500x1500 @2x)
│   └── gallers/                # Full-resolution gallery & modal previews (2100x1400)
├── scripts/
│   └── resize_cert_variants.py # Pillow utility for batch-resizing portfolio/certificate assets
└── README.md                   # Project documentation
```

---

## Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/benkenlin/<your-portfolio-repo>.git
cd <your-portfolio-repo>
```

### 2. Run Locally
Because this is a static HTML/CSS/JS website, you can open `index.html` directly in your browser or serve it locally using VS Code **Live Server** or Python's built-in HTTP server:

```bash
python -m http.server 8000
```
Then visit `http://localhost:8000` in your browser.

---

## Image Asset Pipeline

To maintain consistent aspect ratios and crisp Retina (`@2x`) displays across portfolio cards and lightbox modals, certificate and project images are processed using Python and **Pillow**:

### Prerequisites
```bash
pip install pillow
```

### Usage
Place source images in your target directory (e.g., `C:\Users\benke\Downloads\cert`) and run:
```bash
python scripts/resize_cert_variants.py
```

This automatically generates:
- `folios/<name>.<ext>` (`750 × 750 px`) — Standard grid thumbnails
- `folios/<name>@2x.<ext>` (`1500 × 1500 px`) — High-DPI / Retina thumbnails
- `gallers/<name>.<ext>` (`2100 × 1400 px`) — Lightbox / detail modal images

---

## Deployment

This site can be deployed directly to any static hosting provider:
- **GitHub Pages:** Push to the `main` branch and enable GitHub Pages in repository settings.
- **Netlify / Vercel:** Connect the GitHub repository with default static build settings (publish directory: `/`).

---

## License & Attribution

- **Content & Customizations:** © Kenesa Bedasa Gutema. All rights reserved.
- **Base Template:** Built on the Hudson HTML template (`Hudson-v1.0.0`).
