<div align="center">

# ⚔️ The Maester's Skin Elixir Analyzer

### *Decipher the ingredients. Protect the realm of your skin.*

A **Streamlit** web application that scans skincare product labels using **Computer Vision & OCR**, matches ingredients with **Fuzzy String Matching**, and delivers personalized skin-type safety verdicts in a medieval Citadel-themed interface.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Tesseract OCR](https://img.shields.io/badge/Tesseract-OCR-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)

</div>

---

## 📜 Overview

Skincare labels are filled with dense **INCI (International Nomenclature of Cosmetic Ingredients)** chemical names that make it hard to tell whether a product suits your skin or hides pore-clogging and irritating compounds.

**The Maester's Skin Elixir Analyzer** bridges that gap by letting you paste, upload, or snap a photo of any ingredient label. It extracts the text automatically, tolerates OCR typos with fuzzy matching, cross-references an offline cosmetic ingredient database, and presents an instant, visual safety verdict tailored to your skin type.

---

## ✨ Key Features

- **✍️ Three Ways to Input Ingredients**
  - **Write Inscription:** Paste or type comma-separated ingredient lists directly.
  - **Upload Scroll (Image):** Upload `.png`, `.jpg`, or `.jpeg` photos of product labels.
  - **Capture with Device:** Use a mobile or desktop camera directly in the browser via `st.camera_input`.
- **🔍 Resilient OCR & Fuzzy Matching**
  - Preprocesses label images with **OpenCV** (grayscale conversion + Otsu binarization) before reading text with **Tesseract-OCR**.
  - Uses **Levenshtein distance** (`thefuzz`, threshold `>= 70`) to match noisy OCR output against known ingredients.
- **🛡️ Personalized House (Skin Type) Analysis**
  - Supports **All**, **Dry**, **Oily**, **Acne**, **Sensitive**, and **Aging** skin profiles.
  - Categorizes ingredients into:
    - **👑 Noble Allies:** Beneficial ingredients suited to your selected skin type.
    - **🗡️ Treacherous Foes:** Ingredients known to be unsuitable for your skin type.
    - **🕳️ The Abyss (Pore-Clogging):** Flags ingredients with `Comedogenic Rating > 2` (on a 0–5 scale).
    - **🔥 Wildfire (Irritants):** Flags ingredients with `Irritancy > 2` (on a 0–5 scale).
- **📊 The Alchemist's Breakdown**
  - Interactive **Plotly** donut chart showing the distribution of ingredient functions (e.g., *Humectant*, *Emollient*, *Antioxidant*, *Preservative*, *Exfoliant*).
  - Expandable data tables for matched ingredients and unmatched **"Shadow Elements"**.
- **🎨 Cinematic Citadel UI**
  - Custom CSS styling featuring an obsidian dark theme (`#121212`), burnished gold (`#d4af37`), crimson (`#8b0000`) accents, and `Cinzel` / `Lora` typography.

---

## ⚙️ How It Works

```mermaid
flowchart LR
    A["Input<br/>(Text / Image / Camera)"] --> B["OpenCV Preprocessing<br/>(Grayscale + Otsu Threshold)"]
    B --> C["Tesseract-OCR<br/>Text Extraction"]
    C --> D["Text Cleaning<br/>& Tokenization"]
    D --> E["Fuzzy Matching<br/>(thefuzz >= 70%)"]
    E --> F[("Ingredient Database<br/>data/ingredients_db.csv")]
    F --> G["Skin-Type & Safety<br/>Rules Engine"]
    G --> H["Verdict Cards &<br/>Plotly Donut Chart"]
```

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Web UI** | `streamlit`, Custom HTML/CSS | Interactive dashboard, tabs, camera capture, and medieval theme |
| **Computer Vision** | `opencv-python-headless`, `Pillow` | Image decoding, grayscale conversion, and Otsu thresholding |
| **OCR Engine** | `pytesseract`, `tesseract-ocr` | Extracting text from product label images |
| **Text Matching** | `thefuzz`, `python-Levenshtein` | Typo-tolerant fuzzy matching against database entries |
| **Data & Analytics** | `pandas`, `plotly` | CSV querying, skin-type rule evaluation, and donut charts |
| **Dataset Tooling** | `cloudscraper`, `beautifulsoup4` | Web scraping with offline INCI generator fallback |

---

## 📁 Project Structure

```text
skin-ingredient-analyzer/
├── app.py                   # Main Streamlit web application & custom CSS UI
├── src/
│   └── analyzer.py          # IngredientAnalyzer class (OCR, cleaning, fuzzy match, analysis)
├── data/
│   └── ingredients_db.csv   # Offline ingredient database (1,500 entries included)
├── build_dataset.py         # Offline INCI chemical & botanical dataset builder (2,200+ combinations)
├── generate_db.py           # Lightweight synthetic + base ingredient database generator
├── scraper.py               # INCIDecoder web scraper with open-source CSV fallback
├── packages.txt             # System packages for Streamlit Cloud (tesseract-ocr)
└── requirements.txt         # Python dependencies
```

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.9+**
- **Tesseract-OCR** installed on your system (required for image upload & camera OCR):
  - **Windows:** Install from [UB-Mannheim Tesseract](https://github.com/UB-Mannheim/tesseract/wiki) and ensure `tesseract` is on your `PATH`.
  - **Ubuntu / Debian:**
    ```bash
    sudo apt-get update && sudo apt-get install -y tesseract-ocr tesseract-ocr-eng
    ```
  - **macOS:**
    ```bash
    brew install tesseract
    ```

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Naveenravi7/skin-ingredient-analyzer.git
   cd skin-ingredient-analyzer
   ```

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**
   ```bash
   streamlit run app.py
   ```

4. Open the local URL shown in your terminal (typically `http://localhost:8501`).

---

## 🗄️ Rebuilding the Ingredient Database (Optional)

The repository already ships with `data/ingredients_db.csv` (**1,500** ingredients). You can regenerate or customize the dataset using the included scripts:

| Script | Description | Command |
| :--- | :--- | :--- |
| `build_dataset.py` | Generates 2,200+ INCI chemical and botanical combinations offline | `python build_dataset.py` |
| `generate_db.py` | Generates a 300-item starter dataset with core skincare actives | `python generate_db.py` |
| `scraper.py` | Scrapes INCIDecoder (with GitHub open-source CSV fallback) | `python scraper.py` |

---

## ☁️ Deploying on Streamlit Community Cloud

This repository includes `packages.txt` with `tesseract-ocr` and `tesseract-ocr-eng`, so Streamlit Community Cloud automatically installs the required OCR binaries alongside `requirements.txt`.

1. Push the repository to GitHub.
2. Connect the repo in [Streamlit Community Cloud](https://share.streamlit.io/).
3. Set the main file path to `app.py` and deploy.

---

## 🔮 Future Enhancements

- **Barcode / UPC Lookup:** Scan product barcodes to fetch verified full ingredient lists without relying on label curvature.
- **User Profiles & History:** Save skin profiles and track previously analyzed products.
- **Curved-Text OCR:** Integrate perspective correction / deep-learning text detectors for cylindrical bottles.

---

<div align="center">

Made with ❤️ using **Python** & **Streamlit**

</div>
