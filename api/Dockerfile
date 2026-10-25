FROM node:20-alpine
LABEL org.opencontainers.image.source="https://git.khalilaliouich.com/khalil/tamagotchi-service"
WORKDIR /app
COPY package.json ./
RUN npm install --production
COPY server.js events.js ./
EXPOSE 8080
CMD ["node", "server.js"]
