FROM python:3.12.7-slim

LABEL org.opencontainers.image.authors="Douae Abouelfatah" \
      org.opencontainers.image.version="1.0" \
      org.opencontainers.image.title="roombook-api"

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN useradd --create-home appuser
USER appuser

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
