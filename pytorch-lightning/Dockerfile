FROM python:3.11

WORKDIR /app

COPY codebase /app/pytorch-lightning

RUN pip install "setuptools<71"
RUN pip install --no-cache-dir --no-build-isolation -e "/app/pytorch-lightning[extra]"
RUN pip install "uvicorn<0.36"

COPY app.py /app/app.py

ENV LIGHTNING_APP_STATE_URL=http://0.0.0.0

CMD ["python3", "-m", "lightning", "run", "app", "app.py"]
