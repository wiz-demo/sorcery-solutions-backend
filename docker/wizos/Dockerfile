FROM registry.os.wiz.io/python:3.12

WORKDIR /app

COPY ../../app /app/
RUN pip install -r /app/requirements.txt --upgrade --no-cache-dir && apk del wizos-keys wizos-apk-auth apk-tools busybox \
    && addgroup -S appgroup \
    && adduser -S appuser -G appgroup \
    && chown -R appuser:appgroup /app

USER appuser

ENTRYPOINT ["fastapi", "run", "main.py", "--port", "8000"]
