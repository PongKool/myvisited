# myvisited

Record and rate your visits.

A lightweight Streamlit web application for logging visited places, organizing them by category, and saving ratings directly to a CSV file in this GitHub repository via PyGithub. https://myvisited.streamlit.app/

## Repository Structure

| File / Folder | Description |
| :--- | :--- |
| `visited.py` | Main Streamlit application for recording, categorizing, and rating visits. |
| `visited_places.csv` | Persistent data store containing logged places and ratings, updated directly from the app. |
| `requirements.txt` | Python dependencies required to run the app (includes `PyGithub` and Streamlit). |
| `.github/workflows/` | GitHub Actions workflow to keep the deployed Streamlit Community Cloud app awake. |

## How It Works

1. Users submit or update visit entries (with categories and ratings) through the Streamlit interface in `visited.py`.
2. Changes are committed back to `visited_places.csv` in this repository using `PyGithub`.
3. A scheduled GitHub Actions workflow under `.github/workflows/` periodically pings the deployed app to prevent it from going to sleep.

## Getting Started

### Prerequisites

* Python 3.9+
* A GitHub Personal Access Token (with repository write permissions) for committing updates to `visited_places.csv`.
