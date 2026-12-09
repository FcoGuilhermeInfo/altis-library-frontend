
FROM node:24-alpine AS build

WORKDIR /app

RUN npm install --global pnpm

COPY . .

RUN pnpm install --frozen-lockfile

ARG QCLI_API_URL=http://localhost:8080
ENV QCLI_API_URL=${QCLI_API_URL}

RUN pnpm build

FROM nginx:alpine

COPY --from=build /app/dist/spa /usr/share/nginx/html

EXPOSE 80
