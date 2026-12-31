FROM ghcr.io/home-assistant/base:latest

RUN apk add --no-cache bash python3 py3-pip

COPY . /app

WORKDIR /app

RUN pip3 install --break-system-packages lifxlan

CMD ["/bin/bash", "/app/run.sh"]
