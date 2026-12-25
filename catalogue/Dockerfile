# Stage 1: Install production dependencies
FROM node:24.24.0-alpine3.25 As builder
WORKDIR /app
COPY *.json /app
COPY *.js /app
RUN npm install

# Stage 2: Minimal runtime image
FROM node:24.24.0-alpine3.25
WORKDIR /app
# Copy only production node_modules and runtime application code
COPY --from=builder /app/node_modules ./node_modules
COPY package.json ./
COPY server.js ./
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