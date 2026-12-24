FROM nodejs:24
WORKDIR /app
COPY *.json /app
COPY *.js /app
RUN npm install
EXPOSE 8080
ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD ["node", "server.js"]