# 🛡️ AI Strategic Decision Support System

An AI-powered **Strategic Decision Support System** developed to monitor defense-related threats, analyze country-wise threat levels, display defense news, visualize threat locations, and provide AI-based strategic insights.

The project is built using **Python and Streamlit** and integrates **Google Gemini AI** and the **GNews API** to provide an interactive decision-support dashboard.

---

## 📌 Project Overview

The **AI Strategic Decision Support System** is designed as a centralized platform for exploring defense and geopolitical threat information.

The system provides multiple modules through a simple web-based interface:

* 📊 Interactive Threat Dashboard
* 🌍 Country-wise Threat Analysis
* 📰 Latest Defense News
* 🤖 AI Defense Assistant
* 🗺️ Global Threat Map
* 🔍 Country Search
* 📈 Threat Trend Visualization
* ℹ️ Project Information

The system is intended for **educational and decision-support purposes** and demonstrates how data visualization, external APIs, and Generative AI can be integrated into a single Python application.

---

## 🎯 Objectives

The main objectives of this project are:

1. To provide an interactive platform for monitoring defense-related threats.
2. To analyze predefined threat scores for selected countries.
3. To visualize threat information using charts and graphs.
4. To retrieve current defense-related news using an external news API.
5. To provide AI-powered analysis through Google Gemini.
6. To visualize monitored countries geographically.
7. To demonstrate the integration of AI, APIs, data processing, and visualization in a single application.

---

## ✨ Features

### 📊 1. Interactive Dashboard

The dashboard provides an overview of the current threat situation.

It displays:

* Overall threat level
* Number of active alerts
* Number of monitored countries
* Country-wise threat scores
* Threat distribution
* Threat data table
* Country search
* Threat trend

The dashboard uses **Pandas**, **Matplotlib**, and **Streamlit** for data processing and visualization.

---

### 🌍 2. Threat Analysis

The Threat Analysis module allows users to select a country and view its threat information.

Currently monitored countries include:

* 🇮🇳 India
* 🇨🇳 China
* 🇵🇰 Pakistan
* 🇺🇸 USA
* 🇷🇺 Russia

For each country, the system provides:

* Threat Level
* Threat Score
* Current Status
* Military Score
* Cyber Score
* Border Score
* Internal Security Score

Threat levels are displayed using visual indicators such as:

* 🟢 Low
* 🟡 Medium
* 🔴 High

---

### 📰 3. Defense News

The News module retrieves defense-related news using the **GNews API**.

The system displays:

* Article title
* Article description
* News source
* Link to the complete article

The API key is stored in an environment variable rather than directly inside the source code.

---

### 🤖 4. AI Defense Assistant

The AI Assistant uses **Google Gemini 2.5 Flash** to analyze user questions related to:

* Defense
* Military
* Cybersecurity
* Strategic situations

The AI is instructed to organize its response into:

1. Summary
2. Threat Level
3. Possible Impact
4. Recommendation

Users can enter their question through the Streamlit interface and receive an AI-generated response.

---

### 🗺️ 5. Global Threat Map

The Threat Map module provides a geographical visualization of monitored countries.

The map uses:

* Latitude
* Longitude
* Country
* Threat Score

The map is generated using Streamlit's mapping functionality.

---

## 🏗️ System Architecture

```text
                    ┌──────────────────────────┐
                    │        User              │
                    └────────────┬─────────────┘
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │   Streamlit Web Interface│
                    └────────────┬─────────────┘
                                 │
          ┌──────────────────────┼──────────────────────┐
          │                      │                      │
          ▼                      ▼                      ▼
 ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
 │    Dashboard    │    │ Threat Analysis │    │   Threat Map    │
 └─────────────────┘    └─────────────────┘    └─────────────────┘
          │                      │
          ▼                      ▼
 ┌─────────────────┐    ┌─────────────────┐
 │ Pandas/Charts   │    │ Threat Dataset  │
 └─────────────────┘    └─────────────────┘

          ┌──────────────────────┬──────────────────────┐
          │                                             │
          ▼                                             ▼
 ┌─────────────────┐                         ┌─────────────────┐
 │  Defense News   │                         │  AI Assistant   │
 └────────┬────────┘                         └────────┬────────┘
          │                                           │
          ▼                                           ▼
 ┌─────────────────┐                         ┌─────────────────┐
 │   GNews API     │                         │  Google Gemini  │
 └─────────────────┘                         └─────────────────┘
```

---

## 🛠️ Technologies Used

