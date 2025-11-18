FROM node:lts-bookworm AS development
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm ci
COPY . .
EXPOSE 3000
CMD ["npm", "start"]

# Development stage с git
FROM development AS dev-envs
RUN apt-get update && apt-get install -y git \
    && rm -rf /var/lib/apt/lists/*

RUN useradd -s /bin/bash -m vscode && groupadd docker && usermod -aG docker vscode