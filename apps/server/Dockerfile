FROM node:20-bookworm-slim AS base

WORKDIR /app

# APT::Sandbox::User=root: rootless Docker hosts with a short subuid range have no uid 65534 (_apt).
RUN apt-get -o APT::Sandbox::User=root update \
  && apt-get -o APT::Sandbox::User=root install -y --no-install-recommends python3 make g++ \
  && rm -rf /var/lib/apt/lists/*

COPY package*.json ./
COPY apps/client/package.json apps/client/package.json
COPY apps/server/package.json apps/server/package.json

FROM base AS deps-dev
RUN npm install --workspace server

FROM base AS deps-prod
RUN npm install --omit=dev --workspace server

FROM deps-dev AS dev
COPY apps/server apps/server
WORKDIR /app/apps/server
EXPOSE 3001
CMD ["npm", "run", "dev"]

FROM deps-prod AS production
ENV NODE_ENV=production
COPY apps/server apps/server
WORKDIR /app/apps/server
EXPOSE 3001
CMD ["npm", "run", "start"]
