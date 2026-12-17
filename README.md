# Earthquake Data Manager & AI Assistant

A Streamlit app that lets users securely log in, manage earthquake records in a database, view a dashboard of charts, and ask an AI assistant questions about the data. It is built for students and small teams who want a simple way to store, explore, and query real-world seismic data.

**Data:** https://earthquake.usgs.gov/fdsnws/event/1/query

## Run it



To use the Ask AI page, copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and put your key in it (never upload that file).

## What is in it

| File | Job |
|---|---|
| `fetch_data.py` | gets the data from the API |
| `load_data.py` | copies it into the database |
| `main.py`, `pages/` | the Streamlit app |
| `app_model/` | the code: database, users, data, login state, AI |