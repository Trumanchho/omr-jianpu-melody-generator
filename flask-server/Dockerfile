# 
FROM python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    ffmpeg \
    libsm6 \
    libxext6 \
    && rm -rf /var/lib/apt/lists/*

# Copy application files
COPY requirements.txt server.py variables.py generate.py melody_generator.py jianpu.model.keras ./

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt \
    && pip install --no-cache-dir gunicorn

EXPOSE 5000

# Run Flask through Gunicorn
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "server:app"]
