# Stage 1: Build the React production bundle
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install redux@4.2.1 --legacy-peer-deps --no-audit --no-fund && npm cache clean --force
COPY . .
RUN npm run build

# Stage 2: Serve static files with Nginx
FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]