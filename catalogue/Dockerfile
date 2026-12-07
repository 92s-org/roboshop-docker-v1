FROM node:24.23.0-alpine3.24 AS builder
# creates /app directory and move inside /app
EXPOSE 8080
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install --omit=dev --no-audit --no-fund && npm cache clean --force
ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD ["node", "server.js"]

FROM node:24.23.0-alpine3.24
WORKDIR /app
EXPOSE 8080
ENV MONGO="true" \
    MONGO_URL="mongodb://mongodb:27017/catalogue"
RUN addgroup -S roboshop && adduser -S -G roboshop roboshop && \
    chown -R roboshop:roboshop /app
COPY --from=builder /app /app
USER roboshop
CMD ["node", "server.js"]

# FROM node:24.23.0
# # creates /app directory and move inside /app
# EXPOSE 8080
# WORKDIR /app
# COPY package.json ./
# COPY *.js ./
# RUN npm install
# ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
# CMD ["node", "server.js"]