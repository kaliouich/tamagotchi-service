FROM node:24-alpine
LABEL org.opencontainers.image.source="http://git.khalilaliouich.com/khalil/tamagotchi-service"
WORKDIR /app
COPY package.json ./
RUN npm install --production
COPY server.js events.js ./
EXPOSE 8080
CMD ["node", "server.js"]
