FROM python:3.11-slim

RUN apt-get update && apt-get install -y --no-install-recommends \
    git curl \
    && curl -fsSL https://deb.nodesource.com/setup_lts.x | bash - \
    && apt-get install -y --no-install-recommends nodejs \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspaces/hot-takes-tournament

COPY pyproject.toml README.md ./
COPY backend/ ./backend/
RUN pip install --no-cache-dir -e ".[dev,seed]" && pip install --no-cache-dir tenx-ai

COPY frontend/package*.json ./frontend/
RUN cd frontend && npm install

ENV PYTHONPATH=/workspaces/hot-takes-tournament/backend
