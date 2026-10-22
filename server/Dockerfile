# ==============================================================================
# VizAI Media Engine - Backend API (Control Plane) Dockerfile
# Multi-stage build for optimal image size and security
# Image Version: vizai-server:0.0.1
# ==============================================================================

# --- Stage 1: Build TypeScript Artifacts ---
FROM node:20-alpine AS builder

WORKDIR /app

# Install dependencies
COPY package*.json tsconfig.json ./
RUN npm ci

# Copy source and compile
COPY src ./src
RUN npm run build

# --- Stage 2: Production Runtime ---
FROM node:20-alpine AS runner

WORKDIR /app

ENV NODE_ENV=production

# Install only production dependencies
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

# Copy compiled JavaScript from builder
COPY --from=builder /app/dist ./dist

# Standard container port for the Express API
EXPOSE 3000

CMD ["node", "dist/index.js"]

