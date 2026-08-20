<p>
    <img alt="Rolls-Royce Logo" width="100" src="docs/assets/rolls-royce-logo.png">
    <br>
    Rolls-Royce Meeting Efficiency Calculator  
</p>

<p>
    <a href="https://github.com/rrglobal/Developer-Handbook"><img src="https://img.shields.io/badge/Rolls--Royce-Software%20Factory-10069f"></a>
    <a href="http://commitizen.github.io/cz-cli/"><img src="https://img.shields.io/badge/commitizen-friendly-brightgreen?style=flat"></a><br><br>
</p>

------

## Overview

This code calculates the cost of meetings, and has user inputs to see if powerpoint was used.

Ex: If you have a meeting with 20 people for 120 min how much does that cost your company? This program will give you live updates so you can see by the second the cost of the meeting proice increase.

The valulation of each employee is at $140 per hour.

For details on setting up your local environment to contribute to MEC, see our [Developer Notes](https://github.com/rropen/MEC/blob/main/DEVELOPER.md)]

## Quick start

Requires Node 22 (see `.nvmrc`) and Python 3.10+.

Backend (http://localhost:8181, docs at `/docs`):

```bash
cd src/backend
python3 -m venv .venv && ./.venv/bin/pip install -r requirements-dev.txt
./.venv/bin/uvicorn mec.main:app --reload --port 8181
./.venv/bin/python -m pytest tests   # tests
```

Frontend (http://localhost:3000):

```bash
nvm use            # Node 22
cd src/frontend
yarn install
yarn serve         # dev server
yarn build         # production build
```

Update
