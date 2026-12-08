# AI Nutrition Assistant

**Data & Systems Engineering · ETSIT-UPM**

![Python](https://img.shields.io/badge/Python%203-D4E5F7?style=flat-square&logo=python&logoColor=365C80)
![Generative AI](https://img.shields.io/badge/Generative%20AI-F7D5E3?style=flat-square)
![Flask](https://img.shields.io/badge/Flask-E5DAF5?style=flat-square&logo=flask&logoColor=70558E)

Collaborative academic project focused on the integration of artificial intelligence into web applications.

The application generates personalised nutrition plans based on age, physical activity, food preferences and dietary restrictions using the Groq API and the Llama 3.3 language model.

---

## Project workflow

### 📁 01 — User Profile

Collection of user information through an interactive web interface, including age, activity level, food preferences and dietary restrictions.

![HTML](https://img.shields.io/badge/HTML-D4E5F7?style=flat-square)
![CSS](https://img.shields.io/badge/CSS-D4E5F7?style=flat-square)
![User Input](https://img.shields.io/badge/User%20Input-D4E5F7?style=flat-square)

### 📁 02 — AI Integration

Processing user information and generating personalised nutritional recommendations through the Groq API and Llama 3.3 70B.

![LLM](https://img.shields.io/badge/LLM-F7D5E3?style=flat-square)
![Groq API](https://img.shields.io/badge/Groq%20API-F7D5E3?style=flat-square)
![Prompt Engineering](https://img.shields.io/badge/Prompt%20Engineering-F7D5E3?style=flat-square)

### 📁 03 — Nutrition Plan

Generation and presentation of personalised nutritional suggestions, including:

- Estimated daily calorie requirements.
- Macronutrient distribution.
- Daily meal plans.
- Dietary alternatives.
- Activity-based recommendations.
- Healthy snack suggestions.

![Flask](https://img.shields.io/badge/Flask-E5DAF5?style=flat-square)
![Markdown](https://img.shields.io/badge/Markdown-E5DAF5?style=flat-square)
![Dynamic Content](https://img.shields.io/badge/Dynamic%20Content-E5DAF5?style=flat-square)

---

## Project structure

| File | Description |
| :--- | :--- |
| `app.py` | Backend application and AI integration. |
| `templates/index.html` | User interface and styling. |
| `requirements.txt` | Python dependencies. |
| `.env.example` | Environment configuration template. |
| `.gitignore` | Files excluded from version control. |

---

## Getting started

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure the API key

Obtain your own API key from the [Groq Console](https://console.groq.com/keys).

Create a `.env` file by copying the provided template:

```bash
cp .env.example .env
```

Open the `.env` file and replace `your_api_key_here` with your own Groq API key.

```env
GROQ_API_KEY=your_api_key_here
```

Keep your API key private. The `.env` file must not be uploaded to GitHub.

### 3. Run the application

```bash
python3 app.py
```

Open the application in your browser:

[http://127.0.0.1:5000](http://127.0.0.1:5000)

## Technologies

`Python` · `Flask` · `Groq API` · `Llama 3.3` · `HTML` · `CSS` · `Markdown` · `Python-dotenv`

---

*Academic prototype for educational purposes. AI-generated nutritional recommendations do not replace professional medical or dietary advice.*
