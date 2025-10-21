Sentiment Analysis App with Streamlit & Gemini AI
Created October 2025 — Summary & Troubleshooting Log

📋 Project Overview
A lightweight web application that performs text sentiment analysis using Google’s Gemini 2.5 Flash model, built with Streamlit and deployed on Streamlit Community Cloud.
This project evolved from an initial prototype using OpenAI’s GPT API to a fully functional app powered by Gemini, showcasing both AI product development and deployment best practices.

🛠️ Tech Stack
Layer	Technology
Frontend	Streamlit
AI Model	Google Gemini 2.5 Flash
Deployment	Streamlit Community Cloud
Version Control	Git + GitHub
🚀 Features
Text input for sentiment classification

Categorizes responses as Positive, Negative, or Neutral

Clean, minimal Streamlit interface

Error handling for API and environment issues

Deployed with secret management on Streamlit Cloud

📁 Project Structure
text
sentiment-analysis-app/
├── app.py              # Main Streamlit app
├── requirements.txt    # Python dependencies
├── .gitignore          # Git ignore rules
└── .env                # Environment variables (local dev)
🧩 Full Troubleshooting Timeline
1. Deprecated openai.ChatCompletion Error
Error:
You tried to access openai.ChatCompletion, but this is no longer supported in openai>=1.0.0

Fix:
Switched to the updated OpenAI SDK pattern introduced after version 1.0:

python
from openai import OpenAI
client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Analyze this sentiment"}]
)
Reference — OpenAI API Error Docs​

2. OpenAI Authentication Error (401)
Error:
openai.AuthenticationError: Incorrect API key provided

Cause: Invalid or expired API key (keys starting with sk-proj were project tokens).
Fix:

Generated a valid sk-... key.

Stored it in .env:

text
OPENAI_API_KEY=sk-valid-key
Loaded securely via dotenv:

python
from dotenv import load_dotenv
load_dotenv()
3. .env File Not Loading
Error: Environment variable returning None.

Fix:

Installed python-dotenv.

Added from dotenv import load_dotenv at the top of the Python file.

Verified placement of .env inside project root directory.

4. Migrating to Gemini
After stabilizing with OpenAI, the project switched to Google’s Gemini 2.5 Flash.
Installation:

bash
pip install google-generativeai streamlit
Updated Code:

python
import os
import streamlit as st
import google.generativeai as genai

api_key = st.secrets["GEMINI_API_KEY"]
genai.configure(api_key=api_key)

if st.button("Analyze Sentiment"):
    model = genai.GenerativeModel("gemini-2.5-flash")
    prompt = f"Is this text Positive, Negative, or Neutral? Text: '{user_input}'"
    response = model.generate_content([prompt])
    st.write("Sentiment:", response.text.strip())
Reference: Gemini API Quickstart – Google Developers.​

5. Gemini API Model Not Found (404)
Error:
NotFound: 404 models/gemini-1.5-flash is not found for API version v1beta

Cause: The gemini-1.5-flash model was deprecated for v1beta.
Fix:

Listed available models:

python
for m in genai.list_models():
    print(m.name)
Updated to use:

python
model = genai.GenerativeModel("gemini-2.5-flash")
Reference: Gemini API Troubleshooting Guide.​

6. Streamlit Cloud Deployment Error
Error:
ModuleNotFoundError: No module named 'dotenv'

Fix:

Removed python-dotenv from requirements.txt (Cloud environment manages secrets natively).

Used Streamlit’s built-in Secrets Management:

python
api_key = st.secrets["GEMINI_API_KEY"]
Configured key in app settings under “Secrets”.

Reference: Streamlit Secrets Docs.​

7. Git & Deployment Setup
Actions:

bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/username/sentiment-analysis-app.git
git push -u origin main
Then connected the repo to Streamlit Cloud for auto-deploys.

Reference: Streamlit Deployment Guide.​

📦 Dependencies
text
streamlit
google-generativeai
🔐 Environment Setup
Local Development
.env

text
GEMINI_API_KEY=your_local_api_key
Streamlit Cloud
.streamlit/secrets.toml

text
GEMINI_API_KEY="your_cloud_api_key"
🚀 Deployment Steps
Prepare files

app.py, requirements.txt, .gitignore

Initialize Git

Add and push to GitHub

Deploy on Streamlit Cloud

Connect to GitHub repo

Add key under Settings → Secrets

Enable automatic redeploys

🎯 Key Learnings
Model Versions: Gemini models are versioned (1.5 → 2.5). Always check current versions.

Deployment Environments Differ: Local .env vs. Streamlit’s secrets.toml.

Better Error Handling: API failures should be wrapped in try-catch.

Security: Never commit .env or secrets.toml to GitHub.

Modular Initialization: Create model instances inside actions to avoid reload issues.

🔗 Useful Links
Resource	URL
Live App	(Streamlit Cloud URL)
GitHub Repo	https://github.com/mokashis/sentiment-analysis-app
Gemini API Docs	https://ai.google.dev/
Streamlit Docs	https://docs.streamlit.io
📝 Next Steps
Add confidence scores to model output

Support multiple languages

Integrate visual sentiment trends

Add batch text upload feature

Enable user feedback loop

Created with:
Streamlit + Gemini AI API
Deployed on Streamlit Community Cloud
Version 1.0 — October 2025

