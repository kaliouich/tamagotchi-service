FROM node:24-alpine
LABEL org.opencontainers.image.source="https://github.com/kaliouich/tamagotchi-service"
WORKDIR /app
COPY package.json ./
RUN npm install --production
COPY server.js events.js ./
EXPOSE 8080
CMD ["node", "server.js"]
