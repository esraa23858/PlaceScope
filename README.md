🍽️ PlaceScope: AI-Powered Restaurant Analysis

A React web app that pulls real-time restaurant reviews from the Google Places API and uses the Gemini API to run sentiment analysis, producing pros, cons, and recommendations shown in interactive charts.

✨ Features
🔍 Search for any restaurant by name
📥 Fetch live reviews through the Google Places API
🧠 Run AI sentiment analysis with Gemini
✅ Generate pros, cons, and recommendations automatically
📊 Show results in interactive charts (Recharts)
📱 Responsive UI built with Tailwind CSS
🛠️ Tech Stack
Layer	Technology
Frontend	React.js, Tailwind CSS
Charts	Recharts
Data	Google Places API
AI	Gemini API

⚙️ How It Works
The user enters a restaurant name
The app fetches its details and reviews from the Google Places API
The reviews go to Gemini with a structured prompt
Gemini returns the sentiment, pros, cons, and recommendations
The results appear as cards and charts

🔮 Future Improvements
Compare several restaurants side by side
Support Arabic reviews
Cache results to reduce API calls
