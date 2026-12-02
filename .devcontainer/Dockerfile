FROM mcr.microsoft.com/devcontainers/base:ubuntu

USER root

RUN apt-get update && \
    apt-get install -y \
    xfce4-terminal \
    mousepad \
    xterm \
    dbus-x11 \
    thunar \
    wget \
    ca-certificates \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
