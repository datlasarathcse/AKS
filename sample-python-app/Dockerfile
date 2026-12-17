
FROM python:3.11-slim

# Application working directory
WORKDIR /app

# Copy and install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application source
COPY src/ ./src/

# Application configuration
ENV PORT=5001
EXPOSE 5001

# Run application as non-root user
RUN useradd --create-home appuser
USER appuser

# Start Flask application using Gunicorn
CMD ["sh", "-c", "gunicorn --bind 0.0.0.0:${PORT} --chdir /app/src app:app"]
