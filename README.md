# Self project.
# Learning based on: https://google.github.io/adk-docs
# Getting started

# 1. Start virtual environment (mac) & install resources
> python -m venv .venv
> source .venv/bin/activate
> pip install google-adk

# 2. Create file inside each agent folder.
# Name: .env   
# Contents:
GOOGLE_GENAI_USE_VERTEXAI=0
GOOGLE_API_KEY=UPDATE_WITH_YOUR_KEY

# 3a. Run command and open browser, or
> adk web --port 8000
# Open brower: 
> localhost:8000

# 3b. Run command
> adk run agent001



