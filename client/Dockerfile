# ==============================================================================
# VizAI Media Engine - Frontend Dashboard (Operator Video Wall) Dockerfile
# Multi-stage build: compiles Vite React app and serves via lightweight Nginx
# Image Version: vizai-client:0.0.1
# ==============================================================================

# --- Stage 1: Build Frontend Assets ---
FROM node:20-alpine AS builder

WORKDIR /app

# Copy dependency manifests
COPY package*.json ./
RUN npm ci

# Copy project files and build static bundle
COPY . .
RUN npm run build

# --- Stage 2: Production Nginx Server ---
FROM nginx:alpine

# Copy built distribution files to Nginx webroot
COPY --from=builder /app/dist /usr/share/nginx/html

# Copy custom Nginx configuration with SPA fallback and API reverse proxy
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Expose HTTP port
EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]

