# Weather App

A full-stack weather search app: type a city and get its current temperature and conditions, served through a small Express API that keeps the weather API key on the server.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-000000?logo=vercel)

## Features

- Search current weather by city name (temperature in °C, condition text and condition icon)
- Backend proxy to [WeatherAPI.com](https://www.weatherapi.com/), so the API key never reaches the browser
- Light / dark theme toggle in the header
- Friendly error pop-ups (SweetAlert2) for an empty search or an unknown city
- Express server packaged for serverless deployment on Vercel (`server/vercel.json`)

## Tech stack

| Layer    | Tech |
|----------|------|
| Frontend | React 18.2, React Router 6.11, Axios, SweetAlert2 11.7, Create React App (react-scripts 5.0.1) |
| Backend  | Node.js, Express 4.18, node-fetch 3.3, dotenv 16, CORS |
| External | WeatherAPI.com current-weather endpoint |
| Hosting  | Vercel (`@vercel/node`) |

## Project structure

```
WeatherApp/
├── client/                 # React frontend (Create React App)
│   ├── public/
│   └── src/
│       ├── api/            # Axios instance + getWeather()
│       ├── components/     # Header, Home, WeatherSearch, WeatherResult, Footer
│       └── icons/
└── server/                 # Express API
    ├── Controllers/        # searchWeather.js – calls WeatherAPI.com
    ├── Routes/             # SearchRouter.js
    ├── index.js
    └── vercel.json
```

## Getting started

### Prerequisites

- Node.js 18+ and npm
- A free API key from [weatherapi.com](https://www.weatherapi.com/)

### 1. Clone

```bash
git clone https://github.com/Ritikpcl/WeatherApp.git
cd WeatherApp
```

### 2. Backend

```bash
cd server
npm install
# create server/.env (see table below)
npm start            # runs nodemon index.js on http://localhost:5000
```

| Variable          | Description |
|-------------------|-------------|
| `WEATHER_API_KEY` | Your WeatherAPI.com API key |
| `PORT`            | Optional, port for the Express server (default `5000`) |

### 3. Frontend

```bash
cd client
npm install
npm install axios    # used by src/api/weatherApi.js
npm start            # http://localhost:3000
```

The API base URL is set in `client/src/api/weatherApi.js`. To use your local backend, change `baseURL` to `http://localhost:5000/`.

Other scripts: `npm run build` (production build), `npm test`.

## API endpoints

| Method | Path                     | Purpose |
|--------|--------------------------|---------|
| GET    | `/`                      | Health check – returns "Server is running successfully!" |
| GET    | `/weather/search/:query` | Current weather for the city in `:query` (proxied from WeatherAPI.com) |

## Future improvements

- Read the API base URL from an environment variable (`REACT_APP_API_URL`) instead of hard-coding it
- Add a multi-day forecast and a °C / °F toggle
- Remember the last searched city

## Author

**Ritik Panchal** — [GitHub](https://github.com/Ritikpcl) · [LinkedIn](https://www.linkedin.com/in/ritik-panchal-9444b0240/)
