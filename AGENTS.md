# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is an **Azure AI Foundry sample** — a single Python script (`run_model.py`) that calls the Azure OpenAI API (deployment `o4-mini`) to generate chat completions. See `INSTRUCTIONS.md` for the original Azure-provided guide.

### Running the application

```bash
python3 run_model.py
```

The script reads credentials from environment variables with hardcoded fallback defaults:
- `ENDPOINT_URL` — Azure OpenAI endpoint
- `DEPLOYMENT_NAME` — model deployment name (default: `o4-mini`)
- `AZURE_OPENAI_API_KEY` — API key for authentication

### Important caveats

- **Network access required:** The app calls an external Azure OpenAI endpoint. In sandboxed/offline environments (e.g. Cursor Cloud VMs without internet egress), the API call will fail with `httpx.ConnectError`. The code itself is correct; the failure is purely a connectivity limitation.
- **No test suite or linter config:** The repo has no automated tests or linter configuration. Use `python3 -m py_compile run_model.py` for syntax checking and `python3 -m pyflakes run_model.py` for basic lint (pyflakes is installed as a dev convenience).
- **`ansible-core` in requirements.txt** is not used by `run_model.py` — it's a leftover from the Azure AI Foundry scaffold. It installs successfully but is not required for the app to function.
- **Dependencies install to user site-packages** (`~/.local/lib/python3.12/`) since system site-packages is not writable. This is normal in the cloud VM.
