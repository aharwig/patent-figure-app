# Patent Figure Compliance App

A Streamlit-based web app for converting scientific and technical figures into **patent-office compliant drawings**.  
The app automatically enhances uploaded figures to meet common patent office guidelines, including:

- White background with black lines  
- Automatic line thickening for compliance  
- Side-by-side comparison of original vs. processed figures  

---

## 🚀 Features
- Upload images or PDFs with figures  
- Automatic transformation into patent-compliant format  
- Downloadable enhanced figures  
- Easy-to-use web interface — no coding required  

---

## 📜 Patent Office Figure Requirements

This app is designed to help align figures with the requirements of **USPTO**, **WIPO (PCT)**, and **EPO**.  
Below is a summary of major requirements and how the app addresses them:

### ✅ Supported Requirements
- **Black and white line drawings only** (USPTO §1.84, WIPO PCT Rule 11.13, EPO Rule 46(2)(j))  
  → App converts colored backgrounds/lines into compliant black and white format.  

- **Lines uniformly dark, well-defined, and durable** (USPTO §1.84(f), WIPO PCT Rule 11.13)  
  → Automatic line thickening ensures visibility and compliance.  

- **No shading or colors unless specifically required** (USPTO §1.84(a)(2), EPO Rule 46(2)(i))  
  → App removes backgrounds and restricts output to B/W line drawings.  

- **Clear contrast between figure and background**  
  → White background enforced, black lines applied.  

- **Side-by-side quality check**  
  → User can compare original vs. processed figures before download.  

### ⚠️ Not Fully Automated Yet
- **Font/Text compliance**: Patent offices require specific lettering styles (simple, sans-serif, uniform size). Currently, the app **does not modify text or font styles** in uploaded figures.  
- **Reference signs uniformity**: Reference numbers must be consistent across drawings (USPTO §1.84(q), EPO Rule 46(2)(h)). This app **does not check or enforce reference consistency**.  
- **Minimum line thickness standardization**: While thickening is applied, some patent offices require specific minimums (e.g., 0.2 mm). Currently, the app applies a general thickening filter, not a calibrated measurement in millimeters.  

---

## ⚖️ Disclaimer

This software is provided as **beta testing software** for experimental and evaluation purposes only.  
It is **not a substitute for professional legal, patent, or compliance advice**.  

- Nothing in this app or repository should be interpreted as **legal advice**.  
- Users remain fully responsible for ensuring that their patent drawings comply with USPTO, WIPO, EPO, and other relevant office requirements.  
- The developers and contributors assume **no liability** for errors, omissions, or rejection of patent applications based on figures processed by this app.  

---

## 🛠️ Installation (For Local Testing)

Clone this repository and install dependencies:

```bash
git clone https://github.com/<YOUR_GITHUB_USERNAME>/patent-figure-app.git
cd patent-figure-app
pip install -r requirements.txt
streamlit run patent_figure_app_v3.py
