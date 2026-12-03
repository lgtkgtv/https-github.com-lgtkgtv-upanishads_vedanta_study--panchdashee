# Panchadashi Interactive Study Studio

**Live Website:** https://lgtkgtv.github.io/upanishads_vedanta_study--panchdashee/

An interactive, personalized, zero-dependency static study website built from Swami Vidyaranya's *Panchadashee* (Panchadashi) study series (Chinmaya International Foundation / Swami Gurubhaktananda reflections on lectures by Swami Advayanandaji). Designed to make deep Advaita Vedanta philosophy fast to grasp, directly applicable to modern science, psychology, and ethics, and examined with candid critical scholarship.

## Source Corpus (Original Download URLs)

The source PDFs are not hosted in this repository; each study module links directly to its original Zoho WorkDrive source document:

| Book / Title | Verses | Original Source PDF | Notes |
| --- | --- | --- | --- |
| Book 1: *Tattwa Viveka* | 65 vv. | [`pd_ch1.pdf`](https://workdrive.zohoexternal.in/file/kxdi2009d550641af451c9cb29a5a08de9bc1) | Three states, *Anvaya-Vyatireka*, *Sat-Chit-Ananda*, 4 Logical Fallacies (v. 50), *Sadhana*, *Dharma* |
| Book 2: *Pancha Maha Bhoota Viveka* | 109 vv. | [`pd_ch2.pdf`](https://workdrive.zohoexternal.in/file/kxdi2fc4e7428966449e9833d81fd34ced582) | 5 elements, 10 organs, 3 *Bhedas*, debates with *Shunyavadins* & *Naiyayikas*, *Maya*, 1/10th hierarchy |
| Book 3: *Pancha Kosha Viveka* | 43 vv. | [`pd_ch3.pdf`](https://workdrive.zohoexternal.in/file/kxdi29f0865cef0c24c12a6339821f2728a37) | Peeling the 5 Sheaths, "peeled onion" reply, *Satyam-Jnaanam-Anantam*, *Aparoksha* ("7th Pramana") |
| Book 3 Duplicate (`pd_ch3_qa.pdf`) | 43 vv. | [`pd_ch3_qa.pdf`](https://workdrive.zohoexternal.in/file/kxdi27c8ec7a0328c46fd812b9df9158d7c1a) | Exact SHA-256 duplicate of `pd_ch3.pdf` (no separate Q&A supplement) |
| Book 4: *Dvaita Viveka* | 69 vv. | [`pd_ch4.pdf`](https://workdrive.zohoexternal.in/file/kxdi22693445c70a44af3a9ef66288b7e41e7) | *Ishwara-Srishti* vs. *Jiva-Srishti*, *Saptaanna*, Clay vs. Thought Pot, *Teevra/Manda*, *Baadhit Ahamkara* |
| Book 5: *Mahavakya Viveka* (Advanced) | 8 vv. | [`pd_ch5.pdf`](https://workdrive.zohoexternal.in/file/kxdi2169f26553e774f0daa309e3d6a3b34c0) | Deep webinar analysis of all 4 Mahavakyas, 5 Routes to Identity, *Aitareya* Ch. 3, *Mandukya* Om |
| Text 33: *Mahavakya Viveka* (Elementary) | 8 vv. | [`33_Mahavakya_Viveka_-_Panchadashi.pdf`](https://workdrive.zohoexternal.in/file/kxdi2189c3fc7ae534648800f9447a61dd1c3) | 2013 Sandeepany introductory companion to `pd_ch5.pdf` |
| Book 6: *Chitra Deepa* (Part 1/3) | vv. 1–101 | [`pd_ch6.1.pdf`](https://workdrive.zohoexternal.in/file/kxdi287a88106bf1945bcbd27165cb762d2de) | 6-stage Painted Canvas, 4-fold Consciousness, *Avarana/Vikshepa*, 7 views of Self, Size, Sentience |
| Book 6: *Chitra Deepa* (Part 2/3) | vv. 102–174 (+ stubs 175–185) | [`pd_ch6.2.pdf`](https://workdrive.zohoexternal.in/file/kxdi28ba155d0f6824349885157521f0e77d4) | 6 views of *Ishwara*, *Maya* as wonder, *DNA/Software Vasanas*, *Antaryami* (incomplete after v. 174) |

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

## Publishing on GitHub Pages

Zero build tools are required (`index.html`, `styles.css`, `app.js`, and `data/*.js` run directly in any browser and on GitHub Pages):

1. Ensure the GitHub repository is named `upanishads_vedanta_study--panchdashee` (under account `lgtkgtv`) so Pages resolves to `https://lgtkgtv.github.io/upanishads_vedanta_study--panchdashee/`.
2. On GitHub, go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose **`main`** and **`/ (root)`**, and click **Save**.
4. Your interactive study site will be live at https://lgtkgtv.github.io/upanishads_vedanta_study--panchdashee/.
