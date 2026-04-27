# Frontend Dockerfile
# Build the UI (React/Vite/etc.) and serve static assets with a lightweight web server.

# ---- Build stage ----
FROM node:20-alpine AS builder
WORKDIR /app

# Install dependencies (adjust if you use yarn or pnpm)
COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force

# Copy source code
COPY . .

# If your frontend needs a build step (e.g., React, Vue, Vite), uncomment:
# RUN npm run build

# ---- Runtime stage ----
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
# Expose default nginx port (80). The reverse‑proxy will forward to this container.
EXPOSE 80

# No CMD needed – nginx runs as default entrypoint.
