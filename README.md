
# 🏥 HealthX: AI-Powered Medical Assistance Platform

**HealthX** is an open-source, AI-integrated health platform built with Flask that makes essential medical services more accessible and intelligent for the general public. It provides a multilingual AI chatbot, smart lab report analysis, organ donation/finder services, emergency ambulance booking, predictive tools, and more—all under one modern, user-friendly dashboard.


## 🌟 Key Features

### 🤖 Multilingual AI Chatbot
- Powered by large language models via OpenRouter.
- Conversational health assistant for quick help, tips, and first-aid guidance.
- Supports multiple languages (using Flask-Babel).

### 📊 AI Smart Report Analyzer
- Upload PDF lab reports.
- Automatically extracts and processes text.
- Uses Google Gemini API to analyze results and return structured health data, risks, and suggestions.

### ⏱️ Predictive Response Time Estimator
- Predicts emergency ambulance arrival time using Google Maps API.
- Sends the user's medical profile directly to hospitals via email on booking.

### 🚑 Ambulance Booking
- Live ETA calculation based on your geolocation.
- Route optimization for quicker service.

### 🧬 Organ Donor Registry & Search
- Users can register as donors.
- Other users can search donors based on HLA and location.
- Organ donor APIs are open for integration.

### 💬 Community Forum
- View and submit reviews for hospitals.
- Rate cleanliness, doctors, staff, and pricing.
- Upload proof photos to increase trustworthiness.

### 💊 Drug Ingredient Checker
- CSV-powered search for drug contents and usage.
- Auto-suggests drug names while typing.

### 📅 Health Dashboard
- See your health insurance info, recent claims, and upcoming appointments.
- Supports Ayushman Bharat & State Insurance mock data.

![WhatsApp Image 2025-08-05 at 16 33 07_723a9bea](https://github.com/user-attachments/assets/7298b629-88cc-470a-8eed-d778a71e10b9)
![WhatsApp Image 2025-08-05 at 16 31 47_dda7e85b](https://github.com/user-attachments/assets/de044b07-5b5d-4734-ab35-df050df61d4d)
![WhatsApp Image 2025-08-05 at 11 25 01_76f7f768](https://github.com/user-attachments/assets/ae1ba334-9bff-4c01-9272-3c0fea1ec551)

## 🔧 Tech Stack

- **Backend:** Flask, Flask-SQLAlchemy, Flask-Babel
- **Frontend:** HTML, Jinja2, Bootstrap (via templates)
- **AI & NLP:** OpenRouter (Qwen, GPT-based), Gemini Pro (Google)
- **APIs:** Google Maps, Dialogflow, SMTP
- **Database:** SQLite
- **Model:** Life expectancy predictor via trained `joblib` model
- **File Handling:** PyPDF2 (PDF extraction), secure upload


## 📁 Project Structure


├── app.py                # Main Flask application
├── templates/            # HTML templates
├── static/               # CSS, JS, image assets
├── uploads/              # Folder for uploaded reports
├── drug_data.csv         # Drug checker dataset
├── life_expectancy_model.pkl  # Trained prediction model
├── .env                  # Environment variables (not committed)
└── README.md             # You're reading it!


## 🚀 Getting Started

### 1. Clone the Repository


git clone https://github.com/yourusername/healthx.git
cd healthx


### 2.Configure `.env`


FLASK_APP=app.py
FLASK_ENV=development
OPENROUTER_API_KEY=your_openrouter_api_key
GEMINI_API_KEY=your_gemini_api_key
GOOGLE_MAPS_API_KEY=your_maps_api_key
EMAIL_SENDER=your_email@example.com
EMAIL_PASSWORD=your_app_password
SMTP_SERVER=smtp.mail.yahoo.com
SMTP_PORT=465


### 3. Install Dependencies


pip install -r requirements.txt


### 4. Run the App


python app.py


Open in browser: `http://127.0.0.1:5000/`



## 📦 Dependencies

Flask
Flask-Babel
Flask-SQLAlchemy
python-dotenv
googlemaps
openai
google-cloud-dialogflow
PyPDF2
joblib
pandas
numpy


(Install using `pip install -r requirements.txt`)


## 🛡️ Security Tips

* **Never commit your `.env` file.** Use `.gitignore`.
* Always use **App Passwords** for SMTP (Yahoo/Gmail).
* Ensure `debug=True` is disabled in production.


## 🤝 Contributing

Pull requests and contributions are welcome! Whether it’s improving a feature, fixing a bug, or adding new capabilities—HealthX thrives with community support.


## 📄 License

This project is licensed under the MIT License. See `LICENSE` for details.


## 🙏 Acknowledgements

* Google Gemini & Maps APIs
* OpenRouter LLM gateway
* Flask & Open Source Community

> Empowering lives with intelligent, accessible healthcare – one feature at a time.
