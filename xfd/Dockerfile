FROM ubuntu:latest

RUN apt-get update && apt-get install -y \
    x11-utils \
    xfonts-base \
    xfonts-75dpi \
    xfonts-100dpi \
    && rm -rf /var/lib/apt/lists/*

ENV DISPLAY=host.docker.internal:0

CMD ["xfd", "-fa", "monospace-12"]
