FROM python:3.11-slim

WORKDIR /usr/src/app

RUN apt-get update && apt-get install -y --no-install-recommends \
    libatomic1 \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir --root-user-action=ignore -r requirements.txt

RUN playwright install --with-deps chromium

COPY fetch_magister.py .
COPY main.py .
COPY ics_manager.py .

CMD ["python", "./main.py"]
