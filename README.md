# COVID-19 Data Dashboard and AI Assistant

This project is an interactive web application developed using Python,
Streamlit and SQLite as part of CST1510 Coursework 2.

The application allows users to explore COVID-19 statistics from different
countries, compare data using interactive charts, manage database records
and ask an AI assistant questions about the dataset.

## Data Source

The COVID-19 dataset is retrieved from the Disease.sh API.

API link: https://disease.sh/v3/covid-19/countries

The dataset contains the following information:

- Country
- Continent
- Confirmed cases
- Deaths
- Recovered cases
- Number of tests
- Population
- Active cases

The data is downloaded using Python, saved as a CSV file and loaded
into an SQLite database.

## Research Question

Which continent has the highest average number of COVID-19 cases
per country or territory?

The dashboard groups records by continent and calculates the average
number of confirmed cases for each continent.

Based on the dataset used during development, Europe had the highest
average number of confirmed cases per record.

## Features

- User registration and login
- Password hashing using bcrypt
- User session management
- Interactive data tables
- Searching, filtering and sorting records
- Dashboard with interactive charts and statistics
- Adding, editing and deleting database records
- AI assistant powered by Groq
- Conversation history and clear chat functionality
- Automated testing using pytest

## How to Run the Application

Open the project folder in VS Code and run the following commands
in the terminal.

### 1. Create a virtual environment

```powershell
python -m venv .venv
```

### 2. Activate the virtual environment

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install the required libraries

```powershell
python -m pip install -r requirements.txt
```

### 4. Download the dataset

```powershell
python fetch_data.py
```

### 5. Load the data into the database

```powershell
python load_data.py
```

This creates the SQLite database and loads the downloaded records.

Running load_data.py again replaces the existing records table,
so any changes made to those records should be backed up first.

### 6. Start the application

```powershell
python -m streamlit run main.py
```

Open the local URL displayed in the terminal.

Register a new account or log in with an existing account to access
the application.

## Application Pages

### Home

Allows users to register, log in and log out of the application.

### Data

Displays COVID-19 records and allows users to search, filter and
sort the dataset.

### Dashboard

Displays statistical summaries and interactive charts.

Users can select different categories and numerical measurements
to explore the dataset and compare continents.

### Manage

Allows users to perform CRUD operations:

- Create new records
- Read existing records through the Data page
- Update existing records
- Delete records using a confirmation checkbox

### Ask AI

Allows users to ask questions about the dataset using natural language.

The assistant receives a summary of the dataset and uses conversation
history to answer follow-up questions.

## AI Assistant Configuration

The application uses the Groq API through the OpenAI Python library.

The configured model is `openai/gpt-oss-120b`.

Create an API key using the Groq Console:

https://console.groq.com/

Copy the file `.streamlit/secrets.toml.example` to
`.streamlit/secrets.toml`.

Enter your API key using the following format:

```toml
AI_API_KEY = "your-groq-api-key"
```

Replace the example value with your personal Groq API key.

The application can also read the API key from an environment
variable called `AI_API_KEY`.

The secrets.toml file must remain private and must never be
uploaded to GitHub.

The AI assistant uses statistical information and sample records
from the dataset. Its answers should be checked against the
original data where possible.

## Automated Testing

Run the following command to execute the automated tests:

```powershell
python -m pytest
```

The project contains 12 automated tests covering:

- User registration and login
- Incorrect password handling
- Duplicate username validation
- Password hashing
- Minimum password length
- Adding, updating and deleting records
- Searching database records
- Invalid column handling
- Dataset summary generation
- AI request handling
- Missing API key handling

The tests use temporary databases and a simulated AI client.

All 12 automated tests passed during development.

## Project Structure

| File or Folder | Purpose |
|---|---|
| fetch_data.py | Retrieves COVID-19 data from the external API |
| load_data.py | Loads CSV records into SQLite |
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
| DATA/raw.csv | Stores the downloaded COVID-19 dataset |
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

## Limitations

- The application uses a downloaded snapshot of the dataset.
- An internet connection is required to download new data and
  communicate with the AI assistant.
- The AI assistant requires a valid Groq API key.
- AI-generated answers depend on the information available in
  the dataset summary.

## Module

CST1510 – Software Development Project

Coursework 2 – COVID-19 Data Dashboard and AI Assistant