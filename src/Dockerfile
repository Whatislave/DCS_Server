FROM python:3.12-slim

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

WORKDIR /app

# Сначала зависимости: слой кэшируется, пока requirements.txt не менялся
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY web_server.py app_server.py ./

# Не запускаем процесс от root
# Числовой UID нужен, чтобы Kubernetes мог проверить runAsNonRoot
RUN useradd --system --uid 10001 --no-create-home appuser
USER 10001

# В Kubernetes команду запуска задают k8s/app.yaml и k8s/web.yaml.
CMD ["python", "app_server.py"]
