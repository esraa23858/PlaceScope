# 🍽️ PlaceScope: AI-Powered Restaurant Analysis

A bilingual (**Arabic / English**) web app. Type any restaurant or place name and PlaceScope fetches its live reviews from the **Google Places API**, analyzes them with **Gemini AI**, and returns:
- Pros and cons
- Popular dishes
- Price analysis
- A recommendation





## ✨ Features
- 🔍 Search any restaurant or place by name
- 📥 Live place data and reviews from the Google Places API
- 🧠 AI review analysis with Gemini: overall sentiment, pros and cons, recommendation
- 🍜 Popular dishes extracted from the reviews
- 💰 Price analysis
- 📊 Charts with Recharts: star distribution, positive/negative split, category ratings (radar)
- 🗺️ Map view of the location
- 🌐 Full Arabic / English interface (i18n)
- 📱 Responsive design with Tailwind CSS



## 🛠️ Tech Stack
| Layer | Technology |
|---|---|
| Frontend | React.js, Tailwind CSS, Recharts |
| Backend | Node.js, Express |
| Data | Google Places API (New) |
| AI | Google Gemini API |

## ▶️ How to Run Locally

**1. Backend**
```bash
cd AI-Server
npm install
```
Create `AI-Server/.env`:
```
PLACES_API_KEY=your_google_places_key
GEMINI_API_KEY=your_gemini_key
```
```bash
node server.js
```

**2. Frontend** (in a new terminal, from the project root)
```bash
npm install
npm start
```
Open http://localhost:3000

## 📁 Project Structure
```
PlaceScope/
├── AI-Server/          # Express backend (Places + Gemini)
│   └── server.js
├── src/
│   ├── components/     # SearchBar, Results, ChartsSection, ProsAndCons, MapView, ...
│   ├── services/       # API calls
│   └── i18n.js         # Arabic / English translations
└── public/
```

## 🔮 Future Improvements
- Compare several restaurants side by side
- Cache results to reduce API calls

## 👥 Team
Esraa Hindi 
