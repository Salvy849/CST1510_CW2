<div align="center">

# Earthquake Data App

**A Streamlit web app for students and analysts to explore recent earthquakes: log in, search and chart the data, edit records and ask an AI questions about it.**

[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/built%20with-Streamlit-ff4b4b.svg)](https://streamlit.io/)

<!-- Add your demo video link and screenshots here if your brief asks for them:
[Demo Video](https://link-to-video)

<img src="docs/screenshot-dashboard.png" alt="Dashboard screenshot" width="800">
-->

</div>

---

## About

The Earthquake Data App lets registered users explore recent earthquakes without writing code or SQL. They can search and sort the data, view a dashboard of metrics and charts, add, edit and delete records, and ask an AI assistant questions about the data.

The app uses the [USGS Earthquake Catalog API](https://earthquake.usgs.gov/fdsnws/event/1/): the 500 most recent earthquakes of magnitude 2.5 or more. Each record has seven columns: `time`, `place`, `mag`, `mag_type`, `depth_km`, `significance` and `tsunami`. The API is free and needs no key.

## Features

- **Secure login** – registration and sign-in with bcrypt-hashed passwords
- **SQLite database** – full CRUD using parameterised queries
- **Data page** – search, sort and filter the earthquakes by magnitude range
- **Dashboard page** – metrics and charts (rows and average per group, grouped by any text column)
- **Manage page** – add, edit and delete records
- **AI chat page** – ask questions about the data using *Groq* (through the `openai` library)
- **External data** – fetched from the USGS API and loaded into the database automatically

## Tech Stack

| Area | Tools |
|---|---|
| Language | Python 3.11 |
| Web app | Streamlit |
| Database | SQLite |
| Security | bcrypt, Streamlit secrets |
| Data | pandas, requests |
| AI | Groq API (via the `openai` library) |
| Testing | pytest |

## Getting Started

**Prerequisites:** Python 3.11+ and Git.

```bash
git clone https://github.com/Salvy849/CST1510_CW2.git
cd CST1510_CW2
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python fetch_data.py               # download the data
python load_data.py                # load it into the database
streamlit run main.py
```

Always start the app with `streamlit run main.py` from the project folder. Running `main.py` as a normal Python script will not open the app.

### Configuration

The AI page needs an API key (for example a free key from [console.groq.com](https://console.groq.com)). The key is stored in `.streamlit/secrets.toml`. **Never commit this file.**

1. Copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml`.
2. Put your key between the quotes, then restart the app:

```toml
AI_API_KEY = "your-key-here"
```

The app also accepts the key from an environment variable called `AI_API_KEY`. Without a key, every page except Ask AI still works.

### Running the tests

```bash
python -m pytest
```

The tests need no internet connection and no API key. They cover registration and login, the CRUD functions, the protection against unsafe column names and the AI module (using a stand-in client).

## Usage

1. **Register** a new account and **log in**.
2. Open the **Data** page to search, sort and filter the earthquakes.
3. Open the **Dashboard** page to see metrics and charts for any column.
4. Open the **Manage** page to add, edit or delete records.
5. Open the **Ask AI** page to ask questions about the data, such as "How many rows are there?" or "Which magnitude type has the most rows?".
<!-- Add more screenshots here if required:
<img src="docs/screenshot-login.png" alt="Login page" width="400"> <img src="docs/screenshot-chat.png" alt="Ask AI page" width="400">
-->

## Project Structure

```text
CST1510_CW2/
├── main.py              # Streamlit entry point (login / home)
├── pages/
│   ├── 1_Data.py        # Search, sort and filter the data
│   ├── 2_Dashboard.py   # Metrics and charts
│   ├── 3_Manage.py      # Add, edit and delete records
│   └── 4_Ask_AI.py      # AI chat assistant
├── app_model/
│   ├── db.py            # Database connection
│   ├── schema.py        # Table definitions
│   ├── users.py         # User registration and login
│   ├── records.py       # CRUD functions for records
│   ├── session.py       # Login state (st.session_state)
│   └── ai.py            # Talks to the AI service
├── DATA/                # raw.csv and the SQLite file (app.db is not committed)
├── tests/
│   └── test_project.py  # Automatic tests
├── fetch_data.py        # Downloads data from the USGS API
├── load_data.py         # Loads the data into SQLite
├── .streamlit/
│   ├── secrets.toml.example   # Template for the API key
│   └── secrets.toml           # Your API key (not committed)
├── requirements.txt
├── .gitignore
└── README.md
```

## Security

- Passwords are hashed and salted with **bcrypt**; plain-text passwords are never stored.
- All SQL uses **parameterised queries** to prevent SQL injection. Column names, which placeholders cannot protect, are checked against the table's real column list.
- The API key is kept in `.streamlit/secrets.toml`, which is listed in `.gitignore`.
- Protected pages call `require_login()`, which checks `st.session_state` and stops the page for logged-out users.

## Author

Mugabo Gloire Salvy · M01119638 · [GitHub](https://github.com/Salvy849)
Built for **CST1510**, Middlesex University.

## Acknowledgements

- **Data:** [USGS Earthquake Catalog API](https://earthquake.usgs.gov/fdsnws/event/1/)
- **Libraries:** [requests](https://docs.python-requests.org/en/latest/index.html), [Streamlit](https://docs.streamlit.io/), [bcrypt](https://pypi.org/project/bcrypt/), [pandas](https://pandas.pydata.org/), [openai](https://pypi.org/project/openai/), [pytest](https://docs.pytest.org/)
- **Generative AI:** Claude (Anthropic) was used for the hardest part of the project, the Week 12 AI assistant (`app_model/ai.py` and the Ask AI page). It helped design the data summary that is sent to the AI with each question, the chat history handling, the error handling, and the tests that use a stand-in client. It also helped with the Streamlit pages, the login state, the automated tests and debugging.
