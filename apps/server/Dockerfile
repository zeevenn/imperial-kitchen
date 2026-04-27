# syntax=docker/dockerfile:1.4

FROM node:20.10.0-alpine

RUN apk add --no-cache python3 make g++ \
    && ln -sf python3 /usr/bin/python

RUN npm install -g pnpm

ARG NODE_ENV
ENV NODE_ENV=$NODE_ENV

RUN echo "Building with NODE_ENV=$NODE_ENV"

WORKDIR /usr/src/app

COPY apps/server/ ./apps/server/

RUN --mount=type=bind,source=package.json,target=package.json \
    --mount=type=bind,source=pnpm-lock.yaml,target=pnpm-lock.yaml \
    --mount=type=bind,source=pnpm-workspace.yaml,target=pnpm-workspace.yaml \
    --mount=type=cache,target=/root/.local/share/pnpm/store \
    pnpm install --frozen-lockfile

WORKDIR /usr/src/app/apps/server
RUN npx prisma generate

EXPOSE 8000

CMD ["sh", "-c", "if [ \"$NODE_ENV\" = \"dev\" ]; then npx prisma migrate deploy && pnpm dev; else npx prisma migrate deploy && pnpm build && pnpm prod; fi"]
