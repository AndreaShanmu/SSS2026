FROM node:20-alpine AS builder
RUN apk add --no-cache git
RUN git clone -b develop https://github.com/mmenapace/SomeBankingApp.git /repo
WORKDIR /repo/frontend
RUN npm ci
RUN npm run build

FROM nginx:alpine-slim
WORKDIR /usr/share/nginx/html
COPY --from=builder /repo/frontend/dist/SomeBankingFrontend/browser .
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
