FROM python:3.12.1-bullseye

WORKDIR /app

COPY ../../app /app/
RUN pip install -r /app/requirements.txt --upgrade --no-cache-dir
RUN addgroup --gid 1001 appgroup && adduser --uid 1001 --gid 1001 --disabled-password --gecos "" appuser && chown -R appuser:appgroup /app

USER 1001:1001
ENTRYPOINT ["fastapi", "run", "main.py", "--port", "8000"]
