# COVID-19 Data Dashboard and AI Assistant

This project is an interactive web application developed using Python,
Streamlit and SQLite for the CST1510 coursework.

It allows users to explore COVID-19 statistics from different countries,
compare data through interactive charts, manage database records and
ask an AI assistant questions about the dataset.

## Data Source

The COVID-19 dataset is retrieved from an external API.

API link: [INSERT API LINK]

The dataset contains information about countries, continents,
confirmed cases, deaths, recoveries, tests, population and active cases.

## Features

- User registration and login
- Password hashing using bcrypt
- Interactive data tables
- Searching, filtering and sorting records
- Dashboard with charts and statistics
- Adding, editing and deleting records
- AI assistant powered by Groq
- Conversation history
- Automated testing using pytest

## How to Run the Application

Open the project folder in VS Code and run the following commands
in the terminal.

### 1. Install the required libraries

```bash
python -m pip install -r requirements.txt
```

### 2. Download the dataset

```bash
python fetch_data.py
```

### 3. Load the data into the database

```bash
python load_data.py
```

### 4. Start the application

```bash
streamlit run main.py
```

Register a new account or log in with an existing account to access
the application.

## AI Assistant Configuration

Create an API key using Groq Console:

https://console.groq.com/

Copy the file `.streamlit/secrets.toml.example` to
`.streamlit/secrets.toml` and enter your API key.

```toml
API link: [Disease.sh COVID-19 API](https://disease.sh/v3/covid-19/countries)
```

The secrets.toml file must remain private and must never be
uploaded to GitHub.

The AI assistant uses a summary of the dataset to answer questions.
It can also respond to follow-up questions using conversation history.

## Automated Testing

Run the following command to execute the automated tests:

```bash
python -m pytest
```

The project contains 12 automated tests covering user authentication,
password validation, database operations and AI functionality.

The tests use temporary databases and a simulated AI client.

## Project Structure

| File or Folder | Purpose |
|---|---|
| fetch_data.py | Retrieves COVID-19 data from the API |
| load_data.py | Loads the CSV data into SQLite |
| main.py | Home page, registration and login |
| pages/1_Data.py | Displays, searches and filters records |
| pages/2_Dashboard.py | Displays interactive charts and statistics |
| pages/3_Manage.py | Adds, edits and deletes records |
| pages/4_Ask_AI.py | Provides the AI chatbot interface |
| app_model/db.py | Handles database connections |
| app_model/schema.py | Creates database tables |
| app_model/users.py | Handles registration and authentication |
| app_model/records.py | Handles database operations |
| app_model/session.py | Manages login sessions |
| app_model/ai.py | Handles AI requests and data summaries |
| tests/test_project.py | Contains automated tests |
| requirements.txt | Lists the required Python libraries |
| .gitignore | Excludes private and unnecessary files |

## Technologies Used

- Python
- Streamlit
- SQLite
- Pandas
- Requests
- Bcrypt
- OpenAI Python library
- Groq API
- Pytest

## Module

CST1510 – Coursework 2