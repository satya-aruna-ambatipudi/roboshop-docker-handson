FROM node:24
WORKDIR /app
COPY *.json /app
COPY *.js /app
RUN npm install
EXPOSE 8080
CMD ["node", "server.js"]