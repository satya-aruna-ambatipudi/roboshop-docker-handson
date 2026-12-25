# Stage 1: Install production dependencies
FROM node:24.24.0-alpine3.25 AS builder
WORKDIR /app
COPY *.json *.js ./
RUN npm install

# Stage 2: Minimal runtime image
FROM node:24.24.0-alpine3.25
EXPOSE 8080
WORKDIR /app
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /app
# Copy only production node_modules and runtime application code
COPY --from=builder /app /app
USER roboshop
CMD ["node", "server.js"]

# FROM node:24
# WORKDIR /app
# COPY *.json /app
# COPY *.js /app
# RUN npm install
# EXPOSE 8080
# ENV REDIS_URL="redis://redis:6379" \
#     MONGO_URL="mongodb://mongodb:27017/users"
# CMD ["node", "server.js"]