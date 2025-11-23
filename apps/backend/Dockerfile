# Stage 1: Build
FROM node:20-alpine AS builder

WORKDIR /app

# Copy root package files
COPY package*.json ./
COPY turbo.json ./

# Copy all package.json files for workspace dependencies
COPY packages/*/package.json ./packages/*/
COPY apps/backend/package.json ./apps/backend/
COPY apps/frontend/package.json ./apps/frontend/

# Install dependencies
RUN npm ci

# Copy source code
COPY . .

# Build the project
RUN npm run build --workspace=apps/backend

# Stage 2: Production
FROM node:20-alpine AS production

WORKDIR /app

# Copy package files
COPY package*.json ./
COPY turbo.json ./
COPY packages/*/package.json ./packages/*/
COPY apps/backend/package.json ./apps/backend/

# Install production dependencies only
RUN npm ci --only=production

# Copy built application from builder
COPY --from=builder /app/apps/backend/dist ./apps/backend/dist
COPY --from=builder /app/apps/backend/index.js ./apps/backend/
COPY --from=builder /app/packages ./packages

# Set working directory to backend
WORKDIR /app/apps/backend

# Expose port (adjust if needed)
EXPOSE 3000

# Start the application
CMD ["node", "index.js"]

