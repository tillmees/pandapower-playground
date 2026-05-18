# Python image from https://hub.docker.com/_/python
FROM python:3.12

# System packages
RUN apt-get update && apt-get install -y \
    git \
    curl \
    build-essential \
    gfortran \
    libopenblas-dev \
    liblapack-dev \
    libgl1 \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

# Install uv
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

# Create non-root user
RUN useradd -ms /bin/bash vscode

USER vscode
WORKDIR /workspace

# Prevent uv from creating venvs outside project
ENV UV_PROJECT_ENVIRONMENT=.venv

# Optional: faster bytecode handling
ENV UV_LINK_MODE=copy