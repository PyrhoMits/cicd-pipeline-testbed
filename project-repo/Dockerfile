FROM python:3.14-slim

# Set environment variables
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=off \
    PIP_DISABLE_PIP_VERSION_CHECK=on

WORKDIR /app

# Install system dependencies (needed for compiling certain Python packages or PostgreSQL drivers)
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy backend source from the build context. CI checks out eeg-cds-be
# before building this infra-owned Dockerfile.
COPY . .

# Create a non-privileged user to run the app securely
RUN useradd --uid 8888 --create-home --home-dir /home/appuser appuser && \
    chown -R appuser:appuser /app /home/appuser

# Set the HOME directory environment variable right before switching users
ENV HOME=/home/appuser
USER appuser

CMD ["python", "app.py"]
