# syntax=docker/dockerfile:1
FROM python:3.14-alpine AS builder
ENV PIP_DISABLE_PIP_VERSION_CHECK=1
WORKDIR /app
COPY requirements.txt ./
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install --prefix=/install -r requirements.txt

FROM python:3.14-alpine
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
RUN addgroup -S -g 10001 roboshop \
 && adduser -S -u 10001 -G roboshop -H -s /sbin/nologin roboshop
WORKDIR /app
COPY --from=builder /install /usr/local
# root-owned on purpose: the app can read its code but not change it
COPY *.py ./
USER 10001
EXPOSE 8080
HEALTHCHECK --interval=15s --timeout=3s --start-period=10s --retries=3 \
  CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8080/health', timeout=2)"]
CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]