## How to Run Locally

### Prerequisites

- Git
- Project runtime and package manager installed (check the repository manifest such as `package.json` or `pyproject.toml`)

### 1. Clone the repository

```bash
git clone https://github.com/itsjayb/agent-worker.git
cd agent-worker
```

### 2. Configure environment variables

If an example environment file is provided, copy it and fill in the required values:

```bash
cp .env.example .env
```

### 3. Install dependencies

Install dependencies using the project's package manager (for example, `npm install` for Node.js or `pip install -r requirements.txt` for Python).

### 4. Start the worker

Run the local start or dev script defined in the project configuration (for example, `npm run dev` / `npm start` or `python -m agent_worker`).
