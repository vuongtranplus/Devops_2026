# Sử dụng Node.js 20
FROM node:20-alpine

# Thư mục làm việc
WORKDIR /app

# Sao chép package files
COPY package*.json ./

# Cài đặt dependencies production
RUN npm ci --omit=dev

# Sao chép mã nguồn
COPY . .

# Thiết lập môi trường
ENV NODE_ENV=production
ENV PORT=4000

# Mở cổng Backend
EXPOSE 4000

# Khởi chạy ứng dụng
CMD ["npm", "start"]
