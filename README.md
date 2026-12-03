# Panchadashi Interactive Study Studio

An interactive, personalized, zero-dependency static study website built from the complete set of *Panchadashee* (Panchadashi) PDFs in [`pdf/`](pdf/). Designed to make deep Advaita Vedanta philosophy fast to grasp, directly applicable to modern science, psychology, and ethics, and examined with candid critical scholarship.

## Covered Source Corpus (`pdf/`)

| File | Book / Title | Verses | Notes |
| --- | --- | --- | --- |
| `pd_ch1.pdf` | Book 1: *Tattwa Viveka* | 65 vv. | Three states, *Anvaya-Vyatireka*, *Sat-Chit-Ananda*, 4 Logical Fallacies (v. 50), *Sadhana*, *Dharma* |
| `pd_ch2.pdf` | Book 2: *Pancha Maha Bhoota Viveka* | 109 vv. | 5 elements, 10 organs, 3 *Bhedas*, debates with *Shunyavadins* & *Naiyayikas*, *Maya*, 1/10th hierarchy |
| `pd_ch3.pdf` | Book 3: *Pancha Kosha Viveka* | 43 vv. | Peeling the 5 Sheaths, "peeled onion" reply, *Satyam-Jnaanam-Anantam*, *Aparoksha* ("7th Pramana") |
| `pd_ch3_qa.pdf` | Duplicate of `pd_ch3.pdf` | 43 vv. | Exact SHA-256 duplicate of `pd_ch3.pdf` (no separate Q&A supplement) |
| `pd_ch4.pdf` | Book 4: *Dvaita Viveka* | 69 vv. | *Ishwara-Srishti* vs. *Jiva-Srishti*, *Saptaanna*, Clay vs. Thought Pot, *Teevra/Manda*, *Baadhit Ahamkara* |
| `pd_ch5.pdf` | Book 5: *Mahavakya Viveka* (Advanced) | 8 vv. | Deep webinar analysis of all 4 Mahavakyas, 5 Routes to Identity, *Aitareya* Ch. 3, *Mandukya* Om |
| `33_Mahavakya_Viveka_-_Panchadashi.pdf` | Text 33: *Mahavakya Viveka* (Elementary) | 8 vv. | 2013 Sandeepany introductory companion to `pd_ch5.pdf` |
| `pd_ch6.1.pdf` | Book 6: *Chitra Deepa* (Part 1/3) | vv. 1–101 | 6-stage Painted Canvas, 4-fold Consciousness, *Avarana/Vikshepa*, 7 views of Self, Size, Sentience |
| `pd_ch6.2.pdf` | Book 6: *Chitra Deepa* (Part 2/3) | vv. 102–174 (+ stubs 175–185) | 6 views of *Ishwara*, *Maya* as wonder, *DNA/Software Vasanas*, *Antaryami* (incomplete after v. 174) |

## Features

- **Personalized Learning Lenses & Pace**: Switch between *Science & Philosophy of Mind*, *Psychology & Inner Wellbeing*, *Ethics, Society & Critique*, and *Quick & Clear Overview*, plus *Quick* vs. *Deep* reading modes.
- **7 Interactive Chapter Tutorials**: 60-second TL;DRs, expandable Sanskrit/IAST/English verse highlights, classic and modern *Drishtaantas* (analogies), Modern Context tabs, Critical Pause boxes, micro-checks, and auto-saved study notes (`localStorage`) with JSON export/import.
- **5 Interactive Concept Labs**:
  1. *Anvaya-Vyatireka* 4-State & 3-State Invariance Scanner
  2. *5-Kosha* Layer Peeler & *"Which Kosha Is Speaking?"* Thought Diagnostic
  3. Consciousness Architecture, 6-Stage Painted Canvas & *Pancheekarana* 5-into-5 Mixer
  4. *Mahavakya* & *Bhaaga-Tyaaga Lakshana* Meaning Stripper
  5. Four Logical Fallacies (v. 1.50) Visualizer & *Katha* Debate Classifier
- **Modern Relevance Matrix & Critical Inquiry Explorer**: Connects philosophy to predictive processing, flow states, habit loops, and ecology—while candidly examining caste essentialism, gender tropes, polemics, scriptural dogmatism, scientific mischaracterizations, and metaphysical leaps.
- **Sanskrit Flashcards, Glossary & Adaptive Quizzes**.

## Publishing as a Static Website on GitHub Pages

Zero build tools are required (`index.html`, `styles.css`, `app.js`, and `data/*.js` run directly in any browser and on GitHub Pages):

1. Initialize and push this folder to a GitHub repository:
   ```bash
   git init
   git add .
   git commit -m "Add Panchadashi Interactive Study Studio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
   *(Tip: If you don't want to upload the large raw PDFs in `pdf/` to GitHub, add `pdf/` to `.gitignore` before committing—the website doesn't require the raw PDFs at runtime.)*
2. On GitHub, go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose **`main`** and **`/ (root)`**, and click **Save**.
4. Your interactive study site will be live at `https://<your-username>.github.io/<your-repo>/`.
