# Use the latest Nginx image as base
FROM nginx:latest

# Copy the front-end files to nginx html directory
COPY ./softy-pinko-front-end /var/www/html/softy-pinko-front-end

# Copy nginx configuration
COPY ./softy-pinko-front-end.conf /etc/nginx/conf.d/default.conf
