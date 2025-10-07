# ========================================
# Stage 1: Builder
# ========================================
FROM node:22-alpine AS builder

# Working directory
WORKDIR /app

# Copy root package.json & lock file
COPY package*.json ./

# Copy packages (shared libs)
COPY packages/ ./packages/

# Install production dependencies
RUN npm ci --only=production

# Copy source code service
COPY services/deck-service ./services/deck-service

# ========================================
# Stage 2: Production
# ========================================
FROM node:22-alpine

WORKDIR /app

# Copy artifacts dari builder
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/packages ./packages
COPY --from=builder /app/services/deck-service ./services/deck-service

# Tambahkan user non-root
RUN addgroup -g 1001 -S nodejs && adduser -S nodejs -u 1001
USER nodejs

# Port service
EXPOSE 3002

# Command default untuk menjalankan service
CMD ["node", "services/deck-service/src/server.js"]
