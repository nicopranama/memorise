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
COPY services/auth-service ./services/auth-service

# ========================================
# Stage 2: Production
# ========================================
FROM node:22-alpine

WORKDIR /app

# Copy artifacts dari builder
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/packages ./packages
COPY --from=builder /app/services/auth-service ./services/auth-service

# Tambahkan user non-root
RUN addgroup -g 1001 -S nodejs && adduser -S nodejs -u 1001
USER nodejs

# Port service
EXPOSE 3001

# Command default untuk menjalankan service
CMD ["node", "services/auth-service/src/server.js"]
