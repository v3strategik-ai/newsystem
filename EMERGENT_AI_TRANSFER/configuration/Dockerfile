# SystemIX AI Ultimate Suite v3 - Docker Configuration for EMERGENT AI
# Multi-stage build for optimized production deployment

# =============================================================================
# BUILD STAGE
# =============================================================================
FROM node:18-alpine AS builder

# Set working directory
WORKDIR /app

# Install build dependencies
RUN apk add --no-cache git python3 make g++

# Copy package files
COPY package*.json ./

# Install dependencies with legacy peer deps for React 19 compatibility
RUN npm ci --legacy-peer-deps --only=production && npm cache clean --force

# Copy source code
COPY . .

# Build application
RUN npm run build

# =============================================================================
# PRODUCTION STAGE
# =============================================================================
FROM nginx:alpine AS production

# Install additional tools
RUN apk add --no-cache curl

# Copy custom nginx configuration
COPY configuration/nginx.conf /etc/nginx/nginx.conf

# Copy built application
COPY --from=builder /app/dist /usr/share/nginx/html

# Copy environment template
COPY configuration/environment.template.env /usr/share/nginx/html/

# Create health check script
RUN echo '#!/bin/sh\ncurl -f http://localhost:80/health || exit 1' > /usr/local/bin/healthcheck.sh && \
    chmod +x /usr/local/bin/healthcheck.sh

# Add health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD /usr/local/bin/healthcheck.sh

# Create non-root user for security
RUN addgroup -g 1001 -S systemix && \
    adduser -S systemix -u 1001

# Set ownership
RUN chown -R systemix:systemix /usr/share/nginx/html && \
    chown -R systemix:systemix /var/cache/nginx && \
    chown -R systemix:systemix /var/log/nginx && \
    chown -R systemix:systemix /etc/nginx/conf.d

# Switch to non-root user
USER systemix

# Expose port
EXPOSE 8080

# Add labels for EMERGENT AI
LABEL maintainer="Manus AI <support@manus.ai>"
LABEL version="3.0.0"
LABEL description="SystemIX AI Ultimate Suite v3 - Business Management Platform"
LABEL platform="EMERGENT AI"
LABEL build-date="2025-10-04"

# Start nginx
CMD ["nginx", "-g", "daemon off;"]
