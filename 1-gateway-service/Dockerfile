
# syntax=docker/dockerfile:1.7

# =========================
# Stage 1: Builder
# =========================
FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./
COPY tsconfig.json ./
COPY src ./src
COPY tools ./tools

# Install all dependencies and compile TypeScript
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    --mount=type=secret,id=NODE_AUTH_TOKEN,env=NODE_AUTH_TOKEN \
    npm ci && npm run build


# =========================
# Stage 2: Production
# =========================
FROM node:22-alpine AS production

WORKDIR /app

RUN apk add --no-cache curl

COPY package*.json ./
COPY tsconfig.json ./

RUN npm install -g pm2

# Install production dependencies
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    --mount=type=secret,id=NODE_AUTH_TOKEN,env=NODE_AUTH_TOKEN \
    npm ci --omit=dev

# Copy compiled application
COPY --from=builder /app/build ./build

EXPOSE 4007

CMD ["npm", "run", "start"]
