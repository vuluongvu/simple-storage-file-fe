# Simple Storage — Frontend Web Application (Angular + Vercel)

Giao diện người dùng cho nền tảng lưu trữ và chia sẻ tệp tin đám mây **Simple Storage**, xây dựng bằng **Angular 21**, **Tailwind CSS** và phát hành qua **Vercel** kết nối tới Backend **NestJS + AWS EC2 + Amazon S3**.

- **Website đang hoạt động:** https://simple-storage-nu.vercel.app/
- **Kho mã nguồn Backend:** https://github.com/vuluongvu/simple-storage-file

> [!TIP]
> **Xem Hướng dẫn Cài đặt & Triển khai đầy đủ từ A–Z (Local + AWS EC2/S3 + Vercel) kèm 18 ảnh minh họa từng bước tại:** [**`DEPLOYMENT_TUTORIAL.md`**](https://github.com/vuluongvu/simple-storage-file/blob/master/docs/DEPLOYMENT_TUTORIAL.md)

---

## 1. Cài đặt & Chạy trên Máy Cá nhân (Local)

```bash
git clone https://github.com/vuluongvu/simple-storage-file-fe.git
cd simple-storage-file-fe
npm install
npm start
```

Mở trình duyệt tại `http://localhost:4200/` (chỉnh địa chỉ API trong [`src/environments/environment.ts`](./src/environments/environment.ts)).

## 2. Cấu hình Kết nối Backend & Deploy lên Vercel

- **Production API URL:** [`src/environments/environment.prod.ts`](./src/environments/environment.prod.ts) dùng đường dẫn tương đối `/api`.
- **HTTPS Reverse Proxy:** [`vercel.json`](./vercel.json) điều hướng mọi request `/api/*` qua Serverless Function [`api/index.js`](./api/index.js) (`bodyParser: false`) tới cổng `3000` của máy chủ AWS EC2 để tránh lỗi *Mixed Content* và hỗ trợ stream tải tệp lên tới 50 MB.
- **Lệnh kiểm tra build Production:**
  ```bash
  npm run build
  ```
  *(Đầu ra nằm tại `dist/storage-service-fe/browser`; khi `git push origin main`, Vercel tự động build và cập nhật).*
