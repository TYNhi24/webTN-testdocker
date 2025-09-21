# Sử dụng Node.js để build frontend
FROM node:18 AS build

WORKDIR /app

# Copy package.json trước để cài dependencies
COPY package*.json ./
RUN npm install

# Copy toàn bộ source và build
COPY . .
RUN npm run build

# ------------------------------
# Giai đoạn chạy: dùng serve để host build
FROM node:18

WORKDIR /app
RUN npm install -g serve

COPY --from=build /app/build ./build

CMD ["serve", "-s", "build", "-l", "80"]
