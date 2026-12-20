FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt ./
ARG PIP_FIND_LINKS
ARG PIP_NO_INDEX
RUN python -m pip install --no-cache-dir -r requirements.txt

COPY server.py tools.py schedule.json ./
USER 65534:65534
CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
