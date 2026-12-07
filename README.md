# Mohamed Khalid Abouelyazid

Computer Engineering student at Cairo University (graduating 2027), building **AI and machine learning systems** — sequence models, computer vision pipelines, and LLM-powered applications that run in production rather than in a notebook.

Most of my work is end-to-end: the model, the service it runs inside, and the evaluation that proves it works.

---

## What I'm working on

**Ain Yaqza** — graduation project. An attention-aware driver safety system for Egyptian commercial vehicles. Two cameras (driver + road), five models trained from scratch, fused on-device in real time. The research question: does comparing *where the driver is looking* against *where the hazard is* warn earlier and raise fewer false alarms than running a driver monitor and a collision warning side by side? Deep learning, multi-camera CV, edge deployment on Jetson/Hailo.

**Arabizi → Egyptian Arabic transliteration** — NLP course project on 542,947 sentence pairs. No pretrained models, embeddings or tokenizers permitted, so the Transformer, the training loop and the decoding are built from scratch. I own the Transformer architecture, trainer, inference and model selection; we compare it against BiLSTM-CTC and LSTM+attention across character, word and n-gram representations, ranked by CER on a hidden test set.

**Generative AI for Software Testing** — LLM-driven test generation: turning natural-language requirements into Playwright Page Object Model code, with validation and an approval gate before any generated test is trusted.

---

## Selected work

### Traffic Sign Recognition — classical CV + ML
Classical image-processing pipeline with no deep learning: HOG descriptors plus a tuned colour-histogram feature, SVM classifier, grouped-by-track stratified cross-validation so no track leaks between train and validation. Every experiment logged with mean ± std, and feature ablations kept or rejected on evidence — the colour histogram survived at a saturation threshold of 40 because lower thresholds emptied the hue histogram for 423 dark images. Reached ~0.967 weighted F1 on validation. I own inference, environment reproducibility and the submission pipeline, including a full autograder rehearsal that clones the repo fresh, builds a clean venv and scores the output before anything is pushed.

### WebLens — LLM pipeline for phishing risk assessment
Built during an internship at iExperts. Clones a web page, analyses it through a three-plugin Semantic Kernel pipeline (page intelligence, phishing-risk scoring, security recommendations), and returns a 0–100 risk score with named red flags and a plain-language explanation.

The engineering problem was making a non-deterministic model safe to build a product on: structured JSON outputs with a parse-failure layer that surfaces an incomplete analysis as a visible warning rather than silently returning a zero score, prompts tuned to ignore cloning artifacts, and a swappable OpenAI-compatible backend so GPT-4o-mini and Llama 3.3 70B are interchangeable. Shipped as an async FastAPI service with background jobs, MongoDB/GridFS storage, JWT role-based multi-tenant access and PDF reports.

Defensive by design: it exists so a site owner can see how convincing a clone of their page would be. Forms on a clone are rewritten so submissions are captured locally and never reach the real site, and an SSRF guard resolves and validates every target hostname before a fetch, with a DNS-rebinding re-check after it.

### Collaborative Text Editor — real-time CRDT
Java editor where multiple people type into one document and every client converges on identical text, using a tree-based CRDT instead of a central lock. I built the front end — which meant bridging character IDs to text-component offsets, and applying remote edits without throwing a typing user's caret across the screen.

### Secure Password Manager — applied cryptography
Vault signed with ElGamal over a canonical JSON payload, so any single-bit tamper is detectable and blocks access. I built the signature integration and led the secure export protocol: signed Diffie-Hellman key exchange, SHA-256 session-key derivation, and a protocol that aborts on any failed verification rather than falling back to an unauthenticated path. Also solved the CBC padding-oracle challenge — full plaintext recovery from a live endpoint with no key.

---

## Tools

**ML / AI** — PyTorch · scikit-learn · OpenCV · NumPy · Semantic Kernel · OpenAI SDK · LLM pipeline design · structured outputs · prompt engineering

**Backend** — Python · FastAPI · Pydantic · async Python · REST APIs · MongoDB · SQL · Playwright

**Also** — C++ · C · Java · C# · Dart/Flutter · Bash · Git · Linux · Docker-adjacent deployment

---

## Experience

**iExperts** — Innovation Team Intern, remote (Aug 2026). Built WebLens end to end.
**eTax, Egyptian Tax Authority** — SAP Department Intern (Jul 2026). ABAP development on live national tax platforms, plus a Python automation bot adopted into production.
**Orange Business** — OTB Intern (Jul–Aug 2025). Enterprise network service delivery.

---

## Contact

📧 mohamed.khalid.abouelyazid@gmail.com
💼 [LinkedIn](https://www.linkedin.com/in/mohamed-khaled-b61782338)
