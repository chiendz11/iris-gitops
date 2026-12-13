FROM python:3.13-slim@sha256:168d3a5d10f2152f8e8d77b6843ac82c22a846cfefeef7afdf9aa630404e82a7

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PYTHONPATH=/app

WORKDIR /app
COPY automation/model_release/requirements.txt /tmp/requirements.txt
RUN apt-get update \
    && apt-get upgrade --yes \
    && rm -rf /var/lib/apt/lists/* \
    && pip install --no-cache-dir --requirement /tmp/requirements.txt \
    && useradd --create-home --uid 10001 automation

COPY automation/__init__.py automation/contracts.py ./automation/
COPY automation/model_release ./automation/model_release
COPY contracts/model-release-v1.schema.json contracts/model-result-v1.schema.json ./contracts/

USER automation
CMD ["python", "-m", "automation.model_release.dispatcher", "--help"]
