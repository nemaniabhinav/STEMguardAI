# STEMGuard AI — Interactive Demo

A classical light-theme equipment monitoring and explainable anomaly-detection demo built with React, TypeScript, Vite, Recharts, and Lucide icons.

## Features
- Responsive equipment health dashboard
- Interactive sample sensor data and normal/anomaly scenarios
- Temperature and vibration time-series visualization
- Rule-based demo threshold detection with evidence and uncertainty notes
- CSV import for data with `temperature`, `vibration`, `current`, and `pressure` columns (optional `time`/`timestamp` column)
- Export a JSON diagnostic demo report
- No API keys or environment variables required

## Run locally

```bash
npm install
npm run dev
```

## Build for production

```bash
npm run build
npm run preview
```

## Deploy to Vercel
1. Push this project folder to a GitHub repository.
2. In Vercel, select **Add New → Project** and import the repository.
3. Framework preset: **Vite**. Build command: `npm run build`. Output directory: `dist`.
4. Deploy. No environment variables are required.

## CSV format

Use a header row with these columns (case-insensitive):

```csv
time,temperature,vibration,current,pressure
09:00,64.1,3.1,8.5,3.0
09:10,71.8,7.2,9.7,2.7
```

## Important demo limitations

This prototype uses illustrative sample data and transparent threshold rules. It is not connected to live equipment, does not train or call a production ML model, and does not provide certified fault diagnosis or safety guidance. Replace sample thresholds with validated, equipment-specific limits and evaluate models against representative labeled data before any real-world use.
