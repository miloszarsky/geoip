# GeoIP WebUI Dockerfile
# Nginx-based container serving static frontend files

FROM nginx:1.30-alpine

# Install curl for health checks (+ Alpine security updates newer than the base image)
RUN apk upgrade --no-cache && apk add --no-cache curl

# Remove default nginx config and content
RUN rm -rf /etc/nginx/conf.d/default.conf /usr/share/nginx/html/*

# Copy custom nginx configuration
COPY nginx.conf /etc/nginx/nginx.conf

# Copy authentication files
COPY htpasswd /etc/nginx/htpasswd
COPY allow_ips.conf /etc/nginx/allow_ips.conf

# Copy static files
COPY index.html /usr/share/nginx/html/
COPY styles.css /usr/share/nginx/html/
COPY app.js /usr/share/nginx/html/
COPY world-map.svg /usr/share/nginx/html/
RUN chmod 644 /usr/share/nginx/html/*

# Copy scripts directory
COPY scripts/ /usr/share/nginx/html/scripts/

# Expose port
EXPOSE 80

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=10s --retries=3 \
    CMD curl -f http://localhost/nginx-health || exit 1

# Start nginx
CMD ["nginx", "-g", "daemon off;"]
