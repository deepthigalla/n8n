# Base image with Node.js
FROM node:18

# Install Python and pip
RUN apt-get update && \
    apt-get install -y python3 python3-pip && \
    apt-get clean

# Verify installations (optional)
RUN node -v && npm -v && python3 --version && pip3 --version

WORKDIR /workspace
