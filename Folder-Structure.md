## Project Structure

```
ML-Model-Comparison-Toolkit/
│
├── backend/
│   ├── app/
│   │   ├── api/           # API endpoints (compare, preprocess, train, etc.)
│   │   ├── data/          # Uploaded Datasets (raw, interim, processed)
│   │   ├── models/        # ML models and pipelines
│   │   ├── reports/       # Generated reports
│   │   ├── services/      # Core logic/services - ML logic
│   │   └── utils/         # Utility functions
│   ├── config.yaml        # Backend configuration
│   ├── requirements.txt   # Python dependencies
│   └── .env               # Environment variables
│
├── frontend/
│   ├── public/            # Static files
│   ├── src/
│   │   ├── assets/        # Images,icons,fonts
│   │   ├── components/    # React components - Reusable UI components
│   │   ├── context/       # React context providers
│   │   ├── pages/         # Page components - Main views
│   │   ├── services/      # API calls
│   │   ├── styles/        # CSS/SCSS files
│   │   ├── utils/         # Utility functions
│   │   ├── App.js         # Main app component
│   │   └── index.js       # Entry point
│   ├── package.json       # Node dependencies
│   └── .env               # Environment variables
│
├── LICENSE
└── README.md
```
