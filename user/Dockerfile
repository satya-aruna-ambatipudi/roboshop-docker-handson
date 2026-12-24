FROM node:24
WORKDIR /app
COPY *.json /app
COPY *.js /app
RUN npm install
EXPOSE 8080
ENV REDIS_URL="redis://redis:6379" \
    MONGO_URL="mongodb://mongodb:27017/users"
CMD ["node", "server.js"]