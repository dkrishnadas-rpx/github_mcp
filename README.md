 Steps run github-mcp

From root directory:

- cd servers/src/git/mcp_git_assistant

- uv .venv

- uv pip install -r requirements.txt

- uvicorn api:app --reload --port 8001

**Sample curl command:**

curl -X POST http://localhost:8001/chat \\n  -H "Content-Type: application/json" \\n  -d '{"prompt":"Feature enhanceent to be done for the project https://github.com/Surya99941/medha_vision is adding additional report details with precise mentioning of the issue. What is are the impact of implementing this new feature in the existing Medha-Vision webapp? Analyse the code in the repo and provide a breif impact analysis "}'
