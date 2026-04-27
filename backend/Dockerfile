# Backend Dockerfile (Node/Express)
# Copies the server code, installs production dependencies, and starts the app.

FROM node:20-alpine AS base
WORKDIR /app

# Install only production dependencies
COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force

# Copy app source (adjust if you have a build step)
COPY . .

# Expose the port the app listens on (default 8080)
EXPOSE 8080

# Use the built‑in node entrypoint
CMD ["node", "server.js"]
