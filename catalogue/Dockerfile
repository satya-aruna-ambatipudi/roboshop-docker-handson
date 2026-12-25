FROM node:24.24.0-alpine3.25
WORKDIR /app
COPY *.json /app
COPY *.js /app
RUN npm ci --omit=dev
EXPOSE 8080
ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD ["node", "server.js"]

# FROM node:24.24.0-alpine3.25
# WORKDIR /app
# COPY *.json /app
# COPY *.js /app
# RUN npm install
# EXPOSE 8080
# ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
# CMD ["node", "server.js"]


# FROM node:24
# WORKDIR /app
# COPY *.json /app
# COPY *.js /app
# RUN npm install
# EXPOSE 8080
# ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
# CMD ["node", "server.js"]