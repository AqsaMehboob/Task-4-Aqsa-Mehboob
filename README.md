# 🤖 Smart AI Recognition System

A professional, full-stack AI web application for **Image Classification** and **Text Sentiment Analysis**, built with Flask, MobileNetV2 (TensorFlow/Keras), and VADER NLP.

Designed as an internship portfolio project — clean code, modular architecture, and a polished dashboard UI.

---

## ✨ Features

| Feature | Details |
|---|---|
| **Image Recognition** | MobileNetV2 (ImageNet, 1000 classes), top-5 predictions with confidence |
| **Text Sentiment** | VADER NLP — Positive / Negative / Neutral with compound score |
| **Confidence Ring** | Animated SVG confidence visualisation |
| **Prediction History** | Session-based history with clear-all support |
| **Input Validation** | File type, size, and text length checks |
| **Error Handling** | User-friendly error messages for all edge cases |
| **Loading Spinner** | Cycling loader messages during inference |
| **Copy Results** | Clipboard export of prediction output |
| **Responsive UI** | Works on desktop and mobile |

---

## 🚀 Quick Start

### 1. Clone / Extract the project

```bash
cd smart_ai_recognition
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
source venv/bin/activate        # Linux / Mac
venv\Scripts\activate           # Windows
```

### 3. Install dependencies

**For text analysis only (fast install):**
```bash
pip install flask werkzeug numpy Pillow nltk
```

**For image + text (includes TensorFlow ~500 MB):**
```bash
pip install -r requirements.txt
```

### 4. Download VADER lexicon (one-time, automatic)

The app downloads this automatically on first run. No action needed.

### 5. Run the app

```bash
python app.py
```

Open your browser at: **http://127.0.0.1:5000**

---

## 📁 Project Structure

```
smart_ai_recognition/
│
├── app.py              ← Flask routes & app entry point
├── model.py            ← ALL AI/ML logic (isolated from routes)
├── requirements.txt    ← Python dependencies
├── README.md
│
├── templates/
│   └── index.html      ← Main dashboard (Jinja2 template)
│
└── static/
    ├── css/
    │   └── style.css   ← Full dark-theme dashboard styles
    ├── js/
    │   └── script.js   ← All frontend logic (no framework needed)
    └── uploads/        ← Temporary upload storage (auto-created)
```

---

## 🧠 AI Models Used

### Image: MobileNetV2 (ImageNet)
- Pre-trained on 1.4 million images, 1000 classes
- Input: 224×224 RGB image
- Output: Top-5 class probabilities
- Library: `tensorflow.keras.applications.MobileNetV2`

### Text: VADER Sentiment Analyzer
- Rule-based, pre-trained sentiment lexicon (no training needed)
- Compound score: −1.0 (most negative) → +1.0 (most positive)
- Thresholds: ≥ 0.05 → Positive | ≤ −0.05 → Negative | else → Neutral
- Library: `nltk.sentiment.vader`

---

## 🛣️ API Endpoints

| Method | Route | Description |
|---|---|---|
| GET | `/` | Home dashboard |
| POST | `/predict/image` | Image classification (multipart/form-data) |
| POST | `/predict/text` | Sentiment analysis (JSON body) |
| GET | `/history` | Fetch session history as JSON |
| POST | `/history/clear` | Clear session history |

### Example: POST /predict/text

**Request:**
```json
{ "text": "This is absolutely amazing!" }
```

**Response:**
```json
{
  "success": true,
  "mode": "text",
  "top_prediction": "Positive",
  "top_confidence": 91.5,
  "emoji": "😊",
  "color": "positive",
  "compound_score": 0.8316,
  "word_count": 4,
  "predictions": [
    { "rank": 1, "label": "Positive", "confidence": 83.2, "emoji": "😊" },
    { "rank": 2, "label": "Neutral",  "confidence": 12.5, "emoji": "😐" },
    { "rank": 3, "label": "Negative", "confidence": 4.3,  "emoji": "😞" }
  ],
  "timestamp": "2024-01-15 14:32:10"
}
```

---

## 🧪 Sample Inputs

### Image
Upload any `.jpg`, `.png`, or `.webp` photo. Good test cases:
- A cat or dog photo → "Egyptian_cat", "Labrador_retriever"
- A car → "Sports_car", "Racer"
- Food → "Pizza", "Cheeseburger"

### Text
| Input | Expected |
|---|---|
| "Absolutely love this product, incredible!" | Positive |
| "Terrible, broken on arrival, waste of money." | Negative |
| "Package arrived. Contents look as described." | Neutral |

---

## ⚙️ Configuration

Set environment variables to customise:

```bash
export SECRET_KEY="your-secret-key-here"   # Flask session secret
```

---

## 🤝 Code Quality

- **model.py** — all ML/AI logic, zero Flask imports
- **app.py** — routes only, delegates to model.py
- Docstrings on every function
- Input validation at both frontend (JS) and backend (Python)
- Session-based history (no database required)
- PEP-8 compliant Python

---

## 📦 Dependencies

| Package | Purpose |
|---|---|
| flask | Web framework |
| werkzeug | File upload utilities |
| numpy | Numerical operations |
| Pillow | Image preprocessing |
| nltk | VADER sentiment analyser |
| tensorflow | MobileNetV2 image model |
| scikit-learn | (optional) additional ML models |

---

*Built for internship portfolio demonstration · Smart AI Recognition System*
 
