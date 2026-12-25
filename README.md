# IT service desk triage agent

Turns a short IT ticket into a triage card and a draft reply. It covers VPN, email and software requests,
and sends everything else to a person. The company and tickets are made up.

Python rules choose the action. An open-weight model (`gpt-oss-20b` on Groq) reads the ticket and words the reply.

1. **Extract:** `get_facts()` finds the category, problem and platform.
2. **Call read-only tools:** `search_runbooks()` and `get_service_status()`.
3. **Choose and route:** `choose_action()` sends steps, asks a question or escalates.
4. **Draft:** `write_reply()` words the approved steps and checks the result.
5. **Save:** `save_case()` keeps the ticket, facts and reviewer's edits.

## Run it

```bash
pip install -r requirements.txt
streamlit run triage_app.py
```

To use the model, paste a key from https://console.groq.com into the sidebar. Never put a key in these files.