| Technology       | Purpose                            |
| ---------------- | ---------------------------------- |
| Python           | Core programming language          |
| Streamlit        | Web application and user interface |
| Pandas           | Data processing and DataFrames     |
| Matplotlib       | Data visualization                 |
| Google Gemini AI | AI-powered analysis                |
| GNews API        | Defense news retrieval             |
| Requests         | HTTP API requests                  |
| python-dotenv    | Environment variable management    |

---

## 📁 Project Structure

```text
threats-analysis/
│
├── app.py
├── requirements.txt
├── runtime.txt
├── .gitignore
└── .env
```

### `app.py`

The main application file containing all application modules:

* Dashboard
* Threat Analysis
* News
* AI Assistant
* Threat Map
* About

### `requirements.txt`

Contains all Python packages required to run the application.

### `runtime.txt`

Specifies the Python runtime version:

```text
python-3.12
```

### `.gitignore`

The project excludes the `.env` file from Git tracking to prevent API credentials from being committed.

### `.env`

The environment file stores API credentials locally.

Example:

```env
GOOGLE_API_KEY=your_google_api_key
NEWS_API_KEY=your_gnews_api_key
```

**Never upload your actual API keys to GitHub.**

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/ManishGautam422/threats-analysis.git
```

### 2. Open the Project

```bash
cd threats-analysis
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

### Windows

```bash
venv\Scripts\activate
```

### macOS / Linux

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 API Configuration

Create a `.env` file in the project root directory.

```env
GOOGLE_API_KEY=your_google_api_key
NEWS_API_KEY=your_gnews_api_key
```

The application loads these values using `python-dotenv`.

---

## ▶️ Running the Application

Run the following command:

```bash
streamlit run app.py
```

After running the command, Streamlit will provide a local URL in the terminal.

Open the URL in your browser to access the application.

---

## 📊 Current Threat Data

The current application uses predefined threat scores for demonstration.

| Country  | Threat Score | Level  |
| -------- | -----------: | ------ |
| India    |           20 | Low    |
| China    |           60 | Medium |
| Pakistan |           90 | High   |
| USA      |           15 | Low    |
| Russia   |           50 | Medium |

> **Note:** These values are currently predefined in the application and should not be interpreted as real-time intelligence or official threat assessments.

---

## 🔄 Application Workflow

```text
User Opens Application
          │
          ▼
    Streamlit Interface
          │
          ▼
    Select a Module
          │
    ┌─────┼─────┬─────────┬──────────┐
    ▼     ▼     ▼         ▼          ▼
Dashboard │    News    AI Assistant Threat Map
          │
          ▼
   Threat Analysis
          │
          ▼
    Display Results
```

---

## 🔐 Security

The project uses environment variables for API credentials.

The `.env` file is included in `.gitignore` so that sensitive API keys are not stored in the public repository.

However, users should ensure that API keys are never exposed in source code, screenshots, logs, or public repositories.

---

## ⚠️ Limitations

The current version has some limitations:

* Threat scores are predefined rather than generated from a live intelligence dataset.
* Only five countries are currently included in the threat analysis.
* Threat scores are demonstration values.
* News availability depends on the GNews API.
* AI responses depend on the Google Gemini API.
* The system is not connected to classified or official defense intelligence sources.
* The application should not be used as an authoritative military or security decision-making system.

---

## 🚀 Future Scope

The project can be further enhanced by adding:

* Real-time threat intelligence feeds
* More countries and regions
* Historical threat datasets
* Machine Learning-based threat prediction
* Automated threat scoring
* Real-time alerts and notifications
* Advanced cybersecurity threat detection
* Interactive geographical threat layers
* Database integration
* User authentication
* Role-based access control
* Advanced analytics dashboards
* Historical trend analysis
* Integration with additional reliable data sources

---

## 🎓 Project Information

**Project:** AI Strategic Decision Support System

**Developer:** Pallavi Vimal


**Technology:** Python + Streamlit + Generative AI

Disclaimer
This project is developed for **educational, research, and demonstration purposes**.

The threat scores and assessments displayed by the current system are predefined demonstration data and should not be considered official intelligence, military assessments, or real-world security predictions.

The AI-generated responses are also intended for informational purposes and should not be treated as professional or operational military advice.

---

## 👨‍💻 Developer

**Pallavi Vimal **

AI/ML Student & Developer

GitHub: [pallavivimal440](https://github.com/pallavivimal440)

---

## ⭐ Acknowledgement

This project demonstrates the practical integration of:

**Python + Data Analysis + Data Visualization + APIs + Generative AI + Streamlit**

into an interactive Strategic Decision Support System.
