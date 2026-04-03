FROM python:3.12-alpine3.20

WORKDIR /app

RUN addgroup -S app && adduser -S -G app app

COPY app.py .

USER app

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=5s --start-period=5s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/', timeout=3)"

CMD ["python", "app.py"]
