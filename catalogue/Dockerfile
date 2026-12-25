# Stage 1: Install production dependencies
FROM node:24.24.0-alpine3.25 AS builder
WORKDIR /app
COPY *.json ./
RUN npm install

# Stage 2: Minimal runtime image
FROM node:24.24.0-alpine3.25
WORKDIR /app
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop 
RUN chown -R roboshop:roboshop /app
# Copy only production node_modules and runtime application code
COPY --from=builder /app/node_modules ./node_modules
COPY package.json ./
COPY server.js ./

USER roboshop
EXPOSE 8080
CMD ["node", "server.js"]

# # Stage 1: Install production dependencies
# FROM node:20-alpine AS builder
# WORKDIR /app

# COPY package*.json ./
# RUN npm ci --omit=dev

# # Stage 2: Minimal runtime image
# FROM node:20-alpine
# WORKDIR /app

# ENV NODE_ENV=production

# # Copy only production node_modules and runtime application code
# COPY --from=builder /app/node_modules ./node_modules
# COPY package.json ./
# COPY server.js ./
# # If your code is split across folders, copy only those (e.g., COPY src/ ./src/)

# # Run as non-root user for security
# USER node

# EXPOSE 8080
# CMD ["node", "server.js"]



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