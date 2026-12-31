FROM registry.os.wiz.io/python:3.12

WORKDIR /app

COPY ../../app /app/
RUN pip install -r /app/requirements.txt --upgrade --no-cache-dir && apk del wizos-keys wizos-apk-auth apk-tools busybox

USER 1001:1001
ENTRYPOINT ["fastapi", "run", "main.py", "--port", "8000"]