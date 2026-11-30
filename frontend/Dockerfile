# ==============================================================================
# STAGE 1: Build React 19 + TypeScript + Tailwind CSS v4 Static Bundle
# ==============================================================================
FROM node:22-alpine AS builder

WORKDIR /app

# Cache package dependencies
COPY package.json ./
RUN npm install

# Build static bundle
COPY . .
ARG VITE_API_BASE_URL=/api/v1
ENV VITE_API_BASE_URL=${VITE_API_BASE_URL}
ARG VITE_GLITCHTIP_DSN
ARG VITE_APP_RELEASE=unknown
ENV VITE_GLITCHTIP_DSN=${VITE_GLITCHTIP_DSN} VITE_APP_RELEASE=${VITE_APP_RELEASE}

RUN npm run build

# ==============================================================================
# STAGE 2: High-Performance Lightweight Nginx Web Server
# ==============================================================================
FROM nginx:alpine

# Remove default nginx static assets
RUN rm -rf /usr/share/nginx/html/*

# Copy compiled static assets from builder
COPY --from=builder /app/dist /usr/share/nginx/html

# Render browser monitoring configuration at container start so changing a
# DSN does not require rebuilding the static frontend image.
COPY glitchtip-config.template.js /etc/nginx/templates/glitchtip-config.js.template
ENV NGINX_ENVSUBST_OUTPUT_DIR=/tmp

# Copy optimized nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Configure non-root permissions for nginx user
RUN touch /var/run/nginx.pid && \
    chown -R nginx:nginx /var/run/nginx.pid /var/cache/nginx /usr/share/nginx/html

USER nginx

EXPOSE 80 8080 5173

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://127.0.0.1:8080/ || wget --no-verbose --tries=1 --spider http://127.0.0.1:80/ || exit 1

CMD ["nginx", "-g", "daemon off;"]
