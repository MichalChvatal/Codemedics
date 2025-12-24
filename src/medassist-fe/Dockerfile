# Build
FROM node:25-alpine AS builder

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm install .

COPY . .

RUN npm run build # Or 'npm run build'

# Serve
FROM nginx:alpine AS runner

COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=builder /app/build /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
